Right now these are in no particular order.

**External user ideas**
* Port for low power data collection and web presentation on DD-WRT/ASUS WRT firmware router like this [example](http://arouter.blogspot.com/2011/07/lighttpd-and-php-on-dd-wrt-possibly.html) This may simply be a validation that it works as intended with no modification.
* Port for low power data collection and web presentation such as a [Synology NAS](http://www.synology.com/us/products/DS211j/index.php)
* Add interface so that the application can Tweet, Facebook, or post to other tmi social media the daily temperatures or new high/low records for indoor and outdoor temperatures.

**Data collection ideas**
* Move outside temp collection to location which will require adding the concept of "location" - each location may have multiple stats.
* Add support for [Nest](https://developer.nest.com/documentation/api-reference) [API](http://www.wiredprairie.us/blog/index.php/archives/1442)  (A friend of a friend has a Nest but liked my charts better - Sweet!)

**Data display ideas**
* Convert from PHP charting library to JavaScript library.  This will push the workload from the server to the client. (Here is a library I am considering using: http://www.flotcharts.org/flot/examples/axes-multiple/index.html)

**Information processing ideas**
* Add alarm conditions - things that need to brought to attention (show on dashboard?, email?, SMS?).
* Add email alerts for alarms.  
* Add SMS alerts if your wireless carrier has an email to SMS bridge (most do).
* DB backup (let restore be manual - for now)
* Watchdog timer for all cron tasks.  Have them update a touch file and have some other process check the last update of the touch file to make sure it's working.  Alternatively use a DB record with a last update time for the same purpose.  The watchdog process ought to run on a different server and have a cross-check between the two sets of processes.  This might be overkill for a thermostat, but it's a great idea for real data-processing.
* Add sqlite support (requires abstraction layer between DB API and functional code - opening the door for support of many DB types).  Investigate how phpBB implements multiple DB support for ideas on how to do it here.

**User interface**
* Add web config page so that you don't have to SFTP into your server and manually edit config.php each time - requires some kind of security so random people can't mess with your settings.  _Work on this is passively in progress._

**Misc**
* Finish installer code.

**Completed features**
* Support for more than one thermostat at a time.  (Used concepts from the code fork by [phareous](https://github.com/phareous/3M-50-Thermostat-Tracking). )
* upgrade/migration code to go from v1 data structure to v2 data structure. You do need to know what you're doing in SQL to use this.
* Thermostat API can experience "transient errors" resulting in a '-1' reported back through the API to the calling routine.  Can work around this by performing a retry when -1 is seen from the thermostat.  ([Waiting on more reporting to determine the frequency of occurrence.](https://github.com/ThermoMan/3M-50-Thermostat-Tracking/issues/2))
* The Weather Underground API can experience transient errors resulting in a default value of '-999' reported back to the database.  Can work around this when bad data is seen from the API.  Also change the -999 to a NULL which does not interfere with the auto scaling in the chart package.
* Add dashboard.

**Rejected features**
* When DB is not available, save information to a local file for loading later.  Rejected because if the DB is unavailable, there is no contact with the thermostat because you don't know where it is or that it even exists.
* Change the background color on fields that are remembered via cookie so that a glance lets you know.  Rejected because browsers defer to the OS for the appearance of most of the input mechanisms.  Using custom input methods would work, but that is a whole other project and beyond the scope of this software.
* Add/Edit annotation. Rejected because I forgot what this meant.  I should have used a better description when I added it to the list.
