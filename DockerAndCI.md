# Using Docker containers and the embedded CI

## Docker

Docker images are automatically created for each branch of both Amanzi and ATS, and stored at DockerHub under the group [metsi](https://hub.docker.com/u/metsi)

    
    docker run -it --rm metsi/ats:master-latest /bin/bash