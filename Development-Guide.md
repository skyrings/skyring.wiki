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
######Install salt master #
######Set the environment variables #
GOPATH
GOROOT

######Install influxdb #
install,create user, create database, grant privilages
https://influxdb.com/docs/v0.9/introduction/installation.html

######Download the source #
git clone ssh://username@review.gerrithub.io:29418/skyrings/skyring

######Start Services #
-- salt-master

######Other #
sudo python setup.py install
sudo cp -f salt/* /srv/salt/
create the config directory
create logs folder
