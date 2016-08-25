# Overview
Some interesting aspects of the functioning of the Slurm Cluster Controller has been analyzed.

The Cluster configuration in this analysis was running just one controller, database daemon, MySQL database and two worker nodes. It is required to run no backup controller and/or database daemon for a better understanding what will happen without a backup component that can take active control when another component is down.

# The Controller


## Initializing Phase

### Determining of the Latest Job ID
The latest job ID is extracted out of the header record from the **job_state** file if able.

### Initialization of the Job ID Sequence
The Job ID sequence defined internally as the **job_id_sequence** variable is initialized from the startup and is assigned the value of the latest determined job ID from the **job_state** file plus 1. The next processing job gets this value assigned and so on.

### Recovery of Saved Job State Information
All saved job state information are recovered from the **job_state** file, so they can be scheduled on the worker nodes.



## Working Phase



## Finishing Phase