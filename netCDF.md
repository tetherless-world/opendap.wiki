### What is first

* [Software for Manipulating or Displaying NetCDF Data](http://www.unidata.ucar.edu/software/netcdf/software.html)
* A [2010 netCDF tutorial](http://www.unidata.ucar.edu/software/netcdf/workshops/2010/utilities/OtherUtilities.html) hints how one can convert among the [GraDS](http://grads.iges.org/grads/grads.html), ASCII, NetCDF, GRIB, HDF4, [[HDF5]], and Vis5D formats with mostly Unix tools, but one critical tool (cdf2hdf) in Win32.

### What we will cover

This page describes netCDF from an outsider's perspective. 

### Let's get to it

I don't want to use netCDF, but I need something that OPeNDAP can read for [[Use case: Disneyland]], and it can't read the LAS format that I got from USGS. I have a tabular text version of the Disneyland LAS LiDAR that I can put into some other format. I'd like to use HDF5 because some in my community recognizes that over netCDF, but that looks just as hard to use as netCDF and I already have a week or so experience with netCDF from 4 years ago. :-/

The USGS data that we care about is lat, long, alt, intensity, and category:

```
414783.24 3741669.72 40.32 26 Water
414782.09 3741669.31 40.44 3 Water
414782.73 3741670.04 40.40 10 Water
414782.03 3741670.63 40.28 26 Water
414781.51 3741671.03 40.34 22 Water
```

CDL ([Common Data Language](http://www.unidata.ucar.edu/software/netcdf/docs/netcdf/CDL-Syntax.html)) is a human-readable version of netCDF. The command line utility `ncgen` can convert CDL files into the HDF5-compliant NetCDF-4 file format.

Our current attempt is at [CA_OrangeCo_2011_000402.sample.cdl](https://github.com/tetherless-world/opendap/blob/master/data/source/usgs-gov/earthexplorer/version/disneyland-2014-Jan-31/manual/CA_OrangeCo_2011_000402.sample.cdl), but it has some problems. We [posted](http://www.unidata.ucar.edu/mailing_lists/archives/netcdfgroup/2014/msg00046.html) to the netcdf list to ask about modeling LiDAR in NetCDF.

#### netCDF-4

The netCDF-4 files are a subset of the HDF5 format.
* http://www.unidata.ucar.edu/software/netcdf/docs/netcdf_format.html
* http://www.unidata.ucar.edu/software/netcdf/docs/netcdf_4_spec.html

Building netCDF
* [netcdf/docs/getting.html](http://www.unidata.ucar.edu/software/netcdf/docs/getting.html) points to [GitHub releases](https://github.com/Unidata/netcdf-c/releases), where we can find [netcdf-c-4.3.1.tar.gz](https://github.com/Unidata/netcdf-c/archive/v4.3.1.tar.gz)
* [netcdf/docs/building.html](http://www.unidata.ucar.edu/software/netcdf/docs/building.html) points to lots of ways to build, but the ["usual way"](http://www.unidata.ucar.edu/software/netcdf/docs/build_default.html) is with netCDF-4 and Remote Data Client.
    * netcdf-c-4.3.1 requires you to obtain and build the [HDF5 1.8.9](ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4/hdf5-1.8.9.tar.gz) and [zlib 1.2.7](ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4/zlib-1.2.7.tar.gz) packages from [netCDF-4 ftp site](ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4). 
    * For zlib, "In short `./configure; make test`, and if that goes well, `make install` should work for most flavors of Unix."
        * netCDF instructions want you to `make check` zlib to make sure things are okay.
        * `pushd zlib-1.2.7; ./configure --prefix=${PWD%/*}/local; make check; make install; popd`
    * For hdf5
        * `pushd hdf5-1.8.9`
        * `./configure --with-zlib=${PWD%/*}/local --prefix=${PWD%/*}/local; make; make check; make install; make check-install`
        * `popd`
    * Finally, back to netcdf
        * `export LD_LIBRARY_PATH=$PWD/local; CPPFLAGS=-I$PWD/local/include LDFLAGS=-L$PWD/local/lib`
        * `pushd netcdf-c-4.3.1`
        * `CPPFLAGS=-I${PWD%/*}/local/include LDFLAGS=-L${PWD%/*}/local/lib ./configure --prefix=${PWD%/*}/local`
        * `make check install`
        * `popd`

Put the netCDF binaries on your path with:
```
export PATH=$PATH:`pwd`/local/bin

ls local/bin/
gif2h5
h52gif
h5cc
h5copy
h5debug
h5diff
h5dump
h5import
h5jam
h5ls
h5mkgrp
h5perf_serial
h5redeploy
h5repack
h5repart
h5stat
h5unjam
nc-config
nccopy
ncdump
ncgen
ncgen3
```

Building netCDF requires additional configuration to enable netCDF-4:
* "NetCDF-4 files can't be created at all, unless the netCDF configure script is run with –enable-netcdf-4. This also requires version 1.8.0 of HDF5." ([see](http://www.unidata.ucar.edu/software/netcdf/docs/netcdf_format.html))
* http://www.unidata.ucar.edu/software/netcdf/docs/build_hdf4.html

#### Simple CDL -> netCDF with ncgen

The following shows how to create a (binary) netCDF file from a human-readable CDL file, and verifies it with a round-trip. The data is from a [2010 project that monitored data.gov](http://logd.tw.rpi.edu/demo/data_gov_survey_dataset_modification_dates_compared). First, we look at the human-readable CDL file, then we create the binary file with `ncgen`, then we compare the file size (both 4kb), then we ask `ncdump` for a human-readable version of the netCDF file.

```
bash-3.2$ cat crawl_2010-09-22_record_19816.cdl
netcdf crawl_2010-09-22_record_19816 {
  dimensions:
  variables:
     :crawl_ending = "2010-09-22 09:24:09" ;
     :detailsURL = "http://www.data.gov/details/2363" ;
     :agencyURL = "http://www.eia.doe.gov/pub/oil_gas/petroleum/data_publications/company_level_imports/historical/2004/data/impa04d.xls" ;
     :modified = "2005-06-29 18:14:08" ;
  data:
}

bash-3.2$ ncgen -o crawl_2010-09-22_record_19816.cdl.nc crawl_2010-09-22_record_19816.cdl

bash-3.2$ du -sh crawl_2010-09-22_record_19816.cdl*
4.0K	crawl_2010-09-22_record_19816.cdl
4.0K	crawl_2010-09-22_record_19816.cdl.nc

bash-3.2$ ncdump crawl_2010-09-22_record_19816.cdl.nc
netcdf crawl_2010-09-22_record_19816.cdl {

// global attributes:
		:crawl_ending = "2010-09-22 09:24:09" ;
		:detailsURL = "http://www.data.gov/details/2363" ;
		:agencyURL = "http://www.eia.doe.gov/pub/oil_gas/petroleum/data_publications/company_level_imports/historical/2004/data/impa04d.xls" ;
		:modified = "2005-06-29 18:14:08" ;
}
```

### What is next

* [[HDF5]] is a similar format