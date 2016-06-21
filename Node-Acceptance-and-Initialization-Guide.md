 This document will provide details about the process of accepting and initializing nodes via Skyring REST API.

#####STORING UN MANAGED NODE:#
The prerequisite for accepting/initializing node is salt-minion(node) has to be pointed to salt-master(RHSC-Server). This can be achieved with the help of ceph installer. Use the following command to achieve this : 
```
curl http://<server hostname>:8181/setup/ | bash
```