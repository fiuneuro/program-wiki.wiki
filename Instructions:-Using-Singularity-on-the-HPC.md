# An Introduction
## What is Singularity?
[Singularity](http://singularity.lbl.gov) is a [container software](https://en.wikipedia.org/wiki/Operating-system-level_virtualization) specifically designed for clusters. Application containers allow us to package software into a portable, shareable image. The ability to create a static image with all of the dependencies necessary for a given package or workflow allows us to control the environment in which we test, debug, and execute our code. For scientists, this is extremely useful.

Consider a experiment acquiring neuroimaging data over a long period of time. Given the amount of time it takes to process these data (e.g., Freesurfer alone normally takes ~12 hours), it only makes sense to process new subjects as they are acquired. However, even on HPCs, software packages are likely to be updated more than once within the lifespan of the project. This is a problem because it introduces time as a confound. Changes to the software over the lifespan of the experiment will necessarily induce time-related confounds to the processed data. Two common solutions to this are to either 1) process all of the data _after_ it has been acquired or 2) use project-specific environments on the HPC to specify versions of individual software packages when running processing workflows. The former approach is inefficient (although it does prevent data peeking) in that it may cause substantial delays in analyzing the data after acquisition is complete, while the latter is not exactly secure, as changes on the HPC or unsupervised changes to the environment by lab members can affect results without users' knowledge. Container software like Singularity addresses the weaknesses in both of these approaches.

## What are BIDS Apps?
[BIDS Apps](http://bids-apps.neuroimaging.io) are processing and analysis pipelines for neuroimaging data specifically designed to work on datasets organized in [BIDS format](http://bids.neuroimaging.io). These pipelines are able to run on any datasets organized according to this convention (assuming they contain the requisite data, of course). Combined with application container software like Docker or Singularity, this means that the same pipeline will return the same results on the same dataset, no matter where or when you run it!

Moreover, because the majority of these pipelines have been developed by methodologists and have been evaluated in associated publications (e.g., [Esteban et al., 2017](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0184661); [Craddock et al., 2013](https://www.frontiersin.org/10.3389/conf.fninf.2013.09.00042/event_abstract)), they are likely to be of higher quality and better validated than pipelines developed in-lab (typically based on some in-lab dataset). Using independently-developed pipelines also reduces the ability and incentive of researchers to leverage the [analytic flexibility](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3468892/) inherent to neuroimaging data in order to [p-hack](http://www.stat.columbia.edu/~gelman/research/unpublished/p_hacking.pdf) (whether intentionally or not) their pipelines to produce the most appealing results in their data.

# Instructions for building Singularity images for the FIU HPC
1. **Install Docker on a local machine.** While Singularity images can be built without Docker, there are already several tools designed specifically to work with neuroimaging software in Docker images.
    - [Instructions for installing Docker.](https://docs.docker.com/install/)
    - NOTE: You only need to install Docker if you want to use an image that does not already exist on the HPC.
2. **Build a Docker image for your workflow or environment of interest.** Pre-existing workflows (e.g., BIDS Apps), are often released on [Docker Hub](https://hub.docker.com). Alternatively, if all you have is a GitHub repository associated with the workflow containing a Dockerfile, you can build the Docker image from that. Finally, if you are interested in designing a Docker image with specific versions of different neuroimaging software packages, [Neurodocker](https://github.com/kaczmarj/neurodocker) makes that process very easy.
    - To build a Docker image for a BIDS App:
         - BIDS Apps are released on Docker Hub. You can locate the necessary repository by searching directly on Docker Hub, by following a link typically provided in the BIDS App's GitHub repository's README, or by following a link on the BIDS-Apps website.
         - Docker images hosted on Docker Hub can be built with a simple command
           ```bash
              docker pull poldracklab/mriqc:0.10.4
           ```
         - This is just an example command, which builds the `0.10.4` release of the [poldracklab/mriqc](https://hub.docker.com/r/poldracklab/mriqc/) BIDS App locally.
    - To build a Docker image for a Neurodocker-built environment:
         1. First, create a Dockerfile with Neurodocker
            ```bash
             docker run --rm kaczmarj/neurodocker:v0.3.2 generate -b centos:7 -p yum \
                 --afni version=latest install_r=True install_python3=True > /Users/tsalo/afnir_docker/Dockerfile
             ```
             - This is just an example command. It uses the `v0.3.2` release of Neurodocker ([kaczmarj/neurodocker](https://hub.docker.com/r/kaczmarj/neurodocker/)) to build an image, which will use Centos 7 as its OS, with yum as its package installer, along with AFNI's latest version including R (and AFNI's R dependencies) and Python 3. Neurodocker's GitHub repository's README has more complete documentation.
             - NOTE: You shouldn't need to download the Neurodocker image directly, because Docker should recognize whether you have it already and should download it automatically based on the name (`kaczmarj/neurodocker`) and tag (`v0.3.2`) if you don't.
         2. Next, build a Docker image using the Dockerfile.
            ```bash
            docker build /Users/tsalo/afnir_docker/ -t afnir:v0.0.1
            ```
            - This builds a Docker image on the local machine with the tag `afnir:v0.0.1`. This step can be used for any given Dockerfile, not just one written with Neurodocker.
3. **Build a Singularity image from the Docker image.** You do not need to install Singularity locally to do this. In fact, there is a nice Docker image built specifically for this step: [singularityware/docker2singularity](https://hub.docker.com/r/singularityware/docker2singularity/).
    - To build the Singularity image, you must call `docker2singularity` using the image name and tag
      ```bash
         docker run -v /var/run/docker.sock:/var/run/docker.sock \
             -v /output/directory:/output \
             --privileged -t --rm singularityware/docker2singularity \
             -m "/scratch" poldracklab/mriqc:0.10.4
      ```
    - This command builds a Singularity image file (an actual `.img` file) saved to the output directory (in this case, `/output/directory`) for the Docker image `poldracklab/mriqc:0.10.4`. The most important thing to note here is that **you need to specifically mount the volume `/scratch` in the Singularity image**. This is a step necessary specifically for the FIU HPC. Singularity images only have access to specific directories, and without this step, your image will only be able to access your home directory on the server. The Singularity configuration on the FIU HPC explicitly allows users to bind `scratch`, but no other shared directories (e.g., `/home/data`).
4. **Copy the Singularity image over to the FIU HPC.** The image will probably be ~10-15GB, so allow some time for the image to be copied over.
5. **Change the Singularity image permissions.** The image will be created with `rw-r--r--` permissions by default, but, in order to use it, you will need to give it at least `wx-wx----` permissions (`x` to for you and fellow lab members to run the image and `w` for you all to delete the image if necessary.

# Instructions for using your Singularity images on the FIU HPC
1. **Copy your data to `/scratch`.** Your Singularity image can only access `/scratch` and _your_ home directory.
2. **Write a sub file for your job.**
    - An [example sub file](https://github.com/FIU-Neuro/department-wiki/blob/master/example-job-files/example-bids-app.sub) for processing data with a BIDS App.
    - An example sub file for using a Singularity image as an environment. **Not yet figured out, but more information available [here](https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/lsf_welcome/lsf_kc_singularity.html).**
3. **Submit said job.** E.g., `bsub<job_file.sub`.