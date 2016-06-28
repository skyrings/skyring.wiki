####Configuring USM-Server Ports:#
**Skyring Service :**
```
      With Https    : sudo firewall-cmd --zone=public –add-port=10443/tcp
      Without Https : sudo firewall-cmd --zone=public –add-port=8080/tcp
```
**Salt-Master Service :** 
```
      sudo firewall-cmd --zone=public –add-port=4505-4506/tcp
```
**Graphite-Web Access :**  
```
      sudo firewall-cmd --zone=public --add-port=10080/tcp
```
**Push Data To Graphite Server :** 
```
sudo firewall-cmd --zone=public –add-port=2003/tcp
```
5. **Ceph Installer :** sudo firewall-cmd --zone=public –add-port=8181/tcp
6. **Redirection :**
      * sudo firewall-cmd --zone=public --add-port=443/tcp
      * sudo firewall-cmd --zone=public –add-port=80/tcp

####Configuring Monitor node Ports:#
1. **Calamari Server :** sudo firewall-cmd --zone=public –add-port=8002/tcp
2. **For Ceph :** sudo firewall-cmd --zone=public --add-port=6789/tcp 

####Configuring Osd node Ports:#
1. **For Ceph :** sudo firewall-cmd --zone=public –add-port=6800-7300/tcp

(SSH port is needed by all the nodes, By default it is opened in all the RHEL nodes)


