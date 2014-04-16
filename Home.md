Provenance trace and pingback services for [[OPeNDAP]], using [Prizms](https://github.com/timrdf/prizms/wiki).

[[Presentation: 2014 04 16 TWed]]

Approach:

* Make it easier to install OPeNDAP with our own [[OPeNDAP Installer]].
* Model the [provenance of OPeNDAP](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance) system and modules using [PROV-O](http://www.w3.org/TR/prov-o/).
    * Use [DOAP](https://github.com/edumbill/doap/wiki) vocabulary to model software components.
    * Model OPeNDAP's [SVN repository changes using PROV-O](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#wiki-analyzing-the-svn-repository).
    * Create a [PROVenance for Version Control Systems](https://github.com/timrdf/pvcs/wiki) ([PVCS](http://prefix.cc/pvcs)) extension to PROV-O.
    * Serve the *structural* provenance using [Prizms](https://github.com/timrdf/prizms/wiki), which lists it [on datahub.io](http://datahub.io/dataset/twc-opendap).
* Modify OPeNDAP response handlers to include the *behavioral* provenance of its processing.
    * Create a new [[OPeNDAP PROV Module]].
    * Model the transformations using [COGS](https://github.com/timrdf/pml/wiki/COGS).
    * Include [prov:has_provenance](http://www.w3.org/TR/prov-aq/#content-negotiation-redirection-and-link-headers) Link in HTTP responses, [served up by Prizms](https://github.com/tetherless-world/opendap/wiki/Use-case%3A-mockup-tracer#wiki-processing-data-from-opendap-using-http).
    * Include [prov:pingback](http://www.w3.org/TR/prov-aq/#provenance-pingback) Link in HTTP responses, [accepted and served up by Prizms](https://github.com/tetherless-world/opendap/wiki/Use-case%3A-mockup-tracer#wiki-reporting-derivations-of-opendap-requests).
* Apply to use cases
    * [[Our branch of OPeNDAP]] adds the [[OPeNDAP PROV Module]] and is hosted at http://opendap.tw.rpi.edu.
    * [[Use case: mockup tracer]]
    * [[Use case: Disneyland]]

Note: We use the term *structural* to refer to any provenance that exists **before** OPeNDAP handles a request, and the term *behavioral* to refer to any provenance creating **during** the OPeNDAP's handling of a request.
