# Running the Dosenbach Lab Pipeline on the CHPC

This guide will explain how to run the Dosenbach lab pipeline on the [WashU CHPC](https://sites.wustl.edu/chpc/).

## Making an account

Go to https://sites.wustl.edu/chpc/ and fill out the form. You should get a response within a day or two with an activated account.

## Getting your data onto the CHPC

To get your data on to the CHPC see refer to this guide: https://rcifw.github.io/getting-started/import-export-data.html

For this tutorial, I've created a test dataset that you can use to follow along. You can find it at this [link](https://wustl.box.com/shared/static/g9oj72bxbr9gaqcyooas3kwcyo2l9qha.zip).

## Getting the pipeline

Similar to transferring your data, you also need an apptainer image of the data. You can find an image of the pipeline at this location: `/net/10.20.145.45/DOSENBACH03/GMT3/Andrew/apptainer_images`. Note that each image is versioned by date. It is highly recommended to obtain and use the latest version of the pipeline image as it may contain the latest bug fixes and features.

Because the pipeline images are quite large, it is recommended that you store them on the lab group storage (this should be available under `/scratch/[your_username]` at the time of writing. However, you may find that other lab members have already copied the same image to the group storage, so try to minimize duplicate images if possible!

## Using Apptainer

[Apptainer](https://apptainer.org/docs/user/latest/) is a container platform similar to [docker](https://docs.docker.com/), but designed for high performance computing clusters. Unlike docker, Apptainer does not require root privileges to run.

> [!NOTE]  
> If you have experience with docker, many concepts in Apptainer may seem familiar to you. In fact, many subcommands in docker have a 
> similar analogue in Apptainer.
>
> If you aren't familiar with docker. Don't worry! This tutorial will explain the fundamentals.

### What are containers?

Containers are isolated compute environments that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another.

<img src="https://www.backblaze.com/blog/wp-content/uploads/2018/06/Containers-Transparent-Fill-01-1024x1024.png" width=500px>

*Containers make it easy to deploy complex software, since they package all the necessary dependencies to run them. They run alongside a host operating system via a container service (e.g. docker, Apptainer, etc.)*

Unlike virtualization, containers only contain the software parts of a compute environment, meaning they are more lightweight than a typical virtual machine. In general, containers are typically userspace linux images that share the same kernel as the host operating system that they run on.

### How are containers made?

> [!NOTE]  
> This section is purely for informational purposes. If you want to get to running the pipeline, feel free to skip it!

Containers are made using definition files, typically inheriting from a base linux image. Though Apptainer and docker might have different syntax for defining containers, both typically use base linux images from [dockerhub](https://hub.docker.com/) which is an online repository of container images hosted on the web. For example, here are two definition files for both docker and Apptainer:

Docker Example:
```Dockerfile
FROM ubuntu:22.04
LABEL maintainer="Andrew Van <vanandrew@wustl.edu>"

ENV DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y python3 python3-pip

ENTRYPOINT["python"]
```

Apptainer Example:
```singularity
Bootstrap: docker
From: ubuntu:22.04
stage: image

%post
    export DEBIAN_FRONTEND=noninteractive
    apt-get update && apt-get install -y python3 python3-pip

%runscript
   exec python $@
```

Both of these scripts use the `Ubuntu 22.04` base image, then install python3 in their respective containers. The final lines of both definition files specify that the default application to run is `python`, so when a user executes the container (using the default arguments) it will call `python`. Using these definition files, software developers can automate the construction and packaging of applications into containers that can be distributed across systems.

How to actually create, define, and build container definitions is beyond the scope of this tutorial, but you can find more information on both [Dockerfiles](https://docs.docker.com/engine/reference/builder/) and [Apptainer Definitions](https://apptainer.org/docs/user/main/definition_files.html).

One distinction to note between docker and Apptainer is that docker containers are always run as the `root` user. You may think this is a security hazard, but docker containers are typically deployed to cloud systems that are ephemeral and only last the lifetime of an application. However, for the typical high performance research cluster, this can pose as a security issue for those trying to run their containers as `root`.

The design of Apptainer, in contrast, operates around the normal user. While Apptainer containers are built under the `root` user, running the container only gives the same privileges as the user that's running it. This design does have implications for Apptainer containers however, as this design forces Apptainer containers to be read-only*.

> [!NOTE]  
> *Technically, Apptainer containers can be writable if you use [persistent overlays](https://apptainer.org/docs/user/main/persistent_overlays.html), but this is more like putting a writable layer on top of a read-only container.
>
> The main point is that Apptainer containers (unlike docker containers) are not meant to be modified by the end-user.

### The pipeline container

Now that we know what a container is. Let's talk about the pipeline container. The pipeline container is stored as an *.sif file, which is Apptainer's format for storing containers.

> [!NOTE]  
> The rest of this tutorial will use an `sif` image I have stored at `/scratch/vanandrew/me_pipeline_20231026.sif`. It is recommended you
> use the latest pipeline image if a newer one is available.

First, `ssh` into a login node on the CHPC:

```bash
ssh [username]@login3.chpc.wustl.edu)
```

Next, we must load the `apptainer` module on the CHPC.

```bash
module load apptainer
```

Running the above command will allow us to call the `apptainer` command on our PATH.

Now let's try running the actual container. The basic syntax for an `apptainer` command is:

```bash
apptainer [run/exec/shell] [apptainer options] [apptainer image (e.g. *.sif)] [image flags/options]
```

An `apptainer` image can be invoked with three different commands:

1. `run`: This will invoke the image's `RUNSCRIPT`, which is the default script set by the image creator. For the pipeline, this defaults to the `run_pipeline` command, which is the pipeline's BIDS interface script.

2. `exec`: This will allow you to run an arbitrary command on the image. For example, if one wanted to run the non-BIDS interface on the pipeline, you could use `apptainer exec [apptainer options] me_pipeline.sif run_script [run_script options]`.

3. `shell`: This will run a bash shell. This is useful for debugging the image or investigating its contents.

Now, try running the following command below:

```bash
apptainer run --unsquash --writable /scratch/vanandrew/me_pipeline_20231026.sif -h
```

> [!NOTE]  
> The `--unsquash` option converts the image to a temporary sandbox, which seems to be necessary for running apptainer images
> on the CHPC (you will get an error if you do not include it!)
>
> The `--writable` option allows temp files do be written to the disk. `--writable-tmp` should in theory also work (it only allows `/tmp` to 
> be writable, but I personally have not tested it).

When you execute the following command, you should see the following help message:

```bash
usage: run_pipeline [-h] {structural,functional,params} ...

TODO

options:
  -h, --help            show this help message and exit

pipeline:
  {structural,functional,params}
                        pipeline to run
    structural          Structural Pipeline
    functional          Functional Pipeline
    params              Generate params file

Vahdeta Suljic <suljic@wustl.edu>, Andrew Van <vanandrew@wustl.edu> 12/09/2022
```

For those of you interested in using the non-BIDS interface you can use the following:

```bash
apptainer exec --unsquash --writable /scratch/vanandrew/me_pipeline_20231026.sif run_script -h
```

and you should see:

```bash
usage: run_script [-h] [--fs_license FS_LICENSE] [--log_file LOG_FILE] [--tmp_dir TMP_DIR]
                  {FreeSurfer2CaretConvertAndRegisterNonlinear_MSM.sh,Functional_pp_batch_ME_NORDIC.csh,ME_cross_bold_pp.csh,ME_fcMRI_preproc.csh,PostFreeSurferPipeline_fsavg2fslr.sh,Resampling_AV.csh,RibbonVolumetoSurfaceMapping.csh,Structural_pp.csh,SurfaceMappingCiftiCreation.csh,create_ribbon_pp.csh,native_to_atlas_resample_surface.csh,native_to_atlas_resample_surface_nl.csh,one_step_resampling_AV.csh}
                  [script_args ...]

Good Luck Brave Soul!

positional arguments:
  {FreeSurfer2CaretConvertAndRegisterNonlinear_MSM.sh,Functional_pp_batch_ME_NORDIC.csh,ME_cross_bold_pp.csh,ME_fcMRI_preproc.csh,PostFreeSurferPipeline_fsavg2fslr.sh,Resampling_AV.csh,RibbonVolumetoSurfaceMapping.csh,Structural_pp.csh,SurfaceMappingCiftiCreation.csh,create_ribbon_pp.csh,native_to_atlas_resample_surface.csh,native_to_atlas_resample_surface_nl.csh,one_step_resampling_AV.csh}
                        Script to run.
  script_args           Arguments to script.

options:
  -h, --help            show this help message and exit
  --fs_license FS_LICENSE
                        Path to freesurfer license file.
  --log_file LOG_FILE   Path to log file
  --tmp_dir TMP_DIR     Path to temporary directory.

Vahdeta Suljic <suljic@wustl.edu>, Andrew Van <vanandrew@wustl.edu> 12/08/2022
```

The rest of this tutorial assumes you will be assuming you are using the BIDS interface, but the rest of the instructions are translatable to the non-BIDS interface.

We are able to run the pipeline, but now lets try processing some data. You can download a test dataset I've prepared with the following command:

```bash
# First, let's navigate to lab group storage, replace [your_username] with your actual username!
cd /scratch/[your_username]

# Now we'll download the test dataset to this directory
wget -O test_dataset.zip https://wustl.box.com/shared/static/g9oj72bxbr9gaqcyooas3kwcyo2l9qha.zip && unzip test_dataset.zip && rm test_dataset.zip
```

This will download a folder called `test_dataset` to `/scratch/[your_username]`, where [your_username] is your username.

> [!NOTE]
> From here on, I will use my username `vanandrew` in examples. Replace this with your own username on the CHPC!

Now let's talk about binding mounts. When you run a container, it is run in it's own isolated filesystem, which is completely segregated from the host filesystem. So to allow our container to access data on the host, we must use a binding mount.

Binding mounts allow you to share data between the host environment and the container environment. The basic syntax of a bind mount is:

```bash
-B [path on host]:[path on container]
```

For example, `-B /scratch/vanandrew:/mnt` will make your files under `/scratch/vanandrew` on the host, available at `/mnt` on the container. You can add multiple bind mounts by specifying the `-B` flag multiple times. For example:

```bash
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt -B /home/vanandrew/:/root /scratch/vanandrew/me_pipeline_20231026.sif [pipeline options] 
```

> [!NOTE]  
> By default, `apptainer` will automatically mount your home directory (i.e. it runs -B /home/[your_username]:/home/[your_username]).
> If your data is already under your home directory, then you don't need to use a bind mount. 

Now that our container can access data on the host. Let's process our test dataset. We can invoke the structural processing with:

```bash
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset
```

Note that when I invoke the pipeline options, I am using paths relative to the container (i.e. `/mnt` not `/scratch/[your_username`) since the pipeline only sees the container's filesystem not the host. Since `/scratch/vanandrew` has been bound to `/mnt`, any files the container writes to `/mnt` will be available under `/scratch/vanandrew`.

And with this, you can use the `apptainer` pipeline image to run the pipeline just as you would natively. For more details on pipeline operation and options, please see: https://github.com/DosenbachGreene/processing_pipeline#usage. In the next section, I'll review some common ways you may be interested in running the pipeline using the `apptainer` syntax.

### Running the pipeline (Examples)

#### BIDS mode

To generate a custom config file, use the `params` subcommand:

```bash
# This will generate a config file called `config.toml` under `/scratch/vanandrew` on the host
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif params /mnt/config.toml

# open the config.toml file with your favorite text editor and modify it for your usage. 

# we can load the config file in the pipeline using the --config option
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset --config /mnt/config.toml
```

> [!NOTE]
> A freesurfer license is needed to run the pipeline.
> This can be obtained at https://surfer.nmr.mgh.harvard.edu/registration.html
>
> You can then specify the license file using the --fs_license flag on the pipeline:
> ```bash
> # assuming the license file is at /scratch/vanandrew/license.txt
> apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset --fs_license /mnt/license.txt
> ```
>
> The below examples don't show this flag for brevity, but it should be included for each command
> invocation.

Structural pipeline:

```bash
# this will save the pipeline outputs in the BIDS dataset folder under derivatives/me_pipeline
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset

# this changes the output directory to `/scratch/vanandrew/myoutput`
mkdir -p /scratch/vanandrew/myoutput  # the directory on host must exist
# writes the outputs to `/scratch/vanandrew/myoutput/derivatives/me_pipeline`
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/myoutput:/root /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset /root/derivatives/me_pipeline

# this will run a specific participant (note that this is without the sub- prefix)
# for example, if the participant is called sub-MSCHD02
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset --participant_label MSCHD02

# this will run a specific module (use --help to see the full list of modules)
# below example will just run freesurfer step
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif structural /mnt/test_dataset --module_start SURFACE_CREATION
```

Functional pipeline:

```bash
# similar to the structural pipeline, this will save pipeline outputs in the BIDS dataset folder under derivatives/me_pipeline
# note that the structural pipeline must be run first
# the functional pipeline must also use the same output folder as the structural pipeline (so it can find the structural output files in needs
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif functional /mnt/test_dataset

# writes the outputs to `/scratch/vanandrew/myoutput/derivatives/me_pipeline`
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/myoutput:/root /scratch/vanandrew/me_pipeline_20231026.sif functional /mnt/test_dataset /root/derivatives/me_pipeline

# like the structural pipeline, you can also process a specific participant
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif functional /mnt/test_dataset --participant_label MSCHD02
# and even a specific session using --session_filter
# below example is when the sessions are called ses-resptest01, ses-resptest02
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif functional /mnt/test_dataset --participant_label MSCHD02 --session_filter resptest01 resptest02
# you can use regular expressions to use more complex filters
# below will only process run 01 and 02 of each session
apptainer run --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif functional /mnt/test_dataset --participant_label MSCHD02 --regex_filter run-0[1-2]
```

#### non-BIDS mode

> [!NOTE]
> Similar to `run_pipeline` above. Use `--fs_license` and specify a freesurfer license file.
>
> ```bash
> apptainer exec --unsquash --writable -B /scratch/vanandrew:/mnt  /scratch/vanandrew/me_pipeline_20231026.sif run_script --fs_license /mnt/license.txt Structural_pp.csh struct.params instructions.params 
> ```
>
> add `--fs_license` to all the commands below

Assuming your DICOM study directories are located at `/scratch/vanandrew`, then:

Structural Pipeline:

```bash
# because the csh scripts require you to be in the same directory as the data
# we call bash -c so we can execute two commands
# first changing to /mnt
# then invoking the run_script program to run our script
apptainer exec --unsquash --writable -B /scratch/vanandrew:/mnt  /scratch/vanandrew/me_pipeline_20231026.sif bash -c "cd /mnt; run_script Structural_pp.csh struct.params instructions.params"
```

Functional Pipeline:

```bash
# because the csh scripts require you to be in the same directory as the data
# we call bash -c so we can execute two commands
# first changing to /mnt
# then invoking the run_script program to run our script
apptainer exec --unsquash --writable -B /scratch/vanandrew:/mnt /scratch/vanandrew/me_pipeline_20231026.sif run_script Functional_pp_batch_ME_NORDIC.csh func.params instructions.params 
```

## Submitting the pipeline as a SLURM job

So far, we have been doing everything on a login node, but for actual data processing, we actually want to use compute nodes.

To do this, we will use the `sbatch` command, which enables you to submit a shell script as a job to the SLURM workload manager for running things on the compute nodes. So let's first wrap everything we did above into a shell script that we can submit to SLURM. The following will be our `structural_pipeline.sh`:

```bash
#!/bin/bash

#SBATCH --job-name me_pipeline
#SBATCH --nodes 1
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 1
#SBATCH --mem 32G
#SBATCH --time 1:00:00
#SBATCH --output /scratch/vanandrew/logs/%A.out
#SBATCH --error /scratch/vanandrew/logs/%A.err
#SBATCH --partition free

# load apptainer
module load apptainer

singularity run \
    --unsquash \
    --writable \
    -B /scratch/vanandrew:/mnt \
    /scratch/vanandrew/me_pipeline_20231026.sif \
    structural \
    /mnt/test_dataset
```

Then we can submit the job using `sbatch ./structural_pipeline.sh`. When you type `squeue -u [your_username]` you should see your job submitted on the queue.

> [!NOTE]
> The above job may not complete, since I'm using free compute nodes as a demonstration. You will need to request more resources/time in
> your actual processing. In general, I find 64G of memory and 8 cpus to be sufficient, but this can obviously scale based on how many 
> participants in your dataset and how much you want to spend.

> [!NOTE]
> For more details on submitting jobs to SLURM and pricing, please see
> the [CHPC documentation](https://rcifw.github.io/getting-started/slurm-basics.html).

One useful modification we can make to our script, is that we can add an argument input so we can submit multiple participants in parallel:

```bash
#!/bin/bash

#SBATCH --job-name me_pipeline
#SBATCH --nodes 1
#SBATCH --ntasks 1
#SBATCH --cpus-per-task 1
#SBATCH --mem 32G
#SBATCH --time 1:00:00
#SBATCH --output /scratch/vanandrew/logs/%A.out
#SBATCH --error /scratch/vanandrew/logs/%A.err
#SBATCH --partition free

PARTICIPANT=${1}

# load apptainer
module load apptainer

singularity run \
    --unsquash \
    --writable \
    -B /scratch/vanandrew:/mnt \
    /scratch/vanandrew/me_pipeline_20231026.sif \
    structural \
    /mnt/test_dataset \
    --participant_label ${PARTICIPANT}
```

Then we can submit multiple jobs for each participant like so:

```bash
sbatch ./structural_pipeline.sh [participant]
```

Let's say we have a list of participants stored in a file called `participants.txt`, then we can simply do:

```bash
for p in $(cat participants.txt); do sbatch ./structural_pipeline.sh $p; done
```

which will run `sbatch` on each participant creating a job for each one. By doing this, you can submit multiple jobs on the SLURM job queue.
