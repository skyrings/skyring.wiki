There could various reasons to fail the create cluster flow in USM. If nodes are not configured properly and bootstrapped well with ceph-installer, or the disks added to the storage nodes are fresh raw disks, this might cause a cluster creation failure at different stages.

This document tries to list few commonly faced failure cases and troubleshooting and cleaning up the nodes for new request.

Below listed are few common scenarios when create cluster flow might fail

### Package Installation step hung for nodes
This can happen is ceph-installer not behaving well or some prior task was hung in ceph-installer. If a task gets hung in ceph-installer, no further tasks get succeeded. USM has a timeout of 15 minutes for a node installation to wait for and then it times out for the considered node.

If ceph-installer hung, then most probably all the nodes would fail to install in USM one by one.
The way out for this issue to re-start the ceph-installer service on USM server node using command “systemctl restart ceph-installer” and retry the cluster creation with same set of nodes.

### Package Installation failed on the nodes
This can happen if the repositories configured on the storage nodes are NOT proper ones, or not all the required ones are configured for the storage nodes. Based on role of the node in USM, different repositories should be enabled on the node.

Way out for this issue is to cross verify all the repositories enabled for the storage nodes and make sure proper and valid ones are configured. There should not be any un-signed rpms in the repos, else ceph-installer fails. So make sure proper keys are installed or gpgcheck=0 is set for the repositories in /etc/yum.repos.d/*.repo files.

### Storage nodes accepted but initializing state does not complete for the nodes
The main reason for this to happen is probable mismatch of salt-minion key on storage nodes and salt key maintained for the same node on USM server running salt-master. Due to this accept of the node happens properly, as this step does not need node to be reachable as such and keys availability at salt-master is enough.

USM starts the node initialize task based on a start event reaching salt-master for a node. This would not happen if salt-minion key in storage node does not match with salt key known to the salt-master about the storage node. In this case start event would never be reaching salt-master and so initialize task for the node would remain waiting.
The way out for this issue involves below steps -
* Remove the salt-minion keys on the storage node using command “rm -r /etc/salt/pki/minion/*”
* Remove the salt key of the node in USM server using the command “salt-key -d <fqdn name of node>”
* Re-start the salt-minion on the storage node using command “service salt-minion restart”

The node could now be re-initialized in USM using re-initialize option.

There could be another reason for initialize not triggered for a node, due to mis configuration of salt-minion and its properly pointing to USM server salt-master. In this case salt-minion service might be down, on the storage node.

The way out for this scenario includes below steps
* Remove the specific records from table storage_nodes of USM database
* Remove the salt-minion keys on the storage nodes using command “rm -r /etc/salt/pki/minion/*”
* Remove the minion keys from salt-master on USM server node using the command ”rm -r /etc/salt/pki/master/*”
* Re-start salt-minion service on storage nodes using the command “service salt-minion restart”
* Re-start the salt-master service on USM server node using the command “service salt-master restart”

Nodes would re-appear as un-accepted nodes in USM,accept them and continue with cluster creation flow.

### MON configuration failed for a storage mon node
This scenario can arise due to some lint from the previous setup if the node is not freshly installed OS. It’s always suggested to use freshly installed OS nodes for cluster creation.

Even if you face issues make sure of below things if MON configure fails
* Remove /var/lib/ceph directory if exists
* Remove all the ceph and calamari rpms from the node using yum remove command
* Re-boot the node

### OSD configuration failed for a storage osd node
This scenario sometimes happens due to improper size of the disk, or required ports not opened for OSD creation. In this scenario osd activation mostly times out and finally osd creation fails. Also if not enough space during partitioning of the disk for OSD creation fails.

Way out for this issue is best to remove the disk partitions (partprobe command could be handy), un-mount all the mounted partitions of the disk and its journal disk and the add a fresh disk to the add.

So suppose out of 5 disks, 2 failed to create OSD, let the cluster creation go ahead and succeed (if it happens). Later remove the details of only failed disks and add new disks to the node and automatically they should be added to the cluster as auto-expand feature.

There could be another scenario where cluster creation flow broke and stopped due to timeout of osd activation. This mostly might happen due to firewalld and required ports closed issue. Verify if the required ports are open on the node, and better remove and add the new disk. Once done follow the below steps
* Remove /var/lib/ceph directory if exists
* Use partprobe command to remove partitions of the disks
* Remove all the mounts from these disks and their partitions
* Remove and add new disk
* Confirm and make sure all the required ports are opened on the storage node
* Re-start the storage node
* Remove the node records from USM database
* Re-start salt-minion service on storage node
* Re-trigger the cluster creation flow from USM (nodes would be discovered as un-accepted)

### Post actions failed after cluster creation
There are few post steps which happen once cluster is created, as helper for the cluster. These steps mostly use calamari running on one of the MON nodes of the cluster to make changes to the underlying cluster and any reason for these steps to fail, would be mostly related to calamari only.

The main steps which are involved post cluster creation are -
* Updation of latest cluster status
* Removal of default created pool (rbd)
* Creation of default erasure coded profiles
* Updation of crush map

Out of these steps, updation of crush map is the most important one because cluster could be created successfully with OSDs but crush map would be out of date.

But mostly these issues happen only if you see a “calamari start” failure while create cluster request. This again has been seen only in cases where mon node is not freshly installed one and has some lint from previous installation.
In this scenarios it’s always better to remove the cluster details from USM database (if cluster records are there use Unmanage + Forget feature). Clear all the nodes and re-create the cluster in USM.
