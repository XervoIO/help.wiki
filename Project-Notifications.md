Knowing what your application is up to is essential to keeping it working properly. Modulus is dedicated to making sure you know everything you need to know in this regard. This is why we offer a suite of notifications to help you stay connected with any changes to the state of your application.

Setting up notifications for your application is done on the notifications tab in your project dashboard.



# SUPPORTED EVENTS (TYPE)

Each notification can listen for a specific event, or any event that changes an application's status. Each event type is outlined in the table below.

| Type    | Description                       |            
|:-------:|:---------------------------------:|
| crash   |	Fires when Modulus detects an application crash. For applications that are in a constantly crashing  |
| state, this event will only fire once every 24 hours.    |
| start	  | The application has been manually started.     |
| stop    |	The application has been manually stopped. |
| restart |	The application has been manually restarted. This will not fire unless the actual restart action is taken, not when a application is stopped then started.  |
| deploy  |	A new version has been deployed.           |
| scale   |	The application has been scaled to a different number of servos.  |

### WEBHOOKS

Webhooks provide a way for an external application to be notified when your application status changes. For more information check out the webhooks article.

### EMAILS

Just put in an email address and select what event you would like to listen for. An email will be sent to the address provided whenever that event is detected. Emails for crash events will provide a tail of the application logs as well, to help debug the issue.

### PUSH NOTIFICATIONS

If you are using the Modulus mobile app you can receive push notifications for your project changes. Check out the push notification documentation for more information.

### SMS

Just put in a phone number and select what event you would like to listen for. Phone numbers should be formatted as +[country code][area code][number] with no extra characters such as dashes (-) or periods (.). If a preceding "+" is not provided, no country code is assumed and the country code of "+1" is used when sending text messages.
