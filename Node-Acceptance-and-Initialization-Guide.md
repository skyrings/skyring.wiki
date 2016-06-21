 This document will provide details about the process of accepting and initializing nodes via Skyring REST API.

#####STORING UN MANAGED NODE:#
The prerequisite for accepting/initializing node is salt-minion(node) has to be pointed to salt-master(RHSC-Server). This can be achieved with the help of ceph installer. Use the following command to achieve this : 
```
curl http://<server hostname>:8181/setup/ | bash
```
When salt-master receives the salt-minion intimation then it will notify the RHSC – Server. When RHSC – Server Receives the intimation it will store the **hostname** and **fingerprint** of the corresponding minion in db and state of the node is marked as unknown. This node is also called as **un-managed** node.
```
REST API  for displaying un-managed node is :
		GET – http://server-ip/api/v1/unmanaged_nodes
```
(In RHSC2 unaccepted nodes are also called as un-managed nodes / discovered nodes)

#####ACCEPTING NODE :#
For accepting node hostname and fingerprint  of the node is required.
```
REST API  for accept node is :
		POST – http://server-ip/api/v1/unmanaged_nodes/{hostname}/accept
		BODY - { "hostname": "dhcpXX-YYY.lab.eng.blr.redhat.com",
			     "fingerprint" : "nodes-finger-print" }		
```
When accept request is sent, The RHSC – Server will receive the request and invoke the corresponding function, The function will create asynchronous task for accepting the node. Because of asynchronous task that accepting nodes process happens in parallel. Accepting node happens locally (in server), it does not involve any interaction with the minions(nodes).

(Note : Acceptance is possible even when the node (also called minion) is in down state)

If the node is accepted then it is moved from unknown state to initializing state.
```
	REST API  for displaying accepted nodes is :
		GET – http://server-ip/api/v1/nodes
```
