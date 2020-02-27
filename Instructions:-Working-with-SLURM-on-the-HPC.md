Here we have miscellaneous instructions for working with SLURM on the FIU HPC.

To run an interactive job, from the command line, type:

srun -N 1 -q pq_nbc --account iacc_nbc --pty /bin/bash

This should be like ssh’ing into a compute node, so you should see USERNAME@n057 or something like that on the command line.
