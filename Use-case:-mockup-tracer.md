### What is first

* We assume that OPeNDAP is installed; see [[OPenDAP Installer]].
* This simple example highlights how we've added [[OPeNDAP Provenance]].
* This example requires our [[OPeNDAP PROV Module]], maintained within [[our branch of OPeNDAP]].

### What we will cover

This page walks through an end-to-end example of loading data into OPeNDAP, requesting it, accessing the provenance of the request, reporting downstream derivations back to the server, and finally serving pointers to downstream derivations.

### Let's get to it

See [[our branch of opendap]] about the similarities and differences between `/opt/opendap/branch/share/hyrax` and `/opt/opendap/hyrax-1.8_1/share/hyrax` (they're both opendap roots, the former has prov_module and sits around our GitHub, the latter doesn't and comes straight from opendap.org's SVN).

#### Sequence diagram

The following activity diagram illustrates the use case; clicking it will give you a PDF containing hyperlinks.

<a href="https://raw.github.com/tetherless-world/opendap/master/doc/mockup-tracer.pdf">
<img src="https://raw.github.com/tetherless-world/opendap/master/doc/mockup-tracer.png"
     alt="sequence diagram for mockup tracer use case"
     width="700px"/>
</a>

#### Loading data into OPeNDAP

Data is loaded into OPenDAP by placing files into its **BES.Catalog.catalog.RootDirectory**, which is a [configuration variable](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Installer#configuring-opendap). This directory is analogous to Apache's "htdocs" directory; you plop files into it, and they get served. On our machine, the RootDirectory is `/opt/opendap/branch/share/hyrax`. We'll create our own little corner of the RootDirectory for this example with `cd /opt/opendap/branch/share/hyrax; mkdir ipaw2014/mockup-tracer` and steal some [OPeNDAP-able file that already exists](http://opendap.rpi.edu/opendap/hyrax/ESG/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc) (while [remembering where it came from](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh), of course).

```
lebot@opendap:/opt/opendap/branch/share/hyrax/share/hyrax/ipaw2014/mockup-tracer$ pcurl.sh http://opendap.rpi.edu/opendap/hyrax/ESG/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc

lebot@opendap:/opt/opendap/branch/share/hyrax/share/hyrax/ipaw2014/mockup-tracer$ ls -lt
total 1592
-rw-r--r-- 1 lebot tw    6268 2014-01-23 15:39 b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.prov.ttl
-rw-r--r-- 1 lebot tw 1620480 2014-01-23 15:39 b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc
```

#### Accessing data from OPeNDAP

First, we need to make sure [OPeNDAP server is running](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Installer#running-opendap).

##### Accessing data from OPeNDAP using HTTP

OLFS is an OPeNDAP module that provides HTTP access, rooted in our case at http://opendap.tw.rpi.edu/tomcat/opendap/. So, the example directory that we made `/opt/opendap/branch/share/hyrax/ipaw2014/mockup-tracer` ~= http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/contents.html.

##### Accessing data from OPeNDAP using the Command Line

The OPeNDAP server can be accessed at a particular port. The following interaction shows the data listing for our `ipaw2014/mockup-tracer` directory.

```
/opt/opendap/branch/share/hyrax/bin/bescmdln -h localhost -p 10022

BESClient> show catalog;
        ...
        name: ipaw2014
        ...
BESClient> show catalog for "ipaw2014";
        ...
        name: mockup-tracer
        ...
BESClient> show catalog for "ipaw2014/mockup-tracer";

dataset
    catalog: catalog
    count: 2
    lastModified: 2014-01-23T15:39:31
    name: ipaw2014/mockup-tracer
    node: true
    size: 4096
    dataset
        catalog: catalog
        lastModified: 2014-01-23T15:39:31
        name: b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc
        node: false
        size: 1620480
        serviceRef: dap
    dataset
        catalog: catalog
        lastModified: 2014-01-23T15:39:31
        name: b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.prov.ttl
        node: false
        size: 6268
```

#### Processing data from OPeNDAP using HTTP

OPeNDAP allows the client to request certain processing of a file within the request itself. For example, to filter the data elements in [b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc](http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc) and return only the portion of the file, one can request the URL http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.ascii?date[0:1:239],ndcur[0:1:239],time_written[0:1:239].

We'll pretend that our client is someone on provenanceweb.org, and request a filtered version of b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc using:

```
lebot@provenanceweb:$ cd /home/prizms/prizms/provenanceweb/data                                 # Go to our data root.
lebot@provenanceweb:$ cd source/provenanceweb/opendap-mockup-tracer/version/2014-Jan-28/source # Situate our retrieval.

lebot@provenanceweb:$ pcurl.sh 'http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.ascii?date%5B0:1:239%5D,ndcur%5B0:1:239%5D,time_written%5B0:1:239%5D' -n 1-239 -e txt

lebot@provenanceweb:$ ls -lt
-rw-r--r-- 1 provenanceweb www-data  7020 2014-01-28 20:08 1-239.txt.prov.ttl
-rw-r--r-- 1 provenanceweb www-data 10192 2014-01-28 20:08 1-239.txt
```

The downstream client hosts its copy at [1-239.txt](http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/source/1-239.txt), with provenance about it at [1-239.txt.prov.ttl](http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/source/1-239.txt.prov.ttl). At this point, the derivation of opendap.tw's resource is merely a copy. Although more complicated derivations are more interesting, we keep it simple here and report provenanceweb.org's copy back to opendap.tw. Because we want the downstream to remember (and use) the pingback URI, capturing the HTTP Headers becomes very important. [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh) doesn't do it (yet), but [pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.py) does ([issue 31](https://github.com/tetherless-world/opendap/issues/31)).

When the server has the [prov_module](OPeNDAP PROV Module) installed and [configured](https://github.com/tetherless-world/opendap/wiki/OPeNDAP%20PROV%20Module#wiki-configuration), the client's request for the filtered version of b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc will result in a provenance record placed within Prizms' [data root](https://github.com/timrdf/csv2rdf4lod-automation/wiki/csv2rdf4lod-automation-data-root) (`/home/prizms/prizms/opendap/data/source/`). The prov_module first [names the request](https://github.com/tetherless-world/opendap/blob/master/opendap/prov_module/ProvReporter.cc#L152) using the date (as YYYYMMdd and epoch) and a short UUID. It also creates the [directory structure based on that name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization), rooted at the "[abstract dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Dataset-granularities:-Abstract-vs.-Versioned-vs.-Layer)" location `/home/prizms/prizms/opendap/data/source/us/opendap-prov`  (e.g. "/version/20140128-1390939889-ab12/source/"). See [[OPeNDAP PROV Module]] for more details on implementation and functionality.

The OPeNDAP prov_module returns "Link" headers in its HTTP Response, similar to the following.

```
HTTP/1.1 200 OK
Link: <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140128-1390939889-ab12>;
  rel="http://www.w3.org/ns/prov#has_provenance";
  anchor="http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140128-1390939889-ab12/response"
Link: <http://opendap.tw.rpi.edu/prov-pingback/20140128-1390939889-ab12/mykey>;
  rel="http://www.w3.org/ns/prov#pingback";
```

After the request, we can see the provenance record on the server's file system:

```
$ cd /home/prizms/prizms/opendap/data/source/
$ cat us/opendap-prov/version/20140128-1390939889-ab12/source/opendap-provenance.ttl

@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix prov:    <http://www.w3.org/ns/prov#>.

@base <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140128-1390939889-ab12/>.

<response> a prov:Entity;
   dcterms:format <http://provenanceweb.org/formats/pronom/fmt/286>;
.
...
```

The Prizms cron will [invoke the publication trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers#4-publication-triggers) for dataset [source/us/opendap-prov](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/publish.sh) to publish the unpublished provenance record as the [void](http://www.w3.org/TR/void/):Dataset http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140128-1390939889-ab12 ([named graph](http://opendap.tw.rpi.edu/graph/http/opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140128-1390939889-ab12)). Notice that this is the same URI that OPeNDAP points to with its "HTTP http://www.w3.org/ns/prov#has_provenance Response Header Link" shown above.

Unfortunately, there will be a delay between the time that OPeNDAP reports the "has_provenance" and "pingback" URLs, and the time that they are available for request. This is because Prizms uses a poll-based cron and is not event based. As a stopgap, we'll try to tighten up Prizms' cron so that we can rerun it more regularly than it's current nightly interval. We'd be happy to hear any suggestions you may have for how to address this current technological limitation. Also, there is a [limit to the number of requests](https://github.com/tetherless-world/opendap/issues/35).

#### Reporting derivations of OPeNDAP requests

POST [our provenance](http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/source/1-239.txt.prov.ttl) to the [pingback URL](http://opendap.tw.rpi.edu/prov-pingback/20140128-1390939889-ab12/mykey) that we were given when we requested the [file](http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.ascii?date%5B0:1:239%5D,ndcur%5B0:1:239%5D,time_written%5B0:1:239%5D):

```
curl --data-urlencode provenance=http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/source/1-239.txt.prov.ttl http://opendap.tw.rpi.edu/prov-pingback/20140128-1390939889-ab12/mykey
```

POSTing to the URI above will result in a DCAT access metadata record placed within Prizms' [data root](https://github.com/timrdf/csv2rdf4lod-automation/wiki/csv2rdf4lod-automation-data-root) (`/home/prizms/prizms/opendap/data/source/`). Beyond the "host" and "port" parameters to [prov-pingpback.py](https://github.com/timrdf/prizms/blob/master/src/python/prov-pingback.py), the `--cr-base-uri` and `--cr-conversion-root` parameters are assigned values http://opendap.tw.rpi.edu and `/home/prizms/prizms/opendap/data/source`, respectively, according to [SDV Organization conventions](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization) (see [Prizms notes on prov-pingback.py](https://github.com/timrdf/prizms/wiki/prov-pingback)). The curl command above results in a new "versioned dataset" on the server file system within the Prizms data root. The first three portions of the version identifier (e.g. `20140128-1390939889-ab12`) are the same as the request that led to a derivation, and the last portion (e.g. `e5fa38d0963746de046fc68183ac549e`) is the md5 of the provenance URL given by the downstream client.

```
lebot@opendap:$ cd /home/prizms/prizms/opendap/data/source
lebot@opendap:$ cd provenanceweb-org/prov-pingback/version/20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e
lebot@opendap:$ cat access.ttl

...
<http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e>
   a void:Dataset, dcat:Dataset, conversion:PingbackDataset;
   conversion:source_identifier  "provenanceweb-org";
   conversion:dataset_identifier "prov-pingback";
   prov:wasDerivedFrom :download_e5fa38d0963746de046fc68183ac549e;
.

:download_e5fa38d0963746de046fc68183ac549e
   a dcat:Distribution;
   dcat:downloadURL <http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/source/1-239.txt.prov.ttl>;
.
...
```

The prizms cron will [use cr-retrieve.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-cron.sh#L142) to trigger on the access metadata to retrieve it. It won't publish it, which is a good thing because we'll want to curate/verify it before we publish it. One could point to a virus that we just pulled onto the server!

```
lebot@opendap:$ cd /home/prizms/prizms/opendap/data/source
lebot@opendap:$ cd provenanceweb-org/prov-pingback/version/20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e
lebot@opendap:$ find
access.ttl
retrieve.sh
source
source/1-239.txt.prov.ttl
source/1-239.txt.prov.ttl.prov.ttl
source/cr-droid.ttl
```

[pr-aggregate-pingbacks.sh](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-aggregate-pingbacks.sh) verifies, publishes (e.g. http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e; [named graph](http://opendap.tw.rpi.edu/graph/http/opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e)), and aggregates all pingbacks  that the Prizms node receives (e.g. http://opendap.tw.rpi.edu/source/us/dataset/pr-aggregate-pingbacks/version/2014-Jan-29; [named graph](http://opendap.tw.rpi.edu/graph/http/opendap.tw.rpi.edu/source/us/dataset/pr-aggregate-pingbacks/version/2014-Jan-29)). It is enabled using the [Secondary Derived Datasets framework](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#wiki-enabling).

```
lebot@opendap:$ cd /home/prizms/prizms/opendap/data/source
lebot@opendap:$ cd us/pr-aggregate-pingbacks/version

lebot@opendap:$ ls -lt
drwxr-xr-x 5 prizms prizms 4096 2014-01-29 16:23 2014-Jan-29
lrwxrwxrwx 1 prizms prizms   85 2014-01-29 16:23 latest -> /home/prizms/prizms/opendap/data/source/us/pr-aggregate-pingbacks/version/2014-Jan-29

lebot@opendap:$ find latest
2014-Jan-29/source/provenanceweb-org-prov-pingback-20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e.ttl
2014-Jan-29/automatic/meta.ttl
2014-Jan-29/publish/us-pr-aggregate-pingbacks-latest.ttl.gz
2014-Jan-29/publish/us-pr-aggregate-pingbacks-2014-Jan-29.void.ttl
2014-Jan-29/publish/us-pr-aggregate-pingbacks-2014-Jan-29.sd_name
2014-Jan-29/publish/us-pr-aggregate-pingbacks-2014-Jan-29.ttl.gz
```


Next, we'll report back a second pingback saying that we derived the [Git logo](http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/manual/git.png) from the [OPeNDAP response](http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/mockup-tracer/b30.004.cam2.h0.DTV_zav.0100-01_cat_0119-12.nc.ascii?date%5B0:1:239%5D,ndcur%5B0:1:239%5D,time_written%5B0:1:239%5D):

```
curl --data-urlencode provenance=http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/manual/git.png.prov.ttl http://opendap.tw.rpi.edu/prov-pingback/20140128-1390939889-ab12/mykey
```

Similar to the previous pingback, a new dataset is created:

```
lebot@opendap:$ cd /home/prizms/prizms/opendap/data/source
lebot@opendap:$ cd provenanceweb-org/prov-pingback/version/20140128-1390939889-ab12-e7d583c1870e76fc25c363cd13f07276
lebot@opendap:$ cat access.ttl 

...
<http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140128-1390939889-ab12-e7d583c1870e76fc25c363cd13f07276>
   a void:Dataset, dcat:Dataset, conversion:PingbackDataset;
   conversion:source_identifier  "provenanceweb-org";
   conversion:dataset_identifier "prov-pingback";
   prov:wasDerivedFrom :download_e7d583c1870e76fc25c363cd13f07276;
.

:download_e7d583c1870e76fc25c363cd13f07276
   a dcat:Distribution;
   dcat:downloadURL <http://provenanceweb.org/source/provenanceweb/file/opendap-mockup-tracer/version/2014-Jan-28/manual/git.png.prov.ttl>;
.
...
```

And both appear in the pr-aggregated-pingbacks dataset:

```
lebot@opendap:$ cd /home/prizms/prizms/opendap/data/source
lebot@opendap:$ cd us/pr-aggregate-pingbacks/version/2014-Jan-29/source
lebot@opendap:$ ls

provenanceweb-org-prov-pingback-20140128-1390939889-ab12-e5fa38d0963746de046fc68183ac549e
provenanceweb-org-prov-pingback-20140128-1390939889-ab12-e7d583c1870e76fc25c363cd13f07276
```

### What is next

* OPeNDAP is sketching out provenance: https://scm.opendap.org/trac/ticket/2065
* The next [[Use case: Disneyland]]