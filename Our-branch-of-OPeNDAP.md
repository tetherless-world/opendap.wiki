### What is first

* The production version of OPeNDAP lives at https://scm.opendap.org/svn/trunk.
* We have a branch hosted in the same repository at https://scm.opendap.org/svn/branch/tetherless-world.
* We coordinate that branch with our GitHub repository https://github.com/tetherless-world/opendap.
    * Our branch adds an [[OPeNDAP Installer]].
    * Our branch adds an [[OPeNDAP PROV Module]].
* Our GitHub repository is deployed at http://opendap.tw.rpi.edu/tomcat/opendap/.

### What we will cover

This page describes how we are coordinating our OPeNDAP GitHub repository, our branch of OPeNDAP, and the production trunk of OPeNDAP.

### Let's get to it

#### Production 1.8.1 from opendap.org's SVN

* `/opt/opendap/hyrax-1.8_1/share/hyrax` is "production" OPeNDAP from SVN, using our [[OPeNDAP Installer]] and [hyrax-1.8_1.conf](https://github.com/tetherless-world/opendap/blob/master/opendap/conf/hyrax-1.8_1.conf)

#### Production 1.9.1 from opendap.org's SVN

* `/opt/opendap/hyrax-1.9_1/share/hyrax` is "production" OPeNDAP from SVN, using our [[OPeNDAP Installer]] and [hyrax-1.9_1.conf](https://github.com/tetherless-world/opendap/blob/master/opendap/conf/hyrax-1.9_1.conf).

#### Development (with prov_module) from tetherless-world's GitHub

* `/opt/opendap/branch/share/hyrax` is "branch" OPeNDAP from GitHub, performed manually.

The branch instance of OPeNDAP is installed in `/opt/opendap/branch`. Add the bin directory to your path and you should be able to start and stop the BES. The branch instance of OPeNDAP (with the PROV module) appears at http://opendap.tw.rpi.edu/tomcat/opendap/data/nc/contents.html. From http://opendap.tw.rpi.edu/tomcat/opendap/version/, you’ll see the prov_module in there at version 0.0.1.

