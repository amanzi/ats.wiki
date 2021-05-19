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

To use the accompanying python scripts with the tests and demos you need the ATS source code. There are a number of ways to get the source code (probably need a page on the options or is it in the user guide).  

#### Getting the ATS demos 



#### Getting the ATS source code with Git

Let's assume you want to get the ATS 1.1 release using git,

    cd <YOUR_PATH_TO_CODES>
    git clone https://github.com/amanzi/amanzi amanzi-1.1
    cd amanzi-1.1
    git checkout amanzi-1.1
    git submodule update --init --recursive

This will clone the amanzi repository, checkout the release branch (amanzi-1.1), then from there update the submodule for ATS (also putting you on the ats-1.1 branch).

#### Set the ATS_SRC_DIR environment variable

Now that you have the source, you need to set the ATS_SRC_DIR so the python scripts can find a few custom modules.  For bash you would enter 

    export ATS_SRC_DIR=<YOUR_PATH_TO_CODES>/amanzi-1.1/src/physics/ats



They can be run as an ATS executable (without building Amanzi or TPLs).  **UPDATE THESE INSTRUCTIONS -- Can we run this executable with an xml in the host machine's drive?**

    docker run --rm meets/ats:<BRANCH>-<SHORTHASH> ats --version

Or the docker container's executable can be run in the container itself:
    
    docker run -it --rm metsi/ats:master-latest /bin/bash
    $> ats path_to.xml

Or the docker executable can be used directly in demos and regression tests:

    python regression_tests.py my_config.cfg -e metsi/ats/latest -t my_test