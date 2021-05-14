# Using Docker containers and the embedded CI

## Docker

Docker images are automatically created for each branch of both Amanzi and ATS, and stored at DockerHub under the group [metsi](https://hub.docker.com/u/metsi).  

They can be run as an ATS executable (without building Amanzi or TPLs).  **UPDATE THESE INSTRUCTIONS -- Can we run this executable with an xml in the host machine's drive?**

    docker run --rm meets/ats:<BRANCH>-<SHORTHASH> ats --version

Or the docker container's executable can be run in the container itself:
    
    docker run -it --rm metsi/ats:master-latest /bin/bash
    $> ats path_to.xml

Or the docker executable can be used directly in demos and regression tests:

    python regression_tests.py my_config.cfg -e metsi/ats/latest -t my_test