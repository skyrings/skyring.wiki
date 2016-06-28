####Configuring USM-Server Ports:#
######Skyring Service :#
```
      With Https    : sudo firewall-cmd --zone=public --add-port=10443/tcp
      Without Https : sudo firewall-cmd --zone=public --add-port=8080/tcp
```
######Salt-Master Service :#
```
      sudo firewall-cmd --zone=public --add-port=4505-4506/tcp
```
######Graphite-Web Access :#
```
      sudo firewall-cmd --zone=public --add-port=10080/tcp
```
######Push Data To Graphite Server :#
```
      sudo firewall-cmd --zone=public --add-port=2003/tcp
```
######Ceph Installer :#
```
      sudo firewall-cmd --zone=public --add-service=ceph-installer
```
######Redirection :#
```
      sudo firewall-cmd --zone=public --add-port=443/tcp
      sudo firewall-cmd --zone=public --add-port=80/tcp
```

####Configuring Monitor node Ports:#
######Calamari Server :#
```
      sudo firewall-cmd --zone=public --add-port=8002/tcp
```
######For Ceph :#
```
      sudo firewall-cmd --zone=public --add-port=6789/tcp 
```

####Configuring Osd node Ports:#
######For Ceph :#
```
      sudo firewall-cmd --zone=public --add-port=6800-7300/tcp
```

**(SSH port is needed by all the nodes, By default it is opened in all the RHEL nodes)**


