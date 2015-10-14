#### Development Setup #

#####PREREQUISITES#

- Fedora 22 or equivalent RHEL version
- golang
- MongoDB
- InfluxDB
- Saltstack
- hg
- python, python-devel, python-cpopen, python-paramiko

#####Setup #

######Disable firewalld and reboot the system #

```
systemctl stop firewalld    
systemctl disable firewalld   
reboot
```

######Install Golang #

Install the latest version of golang:

```
yum install golang
```

######Set the environment variables #

`GOPATH` - The `GOPATH` environment variable specifies the location of your workspace. Set the GOPATH to the root of the GO source code directory. For more information checkout the below links:
  
 * https://github.com/golang/go/wiki/GOPATH  
 * https://golang.org/doc/code.html#GOPATH  
 * http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html

```
export GOPATH=$HOME/work  
```

`GOROOT` - Set the `GOROOT` where the go binary distribution is installed. It is usually at /usr/lib/golang with the current version of go. But if you are installing the Go tools to a different location(using a tarball), you must set the GOROOT environment variable systemctlto point to the directory in which it was installed.

```
export GOROOT=/usr/lib/golang  
```

`PATH` - For convenience, add the workspace's bin subdirectory to your PATH

``` 
export PATH=$PATH:$GOPATH/bin  
```

######Install python and other tools #

```
yum install  python python-devel python-cpopen python-paramiko hg 
```

######Install salt master #

Install salt master:  

```
sudo yum install salt-master 
``` 

Enable and start the salt-master:

```  
systemctl enable salt-master  
systemctl start salt-master
```

######Install and configure InfluxDB #

Install InfluxDB:  

```
wget http://influxdb.s3.amazonaws.com/influxdb-0.9.4.2-1.x86_64.rpm   
yum install influxdb-0.9.4.2-1.x86_64.rpm 
```

Enable and start InfluxDB:

```  
systemctl enable influxdb  
systemctl start influxdb  
```

Connect to InfluxDB:
  
For convenience, add the InfluxDB installation directory to your PATH  

```
export PATH=$PATH:/opt/influxdb  
```

Now connect to InfluxDB using the influx command line interface  
influx

Execute the below commands on the 'influx' shell:  
Create Database:

```  
CREATE DATABASE collectd  
```

Create InfluxDB User:  

```
CREATE USER admin WITH PASSWORD 'admin'
```
Grant the privileges:  

```
GRANT ALL
    ON collectdInfluxDB
    TO admin
```

For more details check out the below link:  
https://influxdb.com/docs/v0.9/introduction/installation.html

######Install and configure MongoDB #

Install MongoDB:    

```
yum install mongodb mongodb-server  
```
Enable and start MongoDB:  

```
systemctl enable mongod   
systemctl start mongod  
```

Connect to MongoDB:  
Connect to MongoDB using the mongo command line interface   
mongo

Execute the below commands on the 'mongo' shell:  

Create Database:  
use skyring  
systemctl

Create MongoDB User:  

```
db.createUser( { "user" : "admin",
                 "pwd": "admin",
                 "roles" : ["readWrite", "dbAdmin", "userAdmin"] })
```

######Download the source #

SkyRing development happens in gerrithub.io. No patches will accepted directly through github. You need to have have an account with  gerrithub.io to login and download the sources. 

Create the directories to download the source code:  

```
mkdir -p $GOPATH/src/github.com/skyrings  
cd $GOPATH/src/github.com/skyrings
```

Type the below command to download the source and make sure that you replaced the username with your usernme:  

SSH:

```  
git clone ssh://username@review.gerrithub.io:29418/skyrings/skyring
```

HTTP:

```  
git clone https://username@review.gerrithub.io/a/skyrings/skyring
```

Anonymous HTTP(gerrithub account not required. For trial only. Will not be able to push patches): 
git clone https://review.gerrithub.io/skyrings/skyring

Alternatively for testing purposes, you can download sources using 'go get' command. 

```
go get github.com/skyrings/skyring
```

######Building the source #

Change to source code directory:  

```
cd $GOPATH/src/github.com/skyrings/skyring
```

Build the source:  

```
make
```

Once the build is done the executable will placed in `$GOPATH/bin`

######Configuration Files and  Misc items #

Copy the salt template files:   

```
cd $GOPATH/src/github.com/skyrings/skyring  
mkdir -p /srv/salt/   
cp -f salt/* /srv/salt/
```

Create the configuration directory and copy the config files:  

```
cd $GOPATH/src/github.com/skyrings/skyring/conf/sample/  
mkdir -p /etc/skyring   
mkdir -p /etc/skyring/providers.d   
cp skyring.conf.sample /etc/skyring/skyring.conf   
cp authentication.conf.sample /etc/skyring/authentication.conf   
cp providers.d/ceph.conf.sample /etc/skyring/providers.d/ceph.conf    
cp providers.d/gluster.conf.sample /etc/skyring/providers.d/gluster.conf   
```

Create logging directory:  

```
mkdir -p /var/log/skyring   
chmod 777 /var/log/skyring  
```

######Configuring the server #

Update the value of field config.host in `/etc/skyring/skyring.conf` as below -

```
{
    "config": {
        "host":"&lt;<b>IP of the node</b>&gt;",
        "httpPort":8080,
        "supportedVersions":[1]
    },
    .....
}
```

######Configuring the salt reactor(s) #

Add the below entry at the last in /etc/salt/master

```
reactor:
    - 'salt/minion/*/start':
        - /srv/salt/push_event.sls
```

Re-start the salt-master after the changes using command -
`systemctl restart salt-master`

######Starting the server #

To start the server:  

```
PYTHONPATH=~/.local/lib/python2.7/site-packages skyring
```