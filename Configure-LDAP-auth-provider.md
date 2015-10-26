* update the /etc/skyring/skyring.conf to use ldap provider
```
  "authentication": {
         "providerName": "ldapauthprovider",
         "configFile": "/etc/skyring/ldapauth.conf"
     }
```
* create a file /etc/skyring/ldapauth.conf which has the contents as below:
```
{
        "ldapserver": {
                "address": "192.168.122.219",
                "port": 389,
                "base": "cn=users,cn=accounts,dc=info,dc=com"
        },
        "userroles": {
                "defaultRole": "user",
                "roles": {
                        "user": 0,
                        "admin": 1,
                        "moderator": 2
                }
        }
}
```

sample file is available in $GOPATH//src/github.com/skyrings/skyring/conf/sample. copy the file to /etc/skyring and update based on your setup

* restart skyring 