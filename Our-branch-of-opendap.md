### What is first


### What we will cover

This page describes how we are coordinating the [tetherless-world branch](https://scm.opendap.org/svn/branch/tetherless-world) at the "authoritative" OPeNDAP SVN with [our GitHub repository](https://github.com/tetherless-world/opendap). http://opendap.tw.rpi.edu deploys our branch of OPeNDAP.

### Let's get to it

We have a branch on the opendap SVN: https://scm.opendap.org/svn/branch/tetherless-world/

This branch is kept in sync with our GitHub repository.

The branch instance of OPeNDAP is installed in `/opt/opendap/branch`. Add the bin directory to your path and you should be able to start and stop the BES

http://opendap.tw.rpi.edu/tomcat/opendap/data/nc/contents.html is running against the branched version of the BES with the prov module. From http://opendap.tw.rpi.edu/tomcat/opendap/version/, you’ll see the prov_module in there at version 0.0.1.