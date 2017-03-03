CA-Alerts has been deployed into a Docker container. Follow these instructions to run the application from the container.

Dependencies:

* A [Github](https://github.com) account
* [Docker](https://www.docker.com) for your appropriate platform

1.  Git clone `VeryLittleGravitas/CDTADPQ` to a local directory.
    
        $ git clone https://github.com/VeryLittleGravitas/CDTADPQ
        $ cd CDTADPQ

2. Create the Docker image

        $ docker build -t ca-alerts .

3. Check that the image exists

        $ docker images

The command should return a list of images and you should see something like:

        REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
        ca-alerts           latest              25442027c068        1 minute ago        469 MB

4. Try running the Docker image

        $ docker run ca-alerts

