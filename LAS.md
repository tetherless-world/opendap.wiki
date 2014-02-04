### What is first

* We faced LAS for the LiDAR in [[Use case: Disneyland]]
* We transformed LAS to [[NetCDF]] to fit into OPeNDAP.

### What we will cover

This page describes the LAS LiDAR file format.

### Let's get to it

http://www.liblas.org/

http://www.asprs.org/a/society/committees/standards/LAS_1_4_r11.pdf

[[GDAL]] might be able to read LAS, and OPeNDAP' gateway_module can tap into transformers to access LAS as a file type that it does know (e.g. [[HDF5]]). 

#### Installing liblas

* http://www.liblas.org/compilation.html latest [release page](http://www.liblas.org/download.html#download) lists [libLAS-1.7.0.tar.gz](http://download.osgeo.org/liblas/libLAS-1.7.0.tar.gz)
    * Requires [cmake](http://www.cmake.org/cmake/resources/software.html), which has a [.dmg](http://www.cmake.org/files/v2.8/cmake-2.8.12.2-Darwin64-universal.dmg)
    * Requires [Boost](http://www.boost.org/users/history/version_1_55_0.html), latest is [boost_1_55_0.tar.gz](http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.gz/download)
        * _"The good news is that often, there's nothing to build."_ - We'll hope so and move on after uncompressing the tarball.
        * But, is anything ever that easy? `pushd boost_1_55_0; ./bootstrap.sh --prefix=${PWD%/*}/boost-installed; ./b2; popd`
        * *"The Boost C++ Libraries were successfully built! The following directory should be added to compiler include paths: ../`boost_1_55_0` The following directory should be added to linker library paths: .../`boost_1_55_0/stage/lib`"*
    * *"Set `Boost_INCLUDE_DIR` if CMake cannot find it in a default location. Additionally, set `Boost_LIBRARY_DIRS` if it cannot find your libraries."* -[liblas.org](http://www.liblas.org/compilation.html#boost)
        * `pushd boost_1_55_0; export BOOST_ROOT=`pwd`; popd`
        * `pushd boost_1_55_0; export Boost_INCLUDE_DIR=`pwd`; popd`
        * `pushd boost_1_55_0/stage/lib; export Boost_LIBRARY_DIRS=`pwd`; popd`
    * `mkdir liblas-installed; export CMAKE_INSTALL_PREFIX=`pwd`/liblas-installed`
    * `mkdir -p libLAS-1.7.0/makefiles; cd libLAS-1.7.0/makefiles;`
    * `cmake CMAKE_INSTALL_PREFIX:PATH=$CMAKE_INSTALL_PREFIX -G "Unix Makefiles" ../; make; make install`

### What is next