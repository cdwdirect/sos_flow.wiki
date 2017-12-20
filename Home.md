# Welcome to the sos_flow wiki!

## Overview

On this page, there will be several links to get you up and running with different examples. In particular, we plan to have build instruction examples for:

* [Cray XK7](Cray-XK7-(Titan)-Build-Example) (i.e. [Titan](https://www.olcf.ornl.gov/computing-resources/titan-cray-xk7/), using ALPS and Slurm)
* [Cray XC40](Cray-XC40-(Cori)-Build-Example) (i.e. [Cori](http://www.nersc.gov/users/computational-systems/cori/), using ALPS and PBS and [Theta](https://www.alcf.anl.gov/theta))
* [Linux x86_64](Linux-x86_64-Build-Example) (i.e. vanilla MPI)

...and launch examples for:

* [PBS and ALPS](PBS-with-ALPS-Launch-Example)
* [Slurm](Slurm-Launch-Example)
* PBS and mpirun

...and integration examples for:

* [TAU](TAU-Integration-Example-with-MPI,-ADIOS-support) ([TAU web page](http://tau.uoregon.edu))

Full SOS API documentation is (will be?) available at: http://sos-flow.readthedocs.io/en/master/

## Software Requirements

### Required:

* Working C compiler (i.e. gcc)
* Sqlite3 ([SQLite3 web page](https://www.sqlite.org))

_Quick instructions for building SQLite3 (version numbers may vary):_
```bash
wget https://www.sqlite.org/2017/sqlite-autoconf-3210000.tar.gz
tar -xvzf sqlite-autoconf-3210000.tar.gz
cd sqlite-autoconf-3210000
./configure --prefix=/desired/path/to/sqlite3/installation
make
make install
```

* EVPath ([EVPath web page](https://www.cc.gatech.edu/systems/projects/EVPath/))

_Quick instructions for building EVPath (chaos libraries):_
```bash
mkdir chaos
cd chaos
wget http://www.cc.gatech.edu/systems/projects/EVPath/chaos_bootstrap.pl
perl ./chaos_bootstrap.pl adios-1.13 /desired/path/to/evpath/installation
# edit chaos_build_config if necessary
perl ./chaos_build.pl
```

### Optional:

* Working MPI implementation (i.e. OpenMPI, MPICH, MVAPICH, etc.)
* Python for runtime analysis (v2 or v3)
* Munge library (MUNGE (MUNGE Uid 'N' Gid Emporium) is an authentication service for creating and validating credentials.)  See [the Munge web page](https://dun.github.io/munge/) for more information.