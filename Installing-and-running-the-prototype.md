Dependencies:

* A [Github](https://github.com) account
* A computer running macOS 10.12.0 or later 
* Xcode 8 or later (for Xcode Command Line Tools)
* Python 3 and Virtualenv (we recommend using [homebrew](https://brew.sh) to install and manage these packages)
* PostgreSQL 9.5 or later (we recommend using [Postgres.app](http://postgresapp.com/))



Before you start, you’ll need Python 3 and Postgres on your local system.
First, [install Python 3 and Virtualenv](https://github.com/codeforamerica/howto/blob/master/Python-Virtualenv.md).
Then, [install Postgres](https://github.com/codeforamerica/howto/blob/master/PostgreSQL.md).
Now follow these steps in your bash terminal:

1.  Git clone `VeryLittleGravitas/CDTADPQ` to a local directory.
    
        $ git clone https://github.com/VeryLittleGravitas/CDTADPQ
        $ cd CDTADPQ

2.  Prepare a [Python virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/). 
    
        $ virtualenv --python `which python3` venv-CDTADPQ
        $ source venv-CDTADPQ/bin/activate

3.  Python dependencies are listed in [the requirements file](https://pip.readthedocs.io/en/1.1/requirements.html).
    Install them with Pip.
    
        $ pip install -r requirements.txt

4.  Create a new Postgres database. With [Postgres.app 9.5 for Mac OS X](http://postgresapp.com/),
    the steps below should work:
    
        $ "/Applications/Postgres.app/Contents/Versions/9.5/bin/psql" -c 'create database test_adpq'  
        $ DATABASE_URL=postgres://localhost/test_adpq python -m CDTADPQ.data.recreate

5.  To send SMS, [create a Twilio account](https://www.twilio.com).
    Set up [a phone number capable of sending text messages](https://www.twilio.com/console/phone-numbers/incoming)
    and [create an API key](https://www.twilio.com/console/dev-tools/api-keys).

6.  Prepare [an environment file for Honcho](https://honcho.readthedocs.io/en/latest/using_procfiles.html#environment-files)
    with configuration details above. Create a file called `env-vars` with this content:

        DATABASE_URL=postgres://localhost/test_adpq
        FLASK_SECRET_KEY={Make something up}
        TWILIO_NUMBER={Twilio Phone Number}
        TWILIO_ACCOUNT={Twilio Account String}
        TWILIO_SID={Twilio SID String}
        TWILIO_SECRET={Twilio Secret}

7.  Run the application unit tests to ensure everything is installed correctly.
    
        honcho -e env-vars run ./test.py

8.  Run the application.
    
        honcho -e env-vars start