### What we will cover

### Let's get to it

#### Installing OPeNDAP

##### Shell-based installer

[install-opendap.sh](https://github.com/tetherless-world/opendap/blob/master/opendap/bin/install-opendap.sh) is a shell script to install [[OPeNDAP]].

The shell script takes a file path argument that lists the module versions that should be installed (See [spreadsheet](https://docs.google.com/spreadsheet/ccc?key=0An84UEjofnaydFRrUF9YWk03Y3NHNjJqUEg0NUhUZXc#gid=0) for a list of modules). For example, [hyrax-1.8_1.conf](https://github.com/tetherless-world/opendap/blob/master/opendap/conf/hyrax-1.8_1.conf) lists the following module versions that should be installed:

```
libdap/3.11.7
bes/3.11.0
dap-server/4.1.2
hdf5_handler/2.1.1
netcdf_handler/3.10.2
```

The installer prints its usage:

```
$install-opendap.sh
Usage:
   install-opendap.sh <path/to/module-list.conf>

 <path/to/module-list.conf> - a file listing the <module>/<version> to install.

see https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Installer#shell-based-installer
```

##### Package-based installer

(will do after shell-based installer)

https://github.com/tetherless-world/opendap/issues/8

#### Configuring OPeNDAP

Discussed on [2014-Jan-21](https://hackpad.com/OPeNDAPPROV-2014-Jan-21-d101g3OGf54); move that here.

Configuration is maintained in the OPeNDAP's `/etc/` directory, in "*.conf" files.

#### Running OPeNDAP

##### Checking OPeNDAP Status Manually

`ps -eaf | grep bes | grep -v grep` will show if the server is running.

##### Running OPeNDAP Manually

```
lebot@opendap:/opt/opendap/hyrax-1.9_1/bin$ ./besctl start
Starting the BES
Developer Mode: Not testing if BES is run by root
Developer Mode: Not setting group or user ids
OK: Successfully started the BES
PID: 32661 UID: 528
```

Or, a bit closer to an init.d type:

```
/opt/opendap/branch/bin/besctl start
```

The `-d` flag can be set to enable debugging, and accepts a file path for the log file, followed by a list of the modules to log (where "all" can also be used).

```
besctl start -d "/opt/opendap/branch/var/bes.debug,all"
```

Turns on debug mode and we can see what's going on. Logging just says "hey I got a request, request is being handled step 1, step 2, step 3, done".

The -d option you can specify a specific module. Or you can set to "all" which is what I did above. We could have replaced "all" with a comma separated list of modules that we wanted debug information from.

this one we would just see debugging from the prov module:
```
sudo /opt/opendap/branch/bin/besctl start -d "/opt/opendap/branch/var/bes.debug,prov"
```

##### Shutting down OPeNDAP Manually

```
sudo /opt/opendap/branch/bin/besctl stop
```

##### Running OPeNDAP with init.d

The script `besd` (e.g. /opt/opendap/hyrax-1.9_1/bin/besd) can go into `/etc/init_d`.


##### Changing the user

BES can be configured to use a different user and group than the user that starts the server.

To get the user ID/group ID, `cat /etc/passwd | grep prizms`

`/opt/opendap/branch/etc/bes/bes.conf` update to:

```
BES.User=prizms
BES.Group=prizms
```

If this option is used, sudo is required to start the server (since it is changing user).