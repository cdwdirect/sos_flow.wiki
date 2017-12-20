Below is a sample Slurm script that uses ```srun``` to launch applications. In this example, one application is using 2 nodes, another is using 2 nodes, and the SOS aggregator is running on 1 node. In this example, the applications were compiled with TAU measurement support, and TAU was configured to send data to SOS. The TAU and SOS integration is such that TAU will fork-exec the sosd listener daemons on each node if there isn't one running already. This is necessary because Slurm will only allow 1 application to be launched with ```srun``` on each node.

_Note - this example assumes that all executables are in the current working directory._

_Another Note - On some systems, Slurm allows multiple applications to be launched through_ ```srun``` _per node, so in this example, the nodes in the allocation will be manually split. This is not true for_ ```srun``` _on all systems!_

```bash
#!/bin/bash
#SBATCH --nodes=5
#SBATCH --sockets-per-node=2 
#SBATCH --cores-per-socket=14 
#SBATCH --partition=short 
#SBATCH -t 0:10:00
#SBATCH -p short

export cwd=`pwd`
echo ${cwd}

export xmainOut="xmain.out" 
export readOut="read2.out"

# SOS_FORK_COMMAND is used when TAU can't connect an SOS client to an existing SOS listener.
# The application MPI ranks will self-organize, and only 1 rank from each node will
# attempt to launch the SOS listener on that node, using this command.
# @LISTENER_RANK@ will get subsitited for the node rank within all MPI ranks for
# that application, also using an SOS_LISTENER_RANK_OFFSET value. 
export sos_cmd="${cwd}/sosd -l 4 -a 1 -w ${cwd}"
export SOS_FORK_COMMAND="${sos_cmd} -k @LISTENER_RANK@ -r listener"

# Set the TCP port that the listener will listen to, and the port that clients will
# attempt to connect to.
export SOS_CMD_PORT=22500

# Set the directory where the SOS listeners and aggregators will use to establish
# EVPath links to each other.  This needs to be a shared filesystem path, and it
# needs to be writable, of course.
export SOS_EVPATH_MEETUP=${cwd}

# Tell TAU that it should connect to SOS and send TAU data to SOS when adios_close(),
# adios_advance_step() calls are made, and when the application terminates.
export TAU_SOS=1

###
# -------------------- Split up the allocation -------------- #
###

# Split up the allocation, using available Slurm utilities and command line tools

num_aggregators=1
num_xmains=2
num_readers=2
tmp_num=$(expr ${num_aggregators} + ${num_xmains})
# Get the first node in the allocation
rootnode=`scontrol show hostname $SLURM_NODELIST | head -${num_aggregators} | paste -d, -s`
mainnode=`scontrol show hostname $SLURM_NODELIST | head -${tmp_num} | tail -${num_xmains} | paste -d, -s`
readernode=`scontrol show hostname $SLURM_NODELIST | tail -${num_readers} | paste -d, -s`
echo "Aggregator node(s): ${rootnode}"
echo "xmain node(s):      ${mainnode}"
echo "reader node(s):     ${readernode}"

# In this example, we want to pin the listener daemon to the last two cores.
lastcore=26-27

# clean up old files
rm -rf sosd.* profile* *.out fort.*

###
# -------------------- Launch the SOS aggregator -------------- #
###

# launch the aggregator - Slurm will take the specified node of the allocation
# and the aggregator will be "rank" 0 in the SOS processes. Launch
# in the background, so we can continue launching other srun calls.

cmd="srun -u -n 1 -N 1 -c 2 --hint=multithread --nodelist=${rootnode} ${sos_cmd} -k 0 -r aggregator"
echo $cmd
$cmd &

# sleep for a few seconds, to let the daemon boot
sleep 5

# Specify the path to the EVPath library, in case rpath didn't force it
export LD_LIBRARY_PATH=$HOME/src/chaos/linux-gcc/lib:$LD_LIBRARY_PATH

###
# --------- Launch the writer app in the pipeline ----------- #
###

# first 2 nodes doing xmain
export SOS_APP_RANKS_PER_NODE=8
ranks=$(expr ${SOS_APP_RANKS_PER_NODE} \* ${num_xmains})
# Tell SOS what "rank" it's listeners should start with - the
# aggregator was "rank" 0, so these nodes' listeners will start at 1
export SOS_LISTENER_RANK_OFFSET=1
# Where should TAU write the profile data?
export PROFILEDIR=profiles_xmain
# Go!  in the background, so we can continue launching srun calls
cmd="srun -u -n ${ranks} -N ${num_xmains} -c 2 --hint=multithread --nodelist=${mainnode} ./xmain"
echo ${cmd}
${cmd} > ${xmainOut} 2>&1 &

###
# --------- Launch the reader app in the pipeline ----------- #
###

# last 2 nodes doing reader
export SOS_APP_RANKS_PER_NODE=4
ranks=$(expr ${SOS_APP_RANKS_PER_NODE} \* ${num_readers})
# Tell SOS what "rank" it's listeners should start with - the
# aggregator was "rank" 0, so these nodes' listeners will start at 3
export SOS_LISTENER_RANK_OFFSET=$(expr ${num_xmains} + 1)
# Where should TAU write the profile data?
export PROFILEDIR=profiles_reader2
# Go!  in the foreground, so when reader2 exits, the launch script will exit.
cmd="srun -u -n ${ranks} -N ${num_readers} -c 2 --hint=multithread --nodelist=${readernode} ./reader2 5 x z"
echo ${cmd}
${cmd} > ${readOut} 2>&1

sleep 5

# If TAU didn't shut down the listeners and aggregator, do it manually by running on all nodes.
cmd="srun -u -n ${SLURM_JOB_NUM_NODES} -N ${SLURM_JOB_NUM_NODES} -c 2 --hint=multithread ./sosd_stop"
# Or, just run on the application nodes.  The listeners will tell the aggregator to shutdown.
#cmd="srun -u -n 2 -N 2 -c 2 --hint=multithread --nodelist=${mainnode},${readernode} ./sosd_stop"
echo ${cmd}
${cmd} > ${readOut} 2>&1

# Slurm won't exit until all programs exit, even background ones.
```