[OPeNDAP](http://opendap.org) is a distributed system that allows researchers to present their various datasets to users in a common format, the DAP (Data Access Protocol) format. The DAP format is then accessible through various client applications, such as matlab, pydap, ferret, IDL, etc.

Hyrax is the next generation server from OPeNDAP. It utilizes a modular design that employs a light weight Java servlet called ([OPeNDAP Lightweight Front-end Servlet](http://www.opendap.org/download/hyrax?q=olfs)) to provide the public-accessible client interface, and a back-end daemon, the [BES](http://www.opendap.org/download/hyrax?q=BES_software), to handle the heavy lifting. The BES loads various dynamic modules at run time to handle the loading, manipulation, and transformation of datasets. The [configuration for the BES](http://docs.opendap.org/index.php/Hyrax_-_BES_Configuration) is specified in a file called `bes.conf` and controls what modules are loaded and what data is served.

OPeNDAP can read csv, netcdf, hdf4, hdf5, cedar dbf, cdc, jgofs, fits, freeform formats.

### Installing OPeNDAP

The [Installation instructions](http://docs.opendap.org/index.php/Hyrax_-_Installation_Instructions) are too informal and not specific enough. Here, we try to provide a more useful outline for how to install OPeNDAP.

A lot of the builds are listed at http://www.opendap.org/pub/source/.

### Serving data with OPeNDAP

***Q:*** How do you load data into an opendap server?
* You throw the files in a directory and point OPeNDAP at that directory. For example, see http://opendap.rpi.edu/

### OPeNDAP Materials

* [What Will OPeNDAP Do For Me?](http://www.opendap.org/support?q=whatDODS) lists client and servers.
* The ESIP Federation advocates [OPeNDAP](http://wiki.esipfed.org/index.php/Making_Science_Data_Easier_to_Use_with_OPeNDAP)
    * Remote Access to Data--at a sub-file level
    * Presents data in (mostly) format-independent model
* The three Dutch technological universities have a data center for publishing research datasets: http://data.3tu.nl/repository/ See an example of published data: http://data.3tu.nl/repository/uuid:6cb98f84-f0de-47d4-8a2c-d6aaeaf5db08
 
Also of interest is that they endorse netCDF and OPeNDAP, and are working on Linked Data.

### Publications that use OPeNDAP to do their analysis

* [Chahine et al., 2008, Fig.3](http://yly-mac.gps.caltech.edu/OCO/4raphael/Chahine_CO2_08%20copy.pdf)
    * See [ESIP](http://wiki.esipfed.org/index.php/Making_Science_Data_Easier_to_Use_with_OPeNDAP#Ferret.2FGrADS_Example) for files and commands.

### What is next?

* [[OPeNDAP Provenance]]