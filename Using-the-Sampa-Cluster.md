The Sampa group has a cluster of nearly 100 machines of widely varying capabilities. The smallest machines have a single P4 with 1GB ram, and the largest has 48 cores and 64GB. Most are connected only with gigabit ethernet, while some have 40 gigabit Infiniband.

Many are under the control of a parallel job submission system. This used to be Condor, but in order to better support multicore machines, a large fraction of the cluster is now controlled by Slurm. This document describes how to use the Slurm-scheduled machines.

## Connecting to the Sampa private network

Most of our machines have IP addresses that are not directly reachable from the CSE network or the public Internet, so using them requires connecting to the private network. If you’re not in the lab or on the VPN, you can SSH to the headend machine like this:

    ssh sampa-gw.cs.washington.edu

If you are in the lab, or if you have set up the VPN on your computer, you can ssh directly to the cluster headend like this:

    ssh cluster.sampa

A number of other approaches also exist, which are described here.

## Running a single job immediately
The `srun` command lets you do this. By default, it allocates a single thread (of a single core of a single node) and runs one copy of its argument. The `--exclusive` argument keeps other jobs from running on that node while the job executes, so that you can use multiple cores on that node without interfering. It’s also possible to partition the cores and other resources of a node between multiple jobs. See the man page or the web for more info on all of srun’s many capabilities. Example:

    srun ./program

## Running a batch job
Use the sbatch command. It takes a shell script as an argument and executes it inside an allocation when resources are available. You can use most of the same arguments as srun, and they can be specified on the command line or in the script. For example, you might create a file job.sb:

    #!/bin/bash
    #SBATCH --job-name=example
    #SBATCH --output=example.out
    srun ./example

and then run it like this:

    sbatch job.sb

## Running many single-node jobs

Slurm is not terribly optimized for dealing with batches of single-node jobs. The best thing to do is just call sbatch in a loop. If you’re a little clever with your job names, you can make it easier to cancel or check the status of all your jobs as a group:

    #!/bin/bash                                                                                                                                                                                                                                

    JOB_SET_ID=`date +%s`

    for i in `seq 1 10`
    do
        sbatch --job-name=$USER-$JOB_SET_ID <<-EOF                                                                                                                                                                                            
          #!/bin/bash                                                                                                                                                                                                                                
          srun ./program
          EOF                                                                                                                                                                                                                                        
    done

## Running parallel “interactive” jobs

The cluster has OpenMPI installed, which knows how to talk to our Mellanox Infiniband cards. To use this, say

    module load openmpi-1.8	

Then you may use mpicc, etc to compile your code. Finally, you can run it with a command like this:

    srun --nodes=2 --ntasks-per-node=12 ./mpiprog

Slurm knows how to run OpenMPI jobs directly as long as they are linked with libpmi.so, which OpenMPI does by default on our cluster.

This is not the only way to run MPI jobs with Slurm, but it’s the easiest to use.

## Running parallel batch jobs

Use a sbatch submission script like this:

    #!/bin/bash                                                                                                                                                                                                                                
    #SBATCH --partition=grappa
    #SBATCH --nice                                                                                                                                                                                                                
    #SBATCH --output=whatever.out                                                                                                                                                                                                              
    #SBATCH --exclusive                                                                                                                                                                                                                     
    #SBATCH --nodes=4    
    #SBATCH --ntasks-per-node=2                                                                                                                                                                                                                

    module load openmpi-1.8
    
    srun ./whatever

Then you can run the script with the sbatch command.

## SSHing to a cluster node

We want all cluster usage to be scheduled through Slurm to avoid people clobbering each others’ timing runs. Please don’t SSH to a cluster node directly. Instead, if you need interactive access to one of the cluster nodes, use our script that tunnels SSH through Slurm, giving you an interactive shell on the selected node:

    srun-ssh 

This script takes all of srun’s normal arguments, so you can choose which cluster partition to use with the -p flag, or specify a node to run on with the -w flag. It tunnels X by default, so as long you’ve connected to the submission node with an X tunnel, you’ll be able to run X applications from the shell.

The machine will remain allocated to you for as long as you keep the shell open. Remember to log out when you’re done so others can use the machine. You will see some “KILLED” messages once you exit; this is expected.

And if you want to leave a job running on a machine after you log out, please do so with srun or sbatch as described below instead of using something like nohup or screen. The resource usage of the latter two will not be counted by Slurm, so other jobs may clobber your run.

## Checking queue status

    nelson@n71:~$ squeue
      JOBID PARTITION     NAME     USER  ST       TIME  NODES NODELIST(REASON)
         87     sampa     cmd2   nelson  PD       0:00      1 (Resources)
         86     sampa     cmd1   nelson   R       0:21      1 n56

This says that nelson has a job that’s running cmd1 on a single node (n56), as well as a job to run cmd2 that’s queued waiting for enough resources to start running.

## Checking cluster status

    nelson@n71:~$ sinfo
    PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
    grappa      up   infinite     12   idle n[01,04,72-81]
    sampa*       up   infinite     42  down* n[11-41,51-55,59-62,67-68]
    sampa*       up   infinite      1  alloc n56
    sampa*       up   infinite     15   idle n[42-50,57-58,63-66]

This says that there are 27 (12+15) nodes available to run jobs, 1 node that’s running a job, and another 42 that are off or not connected to Slurm right now. The nodes are arranged in two “partitions”; jobs will run on nodes from a single partition only. The default partition is called “sampa”; this includes mostly our older Pentium 4 nodes. There’s another partition for the Grappa folk that includes the newer 12-core Xeons connected with Infiniband.

## Canceling a job
Say scancel <job ID>. You can cancel all your jobs by saying scancel -u <username> or cancel jobs with a specific name by saying scancel -u <jobname>.

## Setting CPU or Memory affinity
Slurm has the ability to control affinity of processes it spawns. As long as you’re using srun to run your MPI binary, something like this will probably get you what you want:
    srun --mem_bind=local --cpu_bind=rank --nodes=2 --ntasks-per-node=6 ./application

Note: mem_bind doesn’t seem to work right now....

## Using disk space
Home directories are stored on an NFS server shared across the entire cluster. This server currently has limited disk space. If you need to read/write lots of data while your job runs, use the local /scratch directory mounted on each node. If you need to store lots of data for a long time, talk to Jacob.

## Reserving nodes

At times, we may want to dedicate access to some subset of nodes to a particular user. If you have sudo privileges, you can tell Slurm about this with a command like

    sudo scontrol create reservation starttime=2012-03-23T16:00 duration=120 nodes=n48,n49 user=nelson,bdmyers

This says that nelson and bdmyers can have exclusive access to nodes n48 and n49 for two hours starting on March 23 at 4pm. Slurm will make sure no jobs are running on those nodes at that time. The machines can then be accessed outside Slurm through SSH, or Slurm jobs can be scheduled within the reservation:

    sbatch --reservation=nelson_5 ./job.sb
