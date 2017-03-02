# Sprint 1 / Week 1

## Rough workflow exploration sketch by @phae.

![Rough workflow sketch](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week1/rough_workflow.jpg)

### CA Resident flow - notes from @danhon

Signup - what are the minimum field required for signup? Email or phone? Single field? Enter your email address or phone number? 

Do we need the signup flow to include confirmation?
Yes - otherwise people will sign random other people up. 
Signup flow needs to include a confirmation step:

1. User receives confirm email or text
2. User does one click reply or text to confirm

We also probably need to account for sending a standard "messaging and data rates apply" message? 

Complete profile notes:

1. Address (Physical address? How much detail do we need? Just a zipcode?)
2. Email address / required (or cell)
3. Cell phone / required (or email)
4. Notification rate options (once a day?)
5. Notification types (is this push/text/email etc?) 

### CA Alerts admin - notes from @danhon 

1. Authenticate

View now / later data: *select*.
I think this means (based on our Slack discussion) an admin user taking a look at *current* and *predicted* data (which we'll have a better idea of when we're able to explore the data that we're using) and then to select a data source upon which to base an alert. 

Thinking aloud about user needs of admin:

 - their job is to make sure that people in (imminent?) danger are warned in the interests of safety and public health
 - so this isn't (just?) a messaging app
 - given the data involved, the user needs to judge risk etc to decide who to send messages to
 - frequent messages will be ignored by end-users if they're not relevant or helpful 
 - when we display the data source data, we should map it against population centers to help the admin user judge risk/danger of a particular emergency. Heatmap of population? 

Write alert copy / create alert
Thoughts on alert requirements:
 - alert needs to fit within 1 SMS? Or more? Dialog should help user be aware of copy requirements. 
 - do we have any alert boilerplate requirements (e.g. STOP to stop receiving etc) 
 - do we allow one-click send, or, before sending, confirm:

a) this is the copy of what you're sending (preview)
b) it's an alert of type {fire, whatever alert types we have}
c) it will be sent to y many number people 

***

Actions: @phae is going to do rough UI sketches based on the above feedback.

*** 

### Rough landing sketch

![Rough landing sketch](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week1/landing_sketch.jpg)

- Making sure that the landing page is something actually useful, so it's easier for visitors to know what the site does.

![Rough landing sketch](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week1/signup_sketch.jpg)

- Workflow sketch for sign up.  Shows that signup is a multi-step process, as requested by @danhon, with a confirmation required to prevent abuse. Also save setting up the options for what to receive alerts on until the profile is authenticated. This last step then doubles as a profile page and a place to edit address / sms / email options.

### Notes and resources on branding / design for trust

![CA.gov mobile header with storm warning](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week1/ca-dot-gov-mobile-header.png)

- CA.gov mobile header with storm warning. Use for reference branding and colors for trust. Safari Responsive Design mode set to iPhone SE 320 x 568. 
- Storm warning header banner is white text on #F0722B background.

![CA.gov mobile view of storm warning section on homepage](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week1/ca-dot-gov-storm-warning.png)

- CA.gov mobile view of homepage storm warning. Use for reference branding and colors for trust. Safari Responsive Design mode set to iPhone SE 320 x 568. 
- Text is white on #CD4130 background.

# Sprint 2 / Week 2

@phae: This week, we're looking at implementing some of the designs decided on and discussed in week one, with the hopes of user testing them at the end of the week.  

Here's a simple sketch to show how I see the basic paths through the application working:
![Sketch of user paths](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week2/basic-paths.jpg)

And here is how the layouts look with the GSA Pattern Library applied.  I've spotted a couple of problems with the pattern library (particularly in the header layout).
![Screenshot of homepage using pattern library](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week2/screenshots/homepage.png)

![Screenshot of registration page using pattern library](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week2/screenshots/register.png)

# Sprint 3 / Week 3

We've done some thinking about notifications and the different types that might be involved. Currently, we support:

## Emergency notifications

### 1. Automatic Fire Emergency Notifications

The flow for Automatic Fire Emergency Notifications is: 

1. Every hour, the application requests the latest fire data 
2. The lat/long of a fire is mapped to a zipcode (the Fire Zipcode)
3. We look for users within 50 miles of the zipcode of a fire
4. We automatically send an emergency notification to all users whose location is within 50 miles of the Fire Zipcode

**Of note, these notifications are:**

* classed as **Emergency** notifications
* sent **automatically** without human intervention or requiring a human to publish them
* **geofenced**, i.e. not broadcast, only sent to some users, not all users 
 
### 2. Admin Published Fire Emergency Notifications

The flow for Admin Published Fire Emergency Notifications is:

1. Every hour, the application requests the latest fire data
2. The lat/long of a fire is mapped to a zipcode (the Fire Zipcode)
3. The admin logs in to the admin page
4. A list of current fires is displayed on the admin page. For each fire, a name and a lat/long is displayed, e.g. "PARKER HOLLOW #1 fire near 38.44, -83.14"
5. A link is displayed with each current fire to "Tell people"
6. Clicking "Tell people" leads to the message send interface with pre-existing notification copy.
7. If needed, the admin can edit the notification copy. 
8. When the admin presses "Send Alerts" the alert will be sent to users within 50 miles of the Fire Zipcode

**Of note, these notifications are:**

* classed as **Emergency** notifications
* sent **manually** 
* **geofenced**, i.e. not broadcast, only sent to some users, not all users 

### 3. Admin Published Emergency Notifications

The flow for Admin Published Emergency Notifications is:

1. The admin logs in to the admin page
2. Relevant data about emergencies in California or that could affect California are displayed as a list or on a map
3. The admin can write copy for an emergency notification
4. The admin can select alert type as "emergency"
4. By pressing "Send alerts" an emergency alert is sent to all users 

**Of note, these notifications are:**

* classed as **Emergency** notifications
* sent **manually** 
* **broadcast** - they are sent to all users regardless of location

## Admin Published Non-Emergency Notifications

The flow for Admin Published Emergency Notifications is:

1. The admin logs in to the admin page
2. Relevant data about emergencies in California or that could affect California are displayed as a list or on a map
3. The admin can write copy for a notification
4. The admin can select alert type as "non-emergency" 
4. By pressing "Send alerts" a non-emergency alert is sent to all users who have opted-in to receive non-emergency alerts

![Screenshot of admin dashboard work in progress](https://github.com/VeryLittleGravitas/CDTADPQ/blob/master/documentation/week3/admindash.png)

**Of note, these notifications are:**

* classed as **Non-Emergency** notifications
* sent **manually** 
* **broadcast** - they are sent to all users who have opted-in to receive Non-Emergency alerts, regardless of location

