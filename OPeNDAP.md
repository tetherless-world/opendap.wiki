[OPeNDAP](http://opendap.org) is a distributed system that allows researchers to present their various datasets to users in a common format, the DAP (Data Access Protocol) format. The DAP format is then accessible through various client applications, such as matlab, pydap, ferret, IDL, etc.

Hyrax is the next generation server from OPeNDAP. It utilizes a modular design that employs a light weight Java servlet called ([OPeNDAP Lightweight Front-end Servlet](http://www.opendap.org/download/hyrax?q=olfs)) to provide the public-accessible client interface, and a back-end daemon, the [BES](http://www.opendap.org/download/hyrax?q=BES_software), to handle the heavy lifting. The BES loads various dynamic modules at run time to handle the loading, manipulation, and transformation of datasets. The [configuration for the BES](http://docs.opendap.org/index.php/Hyrax_-_BES_Configuration) is specified in a file called `bes.conf` and controls what modules are loaded and what data is served.

OPeNDAP can read csv, netcdf, hdf4, hdf5, cedar dbf, cdc, jgofs, fits, freeform formats.

### Installing OPeNDAP

The [Installation instructions](http://docs.opendap.org/index.php/Hyrax_-_Installation_Instructions) are too informal and not specific enough. Here, we try to provide a more useful outline for how to install OPeNDAP.

A lot of the builds are listed at http://www.opendap.org/pub/source/.

### Serving data with OPeNDAP

***Q:*** How do you load data into an opendap server?
* You throw the files in a directory and point OPeNDAP at that directory. For example, see http://opendap.rpi.edu/

### What is next?

* [[OPeNDAP Provenance]]