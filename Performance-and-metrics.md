We spent some time thinking about applicable performance and metrics for a California State emergency alert system. During the prototype phase we have added implemented Google Analytics tracking to support user research. 

Our considerations for performance and metrics for further development include:

## Public user metrics
* Registration signup, conversion and bounce rates should be measured
* Registered users per day 
* Effectiveness of communications plans to drive registration 
* Track user preference for notification method (e.g. email, notification,  over time to identify emerging behaviors that can be supported subsequent sprints
* Customer satisfaction and Net Promoter Score to understand the value and performance provided to public users 
* Track device type over time to identify emerging platforms that might better meet user needs over time
* Number of bugs or issues filed by public users
* Geographical location of registered users - is there a 'donut hole' - or geographical areas where there are statistically significant lack of users
* Track opt-in for non-emergency over time (need to understand admin user need better to have a point of view on whether trending up or down is good)
* Account close rate over time (lower is better)

### App metrics for when an iteration with push notification is delivered
* Downloads over time
* Customer reviews
* There is questionable benefit for metrics such as daily or monthly active users given that this is a passive service 

## Platform and notification performance and metrics
* Notification bounce rate, if applicable due to notification method (lower is better)
* Open rates where notification methods support such reporting (open is better)
* For open rates, time-to-open for notification, where such data is supported by notification method (lower is better)
* Throughput of messages sent (ie SMS notifications sent per second, push notifications sent per second)
* Web application uptime (higher is better)
* Failure rate to refresh data sources (lower is better)

## Admin user metrics
* Timeliness of emergency publication: track the time it takes admins to evaluate and make a decision as to whether an emergency alert is required
* Opt-out of non-emergency alerts within a 24 hour window of a non-emergency alert being sent which helps indicate what public users are expecting to receive/what their needs are
* Helpdesk and support queries over time 
* Closure of account within a 24 hour window of an emergency notification being published as this is a signal that the alerts are not useful to the public 