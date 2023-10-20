# Running the Dosenbach Lab Pipeline on the CHPC

This guide will explain how to run the Dosenbach lab pipeline on the [WashU CHPC](https://sites.wustl.edu/chpc/).

## Making an account

Go to https://sites.wustl.edu/chpc/ and fill out the form. You should get a response within a day or two with an activated account.

## Getting your data onto the CHPC

To get your data on to the CHPC see refer to this guide: https://rcifw.github.io/getting-started/import-export-data.html

The rest of this tutorial assumes you have data on the CHPC to work with.

## Getting the pipeline

Similar to transferring your data, you also need an apptainer image of the data. You can find an image of the pipeline [TODO here]. Note that each image is versioned by the date and time. It is highly recommended to obtain and use the latest version of the pipeline image as it may contain the latest bug fixes and features.

Because the pipeline images are quite large, it is recommended that you store them on the lab group storage. In fact, you may find that other lab members have already copied the same image to the group storage! Try to minimize duplicate images if possible.

## Using Apptainer

[Apptainer](https://apptainer.org/docs/user/latest/) is a container platform similar to [docker](https://docs.docker.com/), but designed for high performance computing clusters. Unlike docker, Apptainer does not require root privileges to run.

> [!NOTE]  
> If you have experience with docker, many concepts in Apptainer may seem familiar to you. In fact, many subcommands in docker have a 
> similar analogue in Apptainer.
>
> If you aren't familiar with docker. Don't worry! This tutorial will explain the fundamentals of each command.

### What are containers?

Containers are isolated compute environments that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another.

<img src="https://www.backblaze.com/blog/wp-content/uploads/2018/06/Containers-Transparent-Fill-01-1024x1024.png" width=500px>

*Containers make it easy to deploy complex software, since they package all the necessary dependencies to run them. They run alongside a host operating system via a container service (e.g. docker, Apptainer, etc.)*

Unlike virtualization, containers only contain the software parts of a compute environment, meaning they are more lightweight than a typical virtual machine. In general, containers are typically userspace linux images that share the same kernel as the host operating system that they run on.

### How are containers made?

> [!NOTE]  
> This section is purely for informational purposes. If you want to get to running the pipeline, feel free to skip it!

Containers are made using definition files, typically inheriting from base linux image. Though Apptainer and docker might have different syntax for defining containers, both typically use base linux images from [dockerhub](https://hub.docker.com/) which is an online repository of container images hosted on the web. For example, here are two definition files for both docker and Apptainer:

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

How to actually create, define, and build container definitions is beyond the scope of this tutorial, but you can find more information on both [Dockerfiles](https://docs.docker.com/engine/reference/builder/) and [Apptainer Definitions](https://apptainer.org/docs/user/main/definition_files.html). Hopefully this small section has given you some insight into how they work.

One distinction to note between docker and Apptainer is that docker containers are always run as the `root` user. You may think this is a security hazard, but docker containers are typically deployed to cloud systems that are ephemeral and only last the lifetime of an application. However, for the typical high performance research cluster, this can pose as a security issue for those trying to run their containers as `root`.

The design of Apptainer, in contrast, operates around the normal user. While Apptainer containers are built under the `root` user, running the container only gives the same privileges as the user that's running it. This design does have implications for Apptainer containers however, as this design forces Apptainer containers to be read-only*.

> [!NOTE]  
> *Technically, Apptainer containers can be writable if you use [persistent overlays](https://apptainer.org/docs/user/main/persistent_overlays.html), but this is more like putting a writable layer on top of a read-only container.
>
> The main point is that Apptainer containers (unlike docker containers) are not meant to be modified by the end-user.

### The pipeline container

Now that we know what a container is. Let's talk about the pipeline container. The pipeline container is stored as an *.sif file, which is Apptainer's format for storing containers.

> [!NOTE]  
> The rest of this tutorial will use `me_pipeline.sif` as the name of the container. Substitute it with your container's filename.

Let's first take a look inside the container to get a feel for how it works. First, navigate to the location of your container. Then run:

```bash
module load apptainer

apptainer shell me_pipeline.sif
```

The first line loads the `apptainer` module so we can call the `apptainer` program.

> [!NOTE]
> The `module load` command is a part of the CHPC. You can see a full list of available software you can load [here](https://rcifw.github.io/software/software.html).

The second line loads the container and creates a bash shell that we can use to navigate inside it. After running the command you should see the following:

```bash
Apptainer> 
```

The prompt change indicates that you are now in the apptainer container. Now let's navigate to `/` and `ls` it:

```bash
cd /
ls /
```

Compare this to the `/` directory outside of your container in another terminal. Notice anything? They are different! As mentioned before, containers are an entirely* isolated environment that brings it's own dependencies to run the packaged application.

I've put entirely with an *, because containers aren't completely isolated. Containers can have mount points that enable the sharing of data between the host OS and the container. Let's take a look at one such mount point:

```bash
df -h
```

Notice anything? Depending on where you started your apptainer command. You may notice only one directory or two.