### What is first

* Our motivation: [[OPeNDAP Provenance]]
* The solution described here follows the [W3C Provenance Access and Query](http://www.w3.org/TR/prov-aq/) document.
* The solution described here uses Prizms' [prov-pingback feature](https://github.com/timrdf/prizms/wiki/prov-pingback).

### What we will cover

This page describes how we follow the W3C Provenance and Access Query to publish the provenance of OPeNDAP requests.

### Let's get to it

https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#provenance-of-an-opendap-request-handling talks about how to configure our OPeNDAP provenance-capturing widget to situate its records into a Prizms-compliant SDV-organized file.

#### prov-pingback

"_A consumer of the resource, or some other system, may perform an HTTP POST operation to the pingback URI, with a request body containing **a list of provenance-URIs** for provenance records describing uses of the resource._" -[prov-aq](http://www.w3.org/TR/prov-aq/#provenance-pingback)

#### Authenticating to the prov-pingback Service with Request-Specific $p3c1a7-S@uc3

http://www.w3.org/TR/prov-aq/#provenance-pingback

see https://github.com/tetherless-world/opendap/issues/24

### What is next
