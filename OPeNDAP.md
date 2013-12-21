OPeNDAP is a distributed system that allows researchers to present their various datasets to users in a common format, the DAP (Data Access Protocol) format. The DAP format is then accessible through various client applications, such as matlab, pydap, ferret, IDL, etc...

Hyrax is the next generation server from OPeNDAP. It utilizes a modular design that employs a light weight Java servlet (aka OLFS) to provide the public-accessible client interface, and a back-end daemon, the BES, to handle the heavy lifting. The BES loads various dynamic modules at run time to handle the loading, manipulation, and transformation of datasets.

http://opendap.org - Main Web site
http://docs.opendap.org/index.php/Hyrax_-_Installation_Instructions - Hyrax Installation Instructions
