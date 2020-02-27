Here we have miscellaneous instructions for working with SLURM on the FIU HPC.

## Running interactive jobs
To run an interactive job, from the command line, type:
```bash
srun -N 1 -q pq_nbc --account iacc_nbc --pty /bin/bash
```
This should be like SSHing into a compute node, so you should see [username]@[node] or something like that on the command line.
