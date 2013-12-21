Provenance trace and pingback services for [[OPeNDAP]] using [Prizms](https://github.com/timrdf/prizms/wiki).
Approach:

* Model the [provenance of OPeNDAP](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance) system and modules using [PROV-O](http://www.w3.org/TR/prov-o/).
    * [OPeNDAP provenance modeling sketch (hackpad)](https://hackpad.com/PROV-of-OpeNDAP-NR2tfskTAEA)
    * Use [DOAP](https://github.com/edumbill/doap/wiki) vocabulary to model software components.
    * Align with modeling by http://git2prov.org
* Serve the provenance using [Prizms](https://github.com/timrdf/prizms/wiki).
* Modify OPeNDAP response handlers to include the provenance of its processing.

