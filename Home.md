# Welcome to the sos_flow wiki!

## Overview

On this page, there will be several links to get you up and running with different examples. In particular, we plan to have build instructions for:

* [Cray XK7](https://github.com/cdwdirect/sos_flow/wiki/Cray-XK7-(Titan)-Build-Example) (i.e. [Titan](https://www.olcf.ornl.gov/computing-resources/titan-cray-xk7/), using ALPS and Slurm)
* [Cray XC40](https://github.com/cdwdirect/sos_flow/wiki/Cray-XC40-(Cori)-Build-Example) (i.e. [Cori](http://www.nersc.gov/users/computational-systems/cori/), using ALPS and PBS)
* [Linux x86_64](https://github.com/cdwdirect/sos_flow/wiki/Linux-x86_64-Build-Example) (i.e. vanilla MPI)

...and launch examples for:

* [PBS](PBS-Launch-Example)
* [Slurm](Slurm-Launch-Example)

...and integration examples for:

* TAU ([TAU web page](http://tau.uoregon.edu))

Full documentation is (will be?) available at: http://sos-flow.readthedocs.io/en/master/

## Software Requirements

* Sqlite3 ([SQLite web page](https://www.sqlite.org))
* EVPath ([EVPath web page](https://www.cc.gatech.edu/systems/projects/EVPath/))
* Working C compiler (i.e. gcc)
* Working MPI implementation (i.e. OpenMPI, MPICH, MVAPICH, etc.)
* Python for runtime analysis (v2 or v3)