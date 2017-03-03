CA-Alerts has been deployed into a Docker container. Follow these instructions to run the application from the container.

Dependencies:

* A [Github](https://github.com) account
* [Docker](https://www.docker.com) for your appropriate platform
* A funded and appropriately configured [Twilio](https://www.twilio.com) account to support sending SMS messages
* A funded and appropriately configured [Mailgun](https://www.mailgun.com) account to support sending emails

1.  Git clone `VeryLittleGravitas/CDTADPQ` to a local directory:
    
        $ git clone https://github.com/VeryLittleGravitas/CDTADPQ
        $ cd CDTADPQ

2. Create a Docker image:

        $ docker build -t ca-alerts .

3. Check that the image exists:

        $ docker images

4. The command should return something like this:

        REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE  
        ca-alerts           latest              25442027c068        1 minute ago        469 MB

5. Rename the `docker-env-vars` file in the root of the repo to `env-vars` and edit its values.

This file supplies the environment variables for:

* configuring PostgreSQL database
* accessing the Twilio SMS account
* accessing the Mailgun email account
* setting the admin username
* setting the admin password
* setting the geofence radius for publishing automatic emergency alerts


        FLASK_SECRET_KEY={Secret string you choose}
        DATABASE_URL={PostgreSQL database connection string}
        TWILIO_NUMBER={Twilio phone number}
        TWILIO_ACCOUNT={Twilio account ID}
        TWILIO_SID={Twilio API SID}
        TWILIO_SECRET={Twilio API secret}
        MAILGUN_API_KEY={Mailgun API key}
        MAILGUN_DOMAIN={Mailgun account domain}
        MAILGUN_SENDER={Mailgun sender email address}
        ADMIN_USERNAME={Admin username you choose}
        ADMIN_PASSWORD={Admin password you choose}
        RADIUS_MILES={Radius in miles for alerts}

6. Run the Docker image:

        $ docker run --env-file env-vars ca-alerts honcho start