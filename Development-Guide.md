#### Development Setup #

--Under Development--

#####PREREQUISITES#

- Fedora 22 or equivalent RHEL version
- golang
- MongoDB
- InfluxDB
- Saltstack
- hg
- python, python-devel, python-cpopen, python-paramiko

#####Setup #

######Install Golang #
Install the latest version of golang
yum install golang

######Set the environment variables #
GOPATH - set the GOPATH to the root of the GO source code directory. For more information checkout the below links:  
https://github.com/golang/go/wiki/GOPATH  
https://golang.org/doc/code.html#GOPATH

GOROOT
######Install salt master #


######Install influxdb #
install,create user, create database, grant privilages
https://influxdb.com/docs/v0.9/introduction/installation.html

######Install influxdb #
yum install mongodb
yum install mongodb-server
service mongod start
mongo
db.createUser( { "user" : "admin",
                 "pwd": "admin",
                 "roles" : ["readWrite", "dbAdmin", "userAdmin"] })


######Download the source #
git clone ssh://username@review.gerrithub.io:29418/skyrings/skyring

######Start Services #
-- salt-master

######Other #
sudo python setup.py install
sudo cp -f salt/* /srv/salt/
create the config directory
create logs folder
