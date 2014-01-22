### What is first

* [[OPeNDAP]]
* Our first sketch of the modeling was at [this hackpad](https://hackpad.com/PROV-of-OpeNDAP-NR2tfskTAEA).
* We reuse the [DOAP vocabulary](https://github.com/edumbill/doap/wiki) to model software components.
* We will align with provenance modeling used by http://git2prov.org (see [Modeling VCS with PROV](https://github.com/timrdf/pvcs/wiki/Modeling-VCS-with-PROV))
* [[PROV Access and Query]] describes how we are publishing OPeNDAP's provenance.

### What we will cover

This page shows examples for modeling the provenance of different parts of the OPeNDAP system.

* [Analyzing the SVN repository](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#analyzing-the-svn-repository)
    * [Existing SVN tools](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#existing-svn-tools)
    * [PROV-O from SVN XML Logs: Our Seedling Dataset](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#prov-o-from-svn-xml-logs-our-seedling-dataset)
        * [An SVN Commit modeled as PROV](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#an-svn-commit-modeled-as-prov)
    * [Linking SVN files to OPeNDAP modules: A two-part problem](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#linking-svn-files-to-opendap-modules-a-two-part-problem)
        * [Problem 1/2: Knowing which SVN directories are "OPeNDAP Modules"](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#problem-12-knowing-which-svn-directories-are-opendap-modules)
        * [Problem 2/2: Grouping SVN Files by their Module/Directory Roots](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#problem-12-knowing-which-svn-directories-are-opendap-modules)
            * [Walking the connections from SVN Commits to OPeNDAP Module roots](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#walking-the-connections-from-svn-commits-to-opendap-module-roots)
* [Provenance of an OPeNDAP configuration](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#provenance-of-an-opendap-configuration)
* [Provenance of an OPeNDAP module](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#provenance-of-an-opendap-module)
* [Provenance of an OPeNDAP request handling](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#provenance-of-an-opendap-request-handling)
* [Provenance pingback](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#provenance-pingback)

### Let's get to it

#### Analyzing the SVN repository

##### Existing SVN tools

https://scm.opendap.org/svn/ contains a lot of the software modules and it could be analyzed to determine contribution attribution; That attribution could be modeled in PROV similar to http://git2prov.org does ([with improvements](https://github.com/timrdf/DataFAQs/wiki/FAqT-Services#git2prov)). Stackoverflow talks about [analyzing SVN repositories](http://stackoverflow.com/questions/960213/svn-analysis-tool) and mentions [[StatSVN]] ([applied to ant project](http://www.statsvn.org/demo/ant/)) and [svnplot](http://code.google.com/p/svnplot/). [TortoiseSVN](http://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-showlog.html) shows some analysis that could help inspire ideas for analysis, but it isn't likely to be useful as a tool.

Promising sources:
* SVN provides its [log as XML](SVN Log XML): `svn log -v --xml`: [tags.log](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/version/svn/manual/tags.log)
* [[StatSVN]] processes the SVN XML log into its own summary: [repo-statistics.xml](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/statsvn/version/2013-Dec-22/manual/repo-statistics.xml)

##### PROV-O from SVN XML Logs: Our Seedling Dataset

The following diagram ([pdf](https://github.com/tetherless-world/opendap/blob/master/doc/datasets.graffle.pdf)) illustrates the provenance of how we derived the PROV-O representation of the SVN's provenance. The process uses the [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization) and [Triggers](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers) pattern embodied by our [Prizms](https://github.com/timrdf/prizms/wiki) linked data publication framework. Most of the materials are available on the web, and many are version controlled in our [GitHub repository](https://github.com/tetherless-world/opendap) -- including [the xsl](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl) that converts SVN XML Log to PROV-O.

<img src="https://raw.github.com/tetherless-world/opendap/master/doc/datasets.graffle.png" width="600"/>

We can find a commit that modified a file in the "hdf5 handler" module. The specific version of the file that "hyoklee" committed is a prov:specializationOf the "latest" file that the SVN server hosts at https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa/download.sh. (The commented out assertions are awaiting some vocabulary creation before we put it to use)

###### An SVN Commit modeled as PROV

```
@prefix prov:   <http://www.w3.org/ns/prov#>.
@prefix rdfs:   <http://www.w3.org/2000/01/rdf-schema#>.
@prefix prv:    <http://purl.org/net/provenance/ns#>.
@prefix nfo:    <http://www.semanticdesktop.org/ontologies/nfo/#>.
@prefix nif:    <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#>.
@prefix schema: <http://schema.org/>.

<http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/commit/27563>
   #pvcs:Commit;
   a prov:Activity;
   prov:wasAttributedTo <http://opendap.tw.rpi.edu/source/opendap-org/id/developer/hyoklee>;
   prov:endedAtTime "2013-12-18T18:56:14.764583Z"^^xsd:dateTime;
   prov:wasInformedBy <http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/commit/27562>;
   prov:generated <http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/revision/27563/trunk/hdf5_handler/data.nasa/download.sh>;
   rdfs:comment """added support for symbolic linked NASA files.""";
.

<http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/revision/27563/trunk/hdf5_handler/data.nasa/download.sh>
   a prv:Immutable, nif:String, prov:Entity;
   schema:version "27563";
   #prov:value __contents of the file__
   #pvcs:hasHash [ nfo:hashAlgorithm, nfo:hashValue ];
   prov:specializationOf <http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/trunk/hdf5_handler/data.nasa/download.sh>;
.
<http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn/trunk/hdf5_handler/data.nasa/download.sh>
   #a pvcs:Mutable;
   a  nfo:FileDataObject, prov:Entity;
   nfo:fileName                                "/trunk/hdf5_handler/data.nasa/download.sh";
   prv:serializedBy <https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa/download.sh>;
   nfo:fileURL      <https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa/download.sh>;
.
```

##### Linking SVN files to OPeNDAP modules: A two-part problem

If we want to find all contributors to the "hdf5_handler" module, we need to know what files are in the module, and we need to know what SVN directory is the module's "root".

###### Problem 1/2: Knowing which SVN directories are "OPeNDAP Modules"

To enumerate the SVN root directories for the OpenDAP modules, we created [a new dataset](https://github.com/tetherless-world/opendap/tree/master/data/source/us/opendap-components) that provides the following description. We started this dataset from scratch because there is no existing authoritative list of OPeNDAP components. According to one developer, *There is no place that lists all the modules. The documentation is lacking. It's quite frustrating, actually.* Thus, the Linked Data catalog that we created can be a valuable resource for those interested in OPeNDAP components.

```
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix doap:    <http://usefulinc.com/ns/doap#>.
@prefix opendap-components_vocab: <http://opendap.tw.rpi.edu/source/us/dataset/opendap-components/vocab/>.

<http://opendap.tw.rpi.edu/id/component/hdf5_handler>
   a opendap-components_vocab:OPeNDAP_Component;
   dcterms:title "hdf5_handler";
   a opendap-components_vocab:Module;
   doap:repository <http://opendap.tw.rpi.edu/id/component/hdf5_handler/svn>;
   e1:svn_tags_root <https://scm.opendap.org/svn/tags/hdf5_handler>;
   dcterms:description "A BES dynamically loadable module...
.

<http://opendap.tw.rpi.edu/id/component/hdf5_handler/svn> 
   a doap:SVNRepository;
   doap:location <https://scm.opendap.org/svn/trunk/hdf5_handler>;
   doap:browse   <https://scm.opendap.org/svn/trunk/hdf5_handler> .
```

###### Problem 2/2: Grouping SVN Files by their Module/Directory Roots

To relate descendent files under a root back to its ancestors, we could use [Between The Edges](https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges) graph augmentation. This would allow us to get a path from, e.g. 
* `https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa/download.sh` to 
* `https://scm.opendap.org/svn/trunk/hdf5_handler` 

(where the first is mentioned from our [SVN commit PROV-O](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#an-svn-commit-modeled-as-prov), and the second is mentioned by our [OPeNDAP Components](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#problem-12-knowing-which-svn-directories-are-opendap-modules) dataset, both shown above).

It probably isn't prudent to run BTE against the entire SPARQL endpoint, so we'll query to find the SVN files that we're interested in. We can start with the following query against http://opendap.tw.rpi.edu/sparql, which also materializes a property chain inference for attribution across prov:specialization. We'll need to revisit the query to get ONLY the SVN files that we're interested in (see [[Modeling VCS with PROV]]). At first, it was too generally stated in PROV terms, with nothing specific to the VCS nature of our application. It also did not avoid selecting the SVN file paths that have already processed by BTE. Running it a second time would lead to process everything (or the same first 10,000) over and over again. We've [refined the query](https://github.com/tetherless-world/opendap/blob/ab7f466ed08129278f9a98bf8cf44349ffb3f41d/data/source/us/opendap-svn-file-hierarchy/src/svn-files.rq) to strike a good balance between generic PROV modeling and our VCS use case, and also filter away those that have already been processed.

```
prefix prov:   <http://www.w3.org/ns/prov#>
prefix schema: <http://schema.org/>

select distinct ?svn ?developer
where {
  ?commit a prov:Activity;
   prov:generated ?versioned .
  optional { ?commit prov:wasAttributedTo ?developer }
  ?versioned schema:version ?version;
     prov:specializationOf ?svn .
}
```

We'll situate our query results and BTE processing into its [own dataset](https://github.com/tetherless-world/opendap/tree/master/data/source/us/opendap-svn-file-hierarchy/version/2014-Jan-07) that SPARQL-queries for the SVN files and applies [between-the-edges.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py) to the result. BTE produces the following result and links the "download.sh" file to its parent directories `https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa` and `https://scm.opendap.org/svn/trunk/hdf5_handler` using **bte:broader**. BTE is available as part of Prizms, so it's at http://opendap.tw.rpi.edu/services/sadi/faqt/naming/between-the-edges.py. It can also be invoked locally from `$DATAFAQS_HOME/services/sadi/faqt/naming/between-the-edges.py`.

```
@prefix bte: <http://purl.org/twc/vocab/between-the-edges/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa/download.sh> 
    a bte:Node, bte:RDFNode;
    bte:broader <https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa>;
    bte:depth 5;
    bte:extension ".sh";
    bte:length 68;
    bte:netloc "scm.opendap.org";
    bte:path "/svn/trunk/hdf5_handler/data.nasa/download.sh";
    bte:scheme "https";
    bte:step "download.sh" .

<https://scm.opendap.org> a bte:Node;
    bte:depth 0 .

<https://scm.opendap.org/svn> a bte:Node;
    bte:broader <https://scm.opendap.org>;
    bte:depth 1;
    bte:step "svn" .

<https://scm.opendap.org/svn/trunk> a bte:Node;
    bte:broader <https://scm.opendap.org/svn>;
    bte:depth 2;
    bte:step "trunk" .

<https://scm.opendap.org/svn/trunk/hdf5_handler> a bte:Node;
    bte:broader <https://scm.opendap.org/svn/trunk>;
    bte:depth 3;
    bte:step "hdf5_handler" .

<https://scm.opendap.org/svn/trunk/hdf5_handler/data.nasa> a bte:Node;
    bte:broader <https://scm.opendap.org/svn/trunk/hdf5_handler>;
    bte:depth 4;
    bte:extension ".nasa";
    bte:step "data.nasa" .
```

At the moment, there are [zero](http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prv%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fnet%2Fprovenance%2Fns%23%3E%0D%0Aprefix+bte%3A++++%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fbetween-the-edges%2F%3E%0D%0A%0D%0Aselect+count%28distinct+%3Fsvn%29%0D%0Awhere+%7B%0D%0A%0D%0A+++%23+Avoid+processing+those+that+have+already+been+processed.%0D%0A+++filter+not+exists+%7B+%3Fsvn+a+bte%3ARDFNode+%7D%0D%0A%0D%0A+++%5B%5D+prv%3AserializedBy+%3Fsvn%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) of [87k](http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prv%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fnet%2Fprovenance%2Fns%23%3E%0D%0Aprefix+bte%3A++++%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fbetween-the-edges%2F%3E%0D%0A%0D%0Aselect+count%28distinct+%3Fsvn%29%0D%0Awhere+%7B%0D%0A%0D%0A+++%23+Avoid+processing+those+that+have+already+been+processed.%0D%0A+++%23filter+not+exists+%7B+%3Fsvn+a+bte%3ARDFNode+%7D%0D%0A%0D%0A+++%5B%5D+prv%3AserializedBy+%3Fsvn%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) SVN file paths that have not been processed.

```
prefix prv:    <http://purl.org/net/provenance/ns#>
prefix bte:    <http://purl.org/twc/vocab/between-the-edges/>

select count(distinct ?svn)
where {

   # Avoid processing those that have already been processed.
   #filter not exists { ?svn a bte:RDFNode }

   [] prv:serializedBy ?svn
}
```

###### Walking the connections from SVN Commits to OPeNDAP Module roots

The following query ([results](http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0APREFIX+bte%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fbetween-the-edges%2F%3E%0D%0A%0D%0Aselect+%3Fdev+%28count%28%3Ffile%29+as+%3Ffiles%29%0D%0Awhere+%7B%0D%0A++%3Ffile+bte%3Abroader%2B+%3Chttps%3A%2F%2Fscm.opendap.org%2Fsvn%2Ftrunk%2Fhdf5_handler%3E+.%0D%0A++optional+%7B+%3Ffile+prov%3AwasAttributedTo+%3Fdev+%7D%0D%0A%7D%0D%0Agroup+by+%3Fdev%0D%0Aorder+by+desc%28%3Ffiles%29&format=text%2Fhtml&timeout=0&debug=on)) uses SPARQL 1.1's [property paths](http://www.w3.org/TR/sparql11-query/#propertypaths) to show the number of files each developer committed for the "hdf5_handler". The property path allows us to walk the bte:broader property "transitively".

```
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX bte: <http://purl.org/twc/vocab/between-the-edges/>

select ?dev (count(?file) as ?files)
where {
  ?file bte:broader+ <https://scm.opendap.org/svn/trunk/hdf5_handler> .
  optional { ?file prov:wasAttributedTo ?dev }
}
group by ?dev
order by desc(?files)
```

Taking a step away from the SVN (into the abstract modelling of the Modules), this query should work. But it doesn't:

```
prefix prov:    <http://www.w3.org/ns/prov#>
prefix doap:    <http://usefulinc.com/ns/doap#>
prefix bte:     <http://purl.org/twc/vocab/between-the-edges/>
prefix opendap: <http://opendap.tw.rpi.edu/source/us/dataset/opendap-components/vocab/>

select ?dev (count(?file) as ?files)
where {
   <http://opendap.tw.rpi.edu/id/component/hdf5_handler>
      doap:repository [
         a doap:SVNRepository;
         doap:location ?root;
      ]
  .

  ?file bte:broader+ ?root .
  optional { ?file prov:wasAttributedTo ?dev }
}
group by ?dev
order by desc(?files)
```

#### Provenance of an OPeNDAP configuration

The BES loads modules dynamically, based on its "bes.conf" and the "*.conf" within "modules/". For example,

```
/opt/opendap/hyrax-1.8_1/etc/bes$ find .
.
./bes.conf
./modules
./modules/nc.conf
./modules/dap-server.conf
./modules/dap.conf
./modules/h5.conf
```

```
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix nfo: <http://www.semanticdesktop.org/ontologies/nfo/#> .
@prefix dcterms: <http://purl.org/dc/terms/license> .

# opendap config points to the data files, served in web at e.g.
# BES config
LOAD hdf5_handler/2.1.1
LOAD ncml_module/1.2.2
DATA ~/path/to/hdf_4.h5

<http://opendap.tw.rpi.edu/id/opendap/D9IH6677D3I6HDIHD36IHDI7DH>
    # The hash above is: HASH(config file, BES version that read it)
    a prov:Agent;
    prov:wasDerivedFrom
       <http://opendap.tw.rpi.edu/instances/software/hdf5_handler/2.1.1>,
       <http://opendap.tw.rpi.edu/instances/software/BES/3.12.0>,
       <http://opendap.tw.rpi.edu/instances/software/ncml_module/1.2.2/>,
       <http://opendap.tw.rpi.edu/instances/software/fileout_netcdf/1.2.1>;
    .
    prov:wasDerivedFrom :config_file_hash;
    # b/c BES set it up:
    prov:wasAttributedTo <http://scm.opendap.org/svn/tags/bes/3.9.2>;
.
```

#### Provenance of an OPeNDAP Module

Our module curation dataset points to the "tags root", which shows all versions of the module. The modeling (`e1:svn_tags_root`) should be updated once we understand the need better.

```
<http://opendap.tw.rpi.edu/id/component/hdf5_handler>
   a opendap-components_vocab:OPeNDAP_Component;
   dcterms:title "hdf5_handler";
   a opendap-components_vocab:Module;
   doap:repository <http://opendap.tw.rpi.edu/id/component/hdf5_handler/svn>;
   e1:svn_tags_root <https://scm.opendap.org/svn/tags/hdf5_handler>;
```

If we look at https://scm.opendap.org/svn/tags/hdf5_handler, we can see versions of the Module listed as directories (e.g. 1.2.0, 2.1.1, etc.). How should these different modules be modeled?

```
<http://opendap.tw.rpi.edu/id/component/hdf5_handler/1.2.0>
   a opendap-components_vocab:OPeNDAP_Component;
   dcterms:title "hdf5_handler version 1.2.0";
   prov:specializationOf <http://opendap.tw.rpi.edu/id/component/hdf5_handler>;
   schema:version "1.2.0";
.
```




https://scm.opendap.org/svn/tags/hdf5_handler

@Patrick, why did you strip out the links to the SVN? I'm digging them out of the titanpad history:

* http://scm.opendap.org/svn/tags/bes/3.9.2
* http://scm.opendap.org/svn/tags/hdf5_handler/2.1.1
* http://scm.opendap.org/svn/tags/bes/3.12.0
* <http://scm.opendap.org/svn/tags/ncml_module/1.2.2/>;

```
<http://opendap.tw.rpi.edu/instances/software/BES>
    a doap:Project, prov:Entity;
    doap:name "OPeNDAP Back-End Server (BES)";
    doap:developer <http://tw.rpi.edu/instances/PatrickWest>;
    doap:developer <http://tw.rpi.edu/instances/DanHalloway>;
    doap:developer <http://tw.rpi.edu/instances/James_Gallagher>;
    doap:developer <http://tw.rpi.edu/instances/NathanPotter>;
    doap:homepage <http://opendap.org/download/hyrax?q=BES_software>;
    doap:vendor <http://tw.rpi.edu/instances/OPeNDAP>;
    doap:repository <http://opendap.tw.rpi.edu/instances/Repository>;
    doap:bug-database <http://scm.opendap.org/trac/>;
    doap:release <http://opendap.tw.rpi.edu/instances/software/BES/3.12.0>;
    doap:description "BES is a high-performance back-end server software framework that allows data providers more flexibility in providing end users views of their data. The current OPeNDAP data objects (DAS, DDS, and DataDDS) are still supported, but now data providers can add new data views, provide new functionality, and new features to their end users through the BES modular design. Providers can add new data handlers, new data objects/views, the ability to define views with constraints and aggregation, the ability to add reporting mechanisms, initialization hooks, and more.";
    doap:license <http://opendap.tw.rpi.edu/instances/License>;
.
    
<http://opendap.tw.rpi.edu/instances/software/BES/3.12.0>
    a doap:Version, prov:Entity;
    prov:specializationOf
        <http://opendap.tw.rpi.edu/instances/software/BES>;
    doap:name "BES-3.12.0";
    doap:revision "3.12.0";
    doap:download-page <http://opendap.org/download/hyrax/1.9>;
    doap:repository <http://scm.opendap.org/svn/tags/bes/3.12.0>;
    doap:license <http://opendap.tw.rpi.edu/instances/License>;
    doap:created 2013-08-27;
.

<http://opendap.tw.rpi.edu/instances/Repository>
    a doap:SVNRepository;
    doap:location <http://scm.opendap.org/svn/>
    doap:browse <http://scm.opendap.org/svn/>
.

<http://opendap.tw.rpi.edu/instances/License>
    dc:description "This software is distributed under the GNU Lesser General Public License <http://www.gnu.org/licenses/gpl.html>";
    doap:shortdesc "This software is distributed under the GNU Lesser General Public License <http://www.gnu.org/licenses/gpl.html>";
    doap:name "GNU LESSER GENERAL PUBLIC LICENSE";
    rdfs:seeAlso <http://www.gnu.org/licenses/gpl.html>;
.

<http://tw.rpi.edu/instances/OPeNDAP>
    a foaf:Organization;
    foaf:page <http://tw.rpi.edu/web/org/OPeNDAP>;
    foaf:name "OPeNDAP";
    tw:hasAcronym "OPeNDAP";
    foaf:logo <http://tw.rpi.edu/img_org/Opendap-logo.gif">
    dc:description "Open-source Project for a Network Data Access Protocol (OPeNDAP) is a framework that simplifies all aspects of scientific data networking. OPeNDAP provides software which makes local data accessible to remote locations regardless of local storage format. OPeNDAP also provides tools for transforming existing applications into OPeNDAP clients (i.e. enabling them to remotely access OPeNDAP served data).";
.

<http://opendap.tw.rpi.edu/id/opendap/D9IH6677D3I6HDIHD36IHDI7DH>
    # The hash above is: HASH(config file, BES version that read it)
    a prov:Agent;
    prov:wasDerivedFrom
       <http://scm.opendap.org/svn/tags/hdf5_handler/2.1.1>,
       <http://scm.opendap.org/svn/tags/bes/3.9.2>,
       <http://scm.opendap.org/svn/tags/ncml_module/1.2.2/>;
    .
    prov:wasDerivedFrom :config_file_hash;
    # b/c BES set it up:
    prov:wasAttributedTo <http://scm.opendap.org/svn/tags/bes/3.9.2>;
.
 
<http://scm.opendap.org/svn/tags/bes/3.9.2>
   a prov:Entity, doap:Version;
   prov:specializationOf <http://scm.opendap.org/svn/tags/bes>;
   doap:revision "3.9.2";
   dcterms:license <http://creativecommons.org/licenses/by-nd/4.0/>;
.
 
<http://scm.opendap.org/svn/tags/bes>
   a doap:Project, prov:Entity;
   doap:revision <http://scm.opendap.org/svn/tags/bes/3.9.2>;
.
```

#### Provenance of an OPeNDAP request handling

The example for this modeling is version controlled at [opendap-provenance.ttl](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/20140121-1390404237-df2b/source/opendap-provenance.ttl). We use [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization) to group all provenance traces into the "Abstract Dataset" [source: us, dataset:opendap-prov](https://github.com/tetherless-world/opendap/tree/master/data/source/us/opendap-prov). A new "Versioned Dataset" is created to contain the provenance for each OPeNDAP request, and the [OPeNDAP system writes it](https://github.com/tetherless-world/opendap/issues/24) into the `source/` directory of the versioned dataset's [conversion cockpit](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-cockpit) so that we can publish the provenance as Linked Data "for free" as part of Prizms. The [retrieval trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers) [retrieve.sh](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/retrieve.sh#L77) simulates the provenance capture of a single OPeNDAP request. Each time the retrieval trigger is pulled, a new Versioned Dataset is created and published. This is available to allow us to prototype the modeling and prov-pingback without depending on the actual OPeNDAP provenance capture to be implemented.

After the provenance record is written, Prizms' `cr-publish.sh` publishes it as Linked Data. This creates a void:Dataset with URI such as http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140121-1390404237-df2b (this is the one for our manual mockup). This same URI is the one given as the "Link:" HTTP Response Header, e.g.

```
Link: http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140121-1390404237-df2b;
  rel="http://www.w3.org/ns/prov#has_provenance";
  anchor="http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140121-1390404237-df2b/response"
```

TODO: determine what the anchor's target-URI should be. This will fall out of figuring out how to model the request handling. We situate the token `response` inside the dataset URI, e.g. http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140121-1390404237-df2b/response a prov:Entity; prv:serializedBy [].

We reuse [URIs for file formats from provenanceweb.org](http://provenanceweb.org/instances/dcterms:FileFormat).

```
#
# Four hdf5 files on the server's local file system:
#
:hdf_1 a foaf:Document, prov:Entity; 
   nfo:fileName   "monday.h5"; 
   dcterms:format <http://provenanceweb.org/formats/pronom/fmt/286>;
.
:hdf_2 a foaf:Document, prov:Entity; 
   nfo:fileName   "tuesday.h5";
   dcterms:format <http://provenanceweb.org/formats/pronom/fmt/287>
.
:hdf_3 a foaf:Document, prov:Entity;
   nfo:fileName   "wednesday.h5";
   dcterms:format <http://provenanceweb.org/formats/pronom/fmt/283>
.
:hdf_4 a foaf:Document, prov:Entity; 
   nfo:fileName   "thursday.h5";
   dcterms:format <http://provenanceweb.org/formats/pronom/fmt/282>
.

<http://test.opendap.org/dap/data/h5/monday.h5>

#
# User checks boxes, selects "aggregate" with constraints
#

:dds_of_reading a prov:Entity;
    dcterms:format opendap:DataDDS;
    prov:wasGeneratedBy [
       a prov:Activity;
       prov:used <http://test.opendap.org/dap/data/h5/monday.h5>,
                 <http://test.opendap.org/dap/data/h5/tuesday.h5>,
                 <http://test.opendap.org/dap/data/h5/wednesday.h5>,
                 <http://test.opendap.org/dap/data/h5/thursday.h5>;
       prov:wasAssociatedWith
            <http://opendap.tw.rpi.edu/instances/software/hdf5_handler/2.1.1>;
    ];
.

:constrained_dds a prov:Entity;
    dcterms:format opendap:DataDDS;
    prov:wasGeneratedBy [
       a prov:Activity;
       prov:used :dds_of_reading;
       prov:wasAssociatedWith 
          <http://opendap.tw.rpi.edu/instances/software/BES/3.12.0>;
    ];
.

:result a foaf:Document;
    nfo:fileName "thursday.h5";
    dcterms:format netcdf;
    prov:wasGeneratedBy [
        a prov:Activity;
        prov:used :constrained_dds;
        prov:wasAssociatedWith
            <http://opendap.tw.rpi.edu/instances/software/fileout_netcdf/1.2.1>;
    ]
.

            
read by hdf5_handler
has version 2.1.1
is of software component hdf5_handler
which is part of OPeNDAP Back-End Server
which is part of OPeNDAP Hyrax
generates a DataDDS, OPeNDAP object
http://opendap.tw.rpi.edu/instances/software/hdf5_handler/2.1.1

constrained by dap_module
generates another DataDDS, OPeNDAP object
http://opendap.tw.rpi.edu/instances/software/BES/3.12.0

aggregated by ncml_module
has version 1.2.2
is of software component ncml_module
generates another DataDDS, OPeNDAP object
http://opendap.tw.rpi.edu/instances/software/ncml_module/1.2.2/

DataDDS object written out as netcdf4 file
using fileout_netcdf module from OPeNDAP Hyrax
http://opendap.tw.rpi.edu/instances/software/fileout_netcdf/1.1.3/

data product, a netcdf file
```

#### Provenance pingback

See discussion at [[PROV Access and Query]].

http://www.w3.org/TR/prov-aq/#provenance-pingback

```
200 OK
S: Link: <http://opendap.tw.rpi.edu/instances/result/provenance>; 
         rel="http://www.w3.org/ns/prov#has_provenance"
S: Link: <http://opendap.tw.rpi.edu/instances/result/pingback>; 
         rel="http://www.w3.org/ns/prov#pingback"
```

### What is next?

* [[StatSVN]] to analyze an SVN repository.
* [[Modeling VCS with PROV]]
* [[PROV Access and Query]]