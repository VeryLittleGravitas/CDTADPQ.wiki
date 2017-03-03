CA Alerts [configuration is stored in environment variables](https://12factor.net/config). The application is run by Honcho, [a command-line application which helps you manage and run Procfile-based applications](https://honcho.readthedocs.io/en/latest/). Prepare [an environment file for Honcho in `env-vars`](https://honcho.readthedocs.io/en/latest/using_procfiles.html#environment-files) with these configuration details:

```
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
```

Settings
--------

- `FLASK_SECRET_KEY` is used to sign session variables to ensure that they cannot be tampered with by a user
- `DATABASE_URL` is a Postgres connection string, and will look something like `postgres://{username}:{password}@{hostname}/{database}`
- Configuration [for the Twilio text messaging service](https://www.twilio.com):
    - `TWILIO_NUMBER` is a phone number [configured in Twilio](https://www.twilio.com/console/phone-numbers), and will look like `+14155551212`
    - `TWILIO_ACCOUNT` is an account numbers [issued by Twilio](https://www.twilio.com/console/account/settings), and will look like `ACXXXXXXXXXXXX`
    - `TWILIO_SID` is an API key identifier [issued by Twilio](https://www.twilio.com/console/dev-tools/api-keys), and will look like `SKXXXXXXXXXXXX`
    - `TWILIO_SECRET` is an API key secret [issued by Twilio](https://www.twilio.com/console/dev-tools/api-keys)
- Configuration [for the Mailgun email sending service](https://mailgun.com):
    - `MAILGUN_DOMAIN` is a domain [configured in Mailgun](https://app.mailgun.com/app/domains)
    - `MAILGUN_API_KEY` is an API key issued by Mailgun
    - `MAILGUN_SENDER` is an email address that sends confirmation and alert emails
- Configuration for accessing the admin view:
    - `ADMIN_USERNAME` is an admin username you choose
    - `ADMIN_PASSWORD` is an admin password you choose
- Other configuration:
    - `RADIUS_MILES` is an integer value, and represents the distance in miles for an alert trigger
