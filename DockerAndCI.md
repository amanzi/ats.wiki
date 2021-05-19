# Docker Guide for ATS

## Users

Docker images are automatically created for each branch of both Amanzi and ATS, and stored at DockerHub under the group [metsi](https://hub.docker.com/u/metsi).  

### Getting started: check the version

To quickly test your local docker environment you can use 

    docker run -it --rm metsi/ats:ats-1.1-latest ats --version

and you should see output like,

    ATS version 1.0.0_4dcfba79

Docker will download the image from dockerhub.com if you don't have it stored locally already.

### Running tests and demos

To use the python scripts included with the tests and demos you need the ATS source code. There are a number of ways to get the source code (probably need a page on the options or is it in the user guide).  

To run the tests directly with the Docker image and plot the results without using the included scripts, and post process or plot with your  own scripts, you don't need the ATS Source code. 

#### Getting the ATS source code with Git

To obtain the ATS 1.1 release source using git,

    cd <YOUR_PATH_TO_CODES>
    git clone https://github.com/amanzi/amanzi amanzi-1.1
    cd amanzi-1.1
    git checkout amanzi-1.1
    git submodule update --init --recursive
    cd src/physics/ats
    git checkout ats-1.1

This will clone the amanzi repository, checkout the release branch (amanzi-1.1), then from there update the submodule for ATS (also putting you on the ats-1.1 branch).

#### Set the ATS_SRC_DIR environment variable

Now that you have the source, you need to set the ATS_SRC_DIR so the python scripts can find a few custom modules.  For bash you would enter 

    export ATS_SRC_DIR=<YOUR_PATH_TO_CODES>/amanzi-1.1/src/physics/ats

#### Getting the ATS demos 

To obtain the ATS demos using git, 

    cd <YOUR_PATH_TO_CODES>
    git clone https://github.com/amanzi/ats-demos ats-demos-1.1
    cd ats-demos-1.1
    git checkout ats-demos-1.1

This will clone the ats-demos repository, and checkout the release branch (ats-1.1). 

#### Running a demo problem

There is a script to help you run local files (https://github.com/amanzi/amanzi/Docker/run-ats-docker), and have the output written to a local directory.  You can take this script and modify it to your needs, also we plan to improve the flexibility of the script over time.

Here we explain the options used in this script, and how this relates to the Amanzi image we created.  Specifically, to run with a local input file and to have output written locally we have to share a directory from the host system (your computer) and the container system (the running Amanzi image).  The options we use are:

    -v   mount_point_on_host:mount_point_on_container
    -w   sets current working directory on the container
    --rm deletes the container on exit

If we define a few environment variables the use of these options in the _docker run_ command should be fairly intuitive.  Specifically, we define,

    HOST_MNT=`pwd -P`
    CONT_MNT=/home/amanzi_user/work
    CONT_PWD=/home/amanzi_user/work

leads to a command like,
```
docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/ats:ats-1.1-latest ats --xml_file=<XML_INPUT_FILE>
```
To run in parallel with mpirun the command would be,
```
docker run --rm -v $HOST_MNT:$CONT_MNT:delegated -w $CONT_PWD metsi/ats:ats-1.1-latest mpirun -n 4 ats --xml_file=<XML_INPUT_FILE>
```
To use the script to run the a Richards problem, the script encapsulates most of the arguments,

    cd <path-to-ats-demos-repo>/
    <YOUR_PATH_TO_CODES>/amanzi-1.1/Docker/run-ats-docker --xml_file=

And you should see the output of the Amanzi run on your screen.  For more information about the tutorial problems, please refer to the User Guide.





They can be run as an ATS executable (without building Amanzi or TPLs).  **UPDATE THESE INSTRUCTIONS -- Can we run this executable with an xml in the host machine's drive?**

    docker run --rm meets/ats:<BRANCH>-<SHORTHASH> ats --version

Or the docker container's executable can be run in the container itself:
    
    docker run -it --rm metsi/ats:master-latest /bin/bash
    $> ats path_to.xml

Or the docker executable can be used directly in demos and regression tests:

    python regression_tests.py my_config.cfg -e metsi/ats/latest -t my_test