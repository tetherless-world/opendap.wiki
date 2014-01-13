### Shell-based installer

[install-opendap.sh](https://github.com/tetherless-world/opendap/blob/master/opendap/bin/install-opendap.sh) is a shell script to install [[OPeNDAP]].

The shell script takes a file path argumetn that lists the module versions that should be installed (See [spreadsheet](https://docs.google.com/spreadsheet/ccc?key=0An84UEjofnaydFRrUF9YWk03Y3NHNjJqUEg0NUhUZXc#gid=0) for a list of modules). For example, [hyrax-1.8_1.conf](https://github.com/tetherless-world/opendap/blob/master/opendap/conf/hyrax-1.8_1.conf) lists the following module versions that should be installed:

```
libdap/3.11.7
bes/3.11.0
dap-server/4.1.2
hdf5_handler/2.1.1
netcdf_handler/3.10.2
```


### Package-based installer

(will do after shell-based installer)

https://github.com/tetherless-world/opendap/issues/8