### What is first

* Our objective: [[OPeNDAP Provenance]]
* http://statsvn.org (last active 2010-03-07)
* Our idol: http://git2prov.org is [almost](https://github.com/timrdf/DataFAQs/wiki/FAqT-Services#git2prov) very much in line with what we want, but it's for Git not SVN.

### What we will cover

How to use StatSVN against an SVN repository (in particular, https://scm.opendap.org/svn/), and what we can do with the results.

### Let's get to it

"Quick start" at http://wiki.statsvn.org, says:

**First, download StatSVN.**

* apt-get can install statsvn; see `apt-cache search subversion | grep statsvn`
* The jar is also available [on sourceforge](http://sourceforge.net/projects/statsvn/files/statsvn/0.7.0/)

**Check out a working copy of your project from Subversion.** You need the SVN command line client in your PATH, version 1.3 or higher. Typically, the command looks like this:

```
svn co svn://server/repo/trunk/modulename
```

_(Our results for the above operation are performed by [data/source/opendap-org/opendap/version/svn/retrieve.sh](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/version/svn/retrieve.sh#L5))_

**Create a Subversion log file:**

```
svn log -v --xml > logfile.log
```

_(Our results for the above operation are at [data/source/opendap-org/opendap/version/svn/manual/tags.log](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/version/svn/manual/tags.log))_

**Run StatSVN:**

```
java -jar /path/to/statsvn.jar /path/to/module/logfile.log /path/to/module
```

This command creates the HTML reports in the current directory.

The [User Manual](http://wiki.statsvn.org/User%20Manual.ashx) outlines the command line arguments. Of interest:
* `-cache-dir`
* `-tags '.*'`
* `-xml`

_(Our invocations are done using [data/source/opendap-org/statsvn/version/2013-Dec-22/retrieve.sh](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/statsvn/version/2013-Dec-22/retrieve.sh#L10) and the results are cached at [data/source/opendap-org/statsvn/version/2013-Dec-22/manual.tgz](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/statsvn/version/2013-Dec-22/manual.tgz) and [data/source/opendap-org/statsvn/version/2013-Dec-22/manual/repo-statistics.xml](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/statsvn/version/2013-Dec-22/manual/repo-statistics.xml))_

### What is next

Other projects to analyze SVN:

* [SvnStat](http://sourceforge.net/projects/svnstat/?source=recommended) last updated 2006-10-03
* [Stat-SCM](http://stat-scm.sourceforge.net) last updated 2009-05-04 (Maven plugin wrapper for StatSVN)
* [SVNCrawler](http://sourceforge.net/projects/svncrawler/?source=recommended) last updated 2010-08-31 (Uses bash; permits add-ons)
* [svnplot](https://code.google.com/p/svnplot/) last updated 2013-07-25 (has [comparison to StatSVN](https://code.google.com/p/svnplot/wiki/WhySvnplot)) Uses python and sqlite