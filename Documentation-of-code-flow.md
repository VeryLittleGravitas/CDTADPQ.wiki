CA Alerts is a Python 3 web application built using the Flask micro web framework. The web application front-end is implemented using the U.S. Web Design Standards pattern library with no alterations or custom CSS.  

When the user opens the CA Alerts home page, they can:

* register for alerts
* sign in 
* sign in as an administrator

The application's web [__init__.py](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/CDTADPQ/web/__init__.py) file defines the addresses/routes and HTTP methods through which the application delivers functionality. Application routes are rendered in HTML for users using the Jinja templating engine built into the Flask framework. The application uses the Python module [Psycop](http://initd.org/psycopg/) to connect to the application Postgres database for data storage and retrieval.

Following the modern software engineering practice of separation of concerns, application functionality relating to the following areas is imported through Python modules stored in the application's data directory: 

* user management (returning user information from the application database, verifying user SMS identity via Twilio APIs, verifying user email address via Mailgun APIs, managing user profile information and so on) 
* zipcodes (returning a zipcode for a given latitude and longitude)
* wildfire data parsing (storing wildfire information in the application database, returning a list of current fires, returning data about an individual fire) 
* notification (setting up third party API credentials, returning a list of geofenced users to notify, sending notifications via supported third party APIs)  






This system consists of two parts. The first is a Node.js webapp written with Express. The second is an Android app written primarily in Java. When a user opens the webapp, they are presented with a splash screen and asked to either login or sign up. When they do, their data is pulled or pushed from a locally running MongoDB database, using Mongoose. The user is then presented with a dashboard screen, which differs depending on whether they are an admin or a user. As an admin, visualization data is presented to them using the d3 javascript library. They are also able to select which data will be sent and to the users via socket connections. Users are able to select their preferences and alter their profiles, both of which are saved in the local database.

When a user opens the Android app, they are similarly presented with a login splash screen. This portion of the app pulls from the webapp database. At the main dashboard screen, the user is able to view data sent by the webapp and alter their profiles. This data is also sent via socket connections. When users receive notifications, they will see them via sockets and push for the app, email with Nodemailer, and sms with twilio.
