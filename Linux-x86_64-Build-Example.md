Building on for x86_64 is somewhat straightforward, but you may have to build some pre-requisite software.  To set up your environment, do the following:

* Get sqlite3 if necessary (usually installed on most systems)
[Detailed instructions are here](https://sqlite.org/howtocompile.html).  What usually works:
```
wget https://sqlite.org/2017/sqlite-autoconf-3200100.tar.gz
tar -xvzf sqlite-autoconf-3200100.tar.gz
cd sqlite-autoconf-3200100
export SQLITE3_DIR=/path/to/where/sqlite/will/be/installed
./configure --prefix=${SQLITE3_DIR}
make
make install
```
* Get and build EVPath (similar instructions to configuring for [ADIOS](https://www.olcf.ornl.gov/center-projects/adios/))
```
mkdir chaos
cd chaos
wget http://www.cc.gatech.edu/systems/projects/EVPath/chaos_bootstrap.pl
# specify installation directory
FLEXPATH_DIR=/path/to/where/flexpath/will/be/installed
perl ./chaos_bootstrap.pl adios-1.12 $FLEXPATH_DIR
perl ./chaos_build.pl
```
* Set environment variables
```
# set path to Sqlite3 (not necessary if system installed)
PKG_CONFIG_PATH=$PKG_CONFIG_PATH:${SQLITE3_DIR}/lib/pkgconfig
# set path to Flexpath/EVPath (see above)
PKG_CONFIG_PATH=$PKG_CONFIG_PATH:${FLEXPATH_DIR}/lib/pkgconfig

# For tracking the environment that SOS is built in: (optional)
export SOS_HOST_KNOWN_AS="\"Name of My Cluster\""
export SOS_HOST_NODE_NAME="\"$(uname -n)\""
export SOS_HOST_DETAILED="\"$(uname -o) $(uname -r) $(uname -m)\""
```
* Get the SOS source code:
```
git clone git@github.com:cdwdirect/sos_flow.git
cd sos_flow
git checkout master
mkdir build-linux
cd build-linux
```
* Configure with cmake:
```
# set an installation prefix location, or just "." for testing
sosdir=$HOME/path/to/sos/installation/prefix
cmake \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
        -DSOS_EVPATH_EXTRA_LIBS="-lffs -ldill -lcercs_env -latl -levpath" \
        -DCMAKE_INSTALL_PREFIX=/path/to/where/sos/should/be/installed \
        -DCMAKE_C_COMPILER=gcc \
        -DCMAKE_CXX_COMPILER=g++ \
        -DSOSD_CLOUD_SYNC_WITH_EVPATH=TRUE \
        -DSOSD_CLOUD_SYNC_WITH_MPI=FALSE \
        -DMPI_C_NO_INTERROGATE=TRUE \
        -DMPI_Fortran_COMPILER=mpif90 \
        -DMPI_C_COMPILER=mpicc \
        -DMPI_CXX_COMPILER=mpicxx ..
```
* Compile!
```
make -j4
make install
```