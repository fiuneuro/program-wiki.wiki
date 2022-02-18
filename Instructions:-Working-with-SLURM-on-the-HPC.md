Here we have miscellaneous instructions for working with SLURM on the FIU HPC.

## Running interactive jobs
To run an interactive job, from the command line, type:
```bash
srun -N 1 -q pq_nbc --account iacc_nbc --pty /bin/bash
```
This should be like SSHing into a compute node, so you should see [username]@[node] or something like that on the command line.

## Running large numbers of jobs in parallel

It can be useful to process/analyze many subjects at once in separate jobs.

Here is an example job to run fMRIPrep on participants in a BIDS dataset.
This script should be submitted with `sbatch`'s `--array` parameter.
For example, you could do `sbatch --array=1-10%5 fmriprep.sbatch` to process the first ten subjects (not including the header) in your BIDS dataset's participants.tsv file, with at most 5 jobs running at a time.

```
#!/bin/bash
#SBATCH --job-name=fmriprep
#SBATCH --time=60:00:00
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem-per-cpu=4gb
#SBATCH --account=iacc_nbc
#SBATCH --qos=pq_nbc
#SBATCH --partition=IB_40C_512G
# Outputs ----------------------------------
#SBATCH --output=fmriprep-%a.out
#SBATCH --error=fmriprep-%a.err
# ------------------------------------------

pwd; hostname; date
set -e

#==============Shell script==============#
#Load the software needed
module load singularity-3.5.3

IMG_DIR="/home/data/cis/singularity-images"
BIDS_DIR="/path/to/bids/dataset"
CODE_DIR="/path/to/code/folder"
DERIVS_DIR="${BIDS_DIR}/derivatives/fmriprep"
mkdir -p ${DERIVS_DIR}

# Parse the participants.tsv file and extract one subject ID from the line corresponding to this SLURM task.
# Note that the 0th location is the header of the file
subject=$( sed -n -E "$((${SLURM_ARRAY_TASK_ID} + 1))s/sub-(\S*)\>.*/\1/gp" ${BIDS_DIR}/participants.tsv )

# Place the working directory in the BIDS directory because scratch often has strict storage limits.
WORK_DIR="${BIDS_DIR}/work/fmriprep-${subject}"
mkdir -p ${WORK_DIR}

# Prepare some writeable bind-mount points.
TEMPLATEFLOW_HOST_HOME="${HOME}/.cache/templateflow"
FMRIPREP_HOST_CACHE="$HOME/.cache/fmriprep"
mkdir -p ${FMRIPREP_HOST_CACHE}

# NOTE: You need to have this file in your home directory.
# Make sure FS_LICENSE is defined in the container.
FS_LICENSE="${HOME}/freesurfer_license.txt"

# Designate a templateflow bind-mount point
export SINGULARITYENV_TEMPLATEFLOW_HOME="$HOME/.cache/templateflow"

SINGULARITY_CMD="singularity run --cleanenv \
      -B ${BIDS_DIR}:/data \
      -B ${DERIVS_DIR}:/out \
      -B ${TEMPLATEFLOW_HOST_HOME}:${SINGULARITYENV_TEMPLATEFLOW_HOME} \
      -B ${WORK_DIR}:/work \
      ${IMG_DIR}/poldracklab-fmriprep_21.0.0.sif"

# Compose the command line
cmd="${SINGULARITY_CMD} /data \
      /out \
      participant \
      --participant-label $subject \
      -w /work/ \
      -vv \
      --omp-nthreads 8 \
      --nprocs 8 \
      --mem_mb 32000 \
      --output-spaces MNI152NLin2009cAsym:res-2 anat func fsnative fsaverage5 \
      --notrack \
      --stop-on-first-crash \
      --fs-license-file $FS_LICENSE"

# Setup done, run the command
echo Running task ${SLURM_ARRAY_TASK_ID}
echo Commandline: $cmd
eval $cmd
exitcode=$?

# Output results to a table
echo "sub-$subject   ${SLURM_ARRAY_TASK_ID}    $exitcode" \
      >> ${CODE_DIR}/jobs/${SLURM_JOB_NAME}.${SLURM_ARRAY_JOB_ID}.tsv
echo Finished tasks ${SLURM_ARRAY_TASK_ID} with exit code $exitcode
exit $exitcode

date
```