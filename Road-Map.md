Right now these are in no particular order.

**Data collection ideas**
* Add concept of "location" - each location may have multiple stats, move outside temp collection to location.
* Support for more than one thermostat at a time.

**Data display ideas**
* Add dashboard.

**Information processing ideas**
* Add alarm conditions - things that need to brought to attention (show on dashboard?, email?, SMS?).
* Add email alerts for alarms.  
* Add SMS alerts if your wireless carrier has an email to SMS bridge (most do).
* DB backup (let restore be manual - for now)
* When DB is not available, save information to a local file for loading later.

**User interface**
* Add web config page so that you don't have to SFTP into your server and manually edit config.php each time - requires some kind of security so random people can't mess with your settings.

**Misc**
* Finish installer code.
* Today the web page is mostly a technology demonstrator for the data collection, turn it into a real and useful web app. (This is a work-in-progress)
