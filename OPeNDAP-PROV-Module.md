### What is first

* [[OPenDAP Provenance]]
* The OPeNDAP PROV Module is part of [[Our branch of OPeNDAP]]

### What we'll cover

This page introduces a new OPeNDAP module, *prov_module*, that records provenance of OPeNDAP requests.

### Let's get to it.

prov_module is created and builds. The methods are empty. Includes the ProvModule class, which is where things are registered with the BES Software Framework for our prov module. Created ProvReporter class. The report method is what we'll use. You can take a look at the dhi parameter to that method to see the kinds of things we can report. Configuration information will come from the TheBESKeys singleton, and logging is done against TheBESLog singleton. The Module class registered the reporter so will get called for any and all request documents. We just need to figure out which ones we want to handle (specifically any ones that have a get request).

#### Configuration

`/opt/opendap/branch/etc/bes/modules/prov.conf` will contain the solution to [#24](https://github.com/tetherless-world/opendap/issues/24).