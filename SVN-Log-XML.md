### What is first

* Why we care: [[OPeNDAP Provenance]]
* The conversion to RDF uses [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization) to name authors, revisions, etc. mentioned in the SVN log.

### What we will cover

This page describes the SVN Log XML format returned by the command `svn log -v --xml`. We'll use the SVN XML log of https://scm.opendap.org/svn/tags as an example ([tags.log](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/version/svn/manual/tags.log)).

[data/source/opendap-org/opendap/src/grddl.xsl](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl) will transform the SVN Log XML into [PROV-O](http://www.w3.org/TR/prov-o/), following suit (mostly) with http://git2prov.org's modeling of the provenance of Git repositories. **UPDATE** Since this project, we've since created https://github.com/timrdf/pvcs/wiki/svn2prov as part of a broader attempt to unify provenance modeling of Version Control Systems -- see the newer implementation there that aligns more fully with other VCSs.

### Let's get to it

The possible `@actions`: `A, D, M, R`

`@kind` is always an empty string.

#### Authors

146 log entries (those before 2005-07-01 / r11623) with no author (the commits from cvs2svn).

50 authors (13 that made tag) ([info](https://docs.google.com/spreadsheet/ccc?key=0ArTeDpS4-nUDdHdqU3ZFREQ4LTA1aGxJR2o2S1BFeWc#gid=0))

#### Action A

The first commit:
```
   <logentry revision="1">
      <date>1993-08-21T17:28:31.000000Z</date>
      <paths>
         <path kind="" action="A">/trunk</path>
         <path kind="" action="A">/branch</path>
         <path kind="" action="A">/tags</path>
      </paths>
      <msg>New repository initialized by cvs2svn.</msg>
   </logentry>
```

`@action="A"` can have `@copyfrom-path` and `@copyfrom-rev`:

```
   <logentry revision="327">
      <date>1995-07-09T21:39:56.000000Z</date>
      <paths>
         <path kind="" action="D">/tags/release-0-9/DODS/configure.in</path>
         ...
         <path kind="" copyfrom-path="/trunk" copyfrom-rev="325" action="A">/tags/release-0-9</path>
         ...
         <path kind="" action="D">/tags/release-0-9/DODS/Makefile.in</path>
      </paths>
      <msg>This commit was manufactured by cvs2svn to create tag 'release-0-9'.</msg>
   </logentry>
```

Another example is a bit more readable (saying "`/tags/release-1-0-1/libdap/debug.h` was added by copying from revision 371's `/trunk/libdap/debug.h`"):

```
<path kind="" copyfrom-path="/trunk/libdap/debug.h" copyfrom-rev="371" action="A">/tags/release-1-0-1/libdap/debug.h</path>
```

#### Action R

389's `/tags/release-1-0-1/DODS/src/clients/ncview/Makefile.in` was replaced with 388's `/branch/release-1-0-patches/DODS/src/clients/ncview/Makefile.in`

```
   <logentry revision="389">
      <date>1995-09-26T16:42:39.000000Z</date>
      <paths>
         ...
         <path kind=""
               copyfrom-path="/branch/release-1-0-patches/DODS/src/clients/ncview/Makefile.in"
               copyfrom-rev="388"
               action="R">/tags/release-1-0-1/DODS/src/clients/ncview/Makefile.in</path>
```

### What is next

* http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn is the VoID dataset for the SVN XML Log described on this page.
* [[StatSVN]] also uses the SVN XML Log to generate summaries.