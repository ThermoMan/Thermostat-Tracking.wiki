Right now these are in no particular order.

**Data collection ideas**
* Add concept of "location" - each location may have multiple stats, move outside temp collection to location.
* Support for more than one thermostat at a time.  _Work on this is actively in progress importing concepts from the code fork by [phareous](https://github.com/phareous/3M-50-Thermostat-Tracking)_.

**Data display ideas**
* Add dashboard.
* Add/Edit annotation.

**Information processing ideas**
* Add alarm conditions - things that need to brought to attention (show on dashboard?, email?, SMS?).
* Add email alerts for alarms.  
* Add SMS alerts if your wireless carrier has an email to SMS bridge (most do).
* DB backup (let restore be manual - for now)
* When DB is not available, save information to a local file for loading later.
* Watchdog timer for all cron tasks.  Have them update a touch file and have some other process check the last update of the touch file to make sure it's working.  Alternatively use a DB record with a last update time for the same purpose.  The watchdog process ought to run on a different server and have a cross-check between the two sets of processes.  This might be overkill for a thermostat, but it's a great idea for real data-processing.

**User interface**
* Add web config page so that you don't have to SFTP into your server and manually edit config.php each time - requires some kind of security so random people can't mess with your settings.  _Work on this is actively in progress._

**Misc**
* Finish installer code.
* Today the web page is mostly a technology demonstrator for the data collection, turn it into a real and useful web app. (This is a work-in-progress)
* Write upgrade/migration code to go from old data structure to new data structure. _Work on this is actively in progress._
