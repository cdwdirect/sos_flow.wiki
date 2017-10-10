For linking SOS/TAU into your application(s), it is straightforward. For example, on Titan, assume that there is a build of TAU in /ccs/proj/csc143/tau_mona/titan.gnu/tau.  Also assume that TAU was built with GNU compilers and with MPI, pthread, SOS and ADIOS support.  To link TAU into your example, set the following environment variables before linking your application:
```
TAU_ROOT=/ccs/proj/csc143/tau_mona/titan.gnu/tau
TAU_ARCH=craycnl
TAU_CONFIG=tau-gnu-mpi-pthread-pdt-sos-adios
export TAU_MAKEFILE=${TAU_ROOT}/${TAU_ARCH}/lib/Makefile.${TAU_CONFIG}
export PATH=${TAU_ROOT}/${TAU_ARCH}/bin:${PATH}
```
If you just want to link TAU into your application, add the output from ```tau_cc.sh -tau:showlibs``` to your list of libraries (your output may be different):
```
-L/opt/cray/mpt/7.5.2/gni/mpich-gnu/4.9/lib -L/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/lib -lTauMpi-gnu-mpi-pthread-pdt-sos-adios -lpthread -lrt -lmpich -lrt -Wl,-rpath,/opt/cray/mpt/7.5.2/gni/mpich-gnu/4.9/lib -L/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/lib -ltau-gnu-mpi-pthread-pdt-sos-adios -lpthread -ldl -L/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/binutils-2.23.2/lib -L/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/binutils-2.23.2/lib64 -Wl,-rpath,/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/binutils-2.23.2/lib -Wl,-rpath,/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/binutils-2.23.2/lib64 -lbfd -liberty -lz -lrt -L/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/libunwind-1.1-cc-GNU/lib -lunwind -Wl,-rpath,/ccs/proj/csc143/tau_mona/titan.gnu/tau/craycnl/libunwind-1.1-cc-GNU/lib -L/ccs/proj/csc143/tau_mona/titan.gnu/sos_flow/lib -Wl,-rpath,/ccs/proj/csc143/tau_mona/titan.gnu/sos_flow/lib -lsos -pthread -fPIC -L/ccs/proj/csc143/tau_mona/titan.gnu/ADIOS/ADIOS-gcc/lib -Wl,-rpath,/ccs/proj/csc143/tau_mona/titan.gnu/ADIOS/ADIOS-gcc/lib -pthread -fPIC -L/opt/cray/mpt/7.5.2/gni/mpich-gnu/4.9/lib -lpthread -lrt -lmpich -lrt -Wl,-rpath,/opt/cray/mpt/7.5.2/gni/mpich-gnu/4.9/lib -ldl -lm -L/lib -lstdc++ -lgcc_eh
```
Or, in your Makefile you can add the following to the list of libraries:
```
TAU_LIBRARIES=$(shell tau_cc.sh -tau:showlibs) 
```
If you are using ADIOS, change this line in your Makefile/configuration from this:
```
ADIOS_LIBS=$(shell ${ADIOSDIR}/bin/adios_config -l -f)
```
to this:
```
ADIOS_LIBS=$(shell tau_cc.sh -tau:showlibs) $(shell ${ADIOSDIR}/bin/adios_config -l -f)
```
Making sure that the TAU libraries are before the ADIOS libraries (due to the fact that ADIOS is a static library, and TAU needs to overwrite one weak symbol in the ADIOS library). The weak symbol overwriting happens if the strong definition is resolved in the TAU library before the weak one in the ADIOS library. For examples, see [this Makefile example](https://github.com/khuck/sos_flow_experiments/blob/master/Junmin/ImpactTv1betaAdios/Makefile.tau) and/or [this shell script example](http://github.com/khuck/sos_flow_experiments/blob/master/Junmin/readerFull/compile.tau).

For more information on how to use TAU, see [the TAU website.](http://tau.uoregon.edu).