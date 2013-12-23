### What is first

* Why we care: [[OPeNDAP Provenance]]

### What we will cover

This page will describe the SVN Log XML format, using the SVN XML log of https://scm.opendap.org/svn/tags as an example ([tags.log](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/version/svn/manual/tags.log)).

### Let's get to it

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

The possible @actions: `A, D, M, R`

@kind is always an empty string.

### What is next

* [[StatSVN]] also uses the SVN XML Log to generate summaries.