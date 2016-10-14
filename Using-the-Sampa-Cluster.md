The Sampa group has a cluster of ~40 machines connected with 40 gigabit Infiniband (and 10 gigabit Ethernet).

Many are under the control of a parallel job submission system called Slurm. This document describes how to use the Slurm-scheduled machines.

## Connecting to the Sampa private network

Most of our machines have IP addresses that are not directly reachable from the CSE network or the public Internet, so using them requires connecting to the private network. If you’re not in the lab or on the VPN, you can SSH to the headend machine like this:

    ssh sampa-gw.cs.washington.edu

If you are in the lab, or if you have set up the VPN on your computer (see https://github.com/uwsampa/sampaCluster/wiki/Sampa-VPN-Clients for details on how to do this), you can SSH directly to the cluster headend like this:

    ssh cluster.sampa

More details are [here](https://github.com/uwsampa/sampaCluster/wiki/Connecting-to-the-Sampa-private-network).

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
Home directories are stored on an NFS server shared across the entire cluster. This server currently has limited disk space. If you need to read/write lots of private local data while your job runs, use the local /scratch directory mounted on each node. If you need to read/write shared data, create a directory under /shared, which is mounted on all machines. Just try to avoid reading or writing lots of data stored in your home directory.

## Reserving nodes

Use our script ```srun-reserve```. To reserve 4 nodes for 14 days, run a command like this:

```
$ srun-reserve --nodes=4 --time=14-0
Submitted batch job 18843
Tue Jun  2 16:37:07 2015
  JOBID PARTITION     NAME     USER    STATE       TIME TIMELIMIT  NODES NODELIST(REASON)
  18843     sampa reserved   nelson  RUNNING       0:00 14-00:00:00      4 n[27-28,35-36]
```

When you see "Submitted batch job" you know the nodes are ready to use. You can see that this job has been allocated nodes n27, n28, n35, and n36. 

You can use the ```-w``` flag to reserve a particular node or nodes.

When you are done with the reservation use ```scancel``` to kill the job:

```
scancel 18843
```

You can run things on all the machines under this reservation with `srun` by specifying the job id:

```
$ srun --jobid=18854 bash -c 'echo hello from $(hostname)'
hello from n36
hello from n35
hello from n33
hello from n34
```

Slurm has another mechanism for reserving nodes with ```scontrol``` but we discourage its use; its confusing UI often leads to reservations overlapping with other jobs.


## Mapping the /sampa drive to your local machine (MacOSX)

If you wish to map the /sampa drive on to your local machine (if for instance you would be more productive editing the files on the /sampa drive from the comfort of your favorite GUI-based text editor) follow the steps below. Those instructions only apply for MacOSX:
* First and foremost you need to make sure that your uid matches your sampa user name. It's a little tricky to modify your uid, but you can refer to this [guide](https://www.inteller.net/notes/change-user-id-on-snow-leopard).
* Make sure you have a connection open to the Sampa VPN (e.g. using Tunnelblick). If you don't know how to connect to the Sampa VPN, refer to the instructions above.
* Create a sampa directory on your local machine: `sudo mkdir /sampa`
* Next edit the `auto_master` file in the `/etc` directory to add the following line: `/-          auto_sampa`
* Create a new file `auto_sampa` in the `/etc` directory and set its content to the following line `/sampa -resvport,bg,hard,rw,nfc,nolocks,locallocks,intr,wsize=32768,rsize=32768,tcp 10.1.1.1:/sampa`
* Now restart automount: `sudo automount -vc`
* The /sampa drive should now be mapped to your local machine! 

## Mounting /sampa and /shared from Linux

The following commands should allow you to mount /sampa and /shared from within the sampa network:

    sudo mount praia:/sampa /sampa
    sudo mount n08:/compressed /shared

Or add these to /etc/fstab to mount on start up:

    praia:/sampa /sampa nfs4 defaults,hard,intr 0 0
    n08:/compressed /shared nfs4 defaults,hard,intr,noacl,rsize=262144,wsize=282144 0 0

The /sampa and /shared directories should be created before attempting mount.

## Check/Install packages

There are many packages installed under /sampa/share/linuxbrew. To use them, you can modify the settings.sh file and then do the following:

```
source /sampa/share/linuxbrew/settings.sh
```

Or add it into your bashrc file.


## Reboot nodes

It might be good to reboot the cluster nodes every once in a while. Especially if the `/tmp` fills up on these nodes (seeing a node marked as "drain" in slurm might point towards that problem). Here's what to do to reboot nodes (assume that we are rebooting nodes n[14-18] in this example):

```
for i in 14 15 16 17 18; do sudo ipmitool -Usampa -f /sampa/share/ipmi/pw -Hc$i power cycle; done
```

Once the nodes are back up, they may be marked as "down" by slurm when running `sinfo`. To alleviate this issue run:

```
sudo scontrol update nodename=n[14-18] state=resume
```

For completeness, if you need to check that `/tmp` is empty on all of these nodes:

```
srun --partition=sampa --nodes=21 --label df -h | grep /tmp
```
