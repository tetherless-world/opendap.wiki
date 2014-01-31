### What is first

* [[OPeNDAP Provenance]]
* [[Use case: mockup tracer]] is the first, simplest end-to-end use case.

### What we will cover

This page describes a use case where a PROV pingback-enabled community collaborates to categorize the points in a LiDAR scan of Disneyland.

### Let's get to it

[libLAS](http://www.liblas.org/download.html) is a set of tools to work with the [LAS format](http://www.asprs.org/a/society/committees/standards/LAS_1_4_r11.pdf), which is how USGS provides its LiDAR at http://earthexplorer.usgs.gov/.

<img src="https://github.com/tetherless-world/opendap/raw/master/data/source/usgs-gov/earthexplorer/version/disneyland-2014-Jan-31/manual/CA_OrangeCo_2011_000402.png" alt="LiDAR of Disneyland" width="600"/>

```
libLAS-1.7.0/lasinfo CA_OrangeCo_2011_000402.las -p 0
---------------------------------------------------------
  X: 			414160.250000
  Y: 			3742079.060000
  Z: 			58.960000
  Time: 		8715464.691142
  Return Number: 	1
  Return Count: 	1
  Flightline Edge: 	0
  Intensity: 		91
  Scan Direction: 	0
  Scan Angle Rank: 	-18
  Classification: 	Unclassified
         witheld: 	false
        keypoint: 	false
       synthetic: 	false
  RGB Color: 		0 0 0
---------------------------------------------------------
```