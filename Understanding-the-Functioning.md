# Overview
Some interesting aspects of the functioning of the Slurm Cluster Controller has been analyzed.

The Cluster configuration in this analysis was running just one controller, database daemon, MySQL database and two worker nodes.  

It is required to run no backup controller and/or database daemon for a better understanding what will happen without a backup component that can take active control when another component is down.

# The Controller

The following files are saved under the defined directory path by the parameter *StateSaveLocation* in the **slurm.conf** file:
* job_state file
* dbd.messages file

## Initializing Phase

### Determining of the Latest Job ID
The latest job ID is extracted out of the header record from the **job_state** file if able.

### Initialization of the Job ID Sequence
The Job ID sequence defined internally as the **job_id_sequence** variable is initialized from the startup and is assigned the value of the latest determined job ID from the **job_state** file plus 1. The next processing job gets this value assigned and so on.

### Recovery of Saved Job State Information
All saved job state information are recovered from the **job_state** file e.g. to schedule pending jobs after a restart of the controller to the worker nodes.

## Working Phase

### Saving Job State Information
Job state information are written to disk every five seconds by default. If the slurmctld process or hardware fails before state information reaches disk this can result in lost of job state information e.g. jobs are not scheduled on the next startup of the controller hence the job states might not be recovered.

Within that action the current **job_id_sequence** variable is also saved to the **job_state** file.

The threshold for defining the time interval for writing state saves to disk can be configured in the Slurm source code and be changed for that reason just at build time by defining the following global variable **SAVE_MAX_WAIT**.

### Purging of Completed Job Information to the Accounting Database
A purge of finished job information is performed by the controller to the database daemon at least every 5 minutes by default.

The parameter called as **MinJobAge** can be configured in the **slurm.conf** file.

### Transferring Saved Database Messages
The controller loads database messages from the **dbd.messages** file and transfers them to a previous inactive database daemon when its active again.

## Finishing Phase

### Writing Database Messages to Disk
If the database daemon is unavailable the controller will write cached messages for communicating to the database daemon to the **dbd.messages** file.

> Note:  
If the controller crashes the cached database messages for the database daemon are lost.

### Saving the Job ID Sequence
The **job_id_sequence** is saved to the header record of the **job_state** file.