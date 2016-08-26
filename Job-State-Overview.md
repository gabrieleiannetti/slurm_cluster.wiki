The following job state descriptions are extracted from the **slurm.h.in** file of the source code.

|Job State   |Description                               |
| :---:      |     :---:                                |
|0           | Queued waiting for initiation            |
|1           | Allocated resources and executing        | 
|2           | Allocated resources, execution suspended | 
|3           | Completed execution successfully         |
|4           | Canceled by user                         | 
|5           | Completed execution unsuccessfully       |
|6           | Terminated on reaching time limit        |
|7           | Terminated on node failure               | 
|8           | Terminated due to preemption             | 
|9           | Terminated due to node boot failure      |