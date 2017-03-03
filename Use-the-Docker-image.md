CA-Alerts has been deployed into a Docker container. Follow these instructions to run the application from the container.

Dependencies:

* A [Github](https://github.com) account
* [Docker](https://www.docker.com) for your appropriate platform

1.  Git clone `VeryLittleGravitas/CDTADPQ` to a local directory.
    
        $ git clone https://github.com/VeryLittleGravitas/CDTADPQ
        $ cd CDTADPQ

2. Create the Docker image

        $ docker build -t ca-alerts .

3. Do something else so that they image can run