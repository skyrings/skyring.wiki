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
GOPATH - The GOPATH environment variable specifies the location of your workspace. Set the GOPATH to the root of the GO source code directory. For more information checkout the below links:  
https://github.com/golang/go/wiki/GOPATH  
https://golang.org/doc/code.html#GOPATH  
http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html  
export GOPATH=$HOME/work  

GOROOT - Set the GOROOT where the go binary distribution is installed. It is usually at /usr/lib/golang with the current version of go. But if you are installing the Go tools to a different location(using a tarball), you must set the GOROOT environment variable to point to the directory in which it was installed.  
export GOROOT=/usr/lib/golang  

PATH - For convenience, add the workspace's bin subdirectory to your PATH  
export PATH=$PATH:$GOPATH/bin  

######Install python and other tools #
yum install  python, python-devel, python-cpopen, python-paramiko hg 

######Install salt master #
Install salt master:  
sudo yum install salt-master 
 
Enable and start the salt-master:  
systemctl enable salt-master  
systemctl start salt-master

######Install influxdb #
Install InfluxDB:  
wget http://influxdb.s3.amazonaws.com/influxdb-0.9.4.2-1.x86_64.rpm   
yum localinstall influxdb-0.9.4.2-1.x86_64.rpm 

Enable and start InfluxDB:  
systemctl enable influxdb  
systemctl start influxdb  

Create Database:  
CREATE DATABASE collectd  

Create InfluxDB User:  
CREATE USER admin WITH PASSWORD 'admin'

Grant the privileges:  
GRANT ALL
    ON collectd
    TO admin

For more details check out the below link:  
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