# Version history of the software

## 3.0 alpha 1
Not pushed to GitHub yet (perhaps I should call it pre-alpha?) but this version has a more normalized database, locations are their own thing (as is the collection of outside data).  Electric meter reading (via TED 5000) is integrated from my other [project](https://github.com/ThermoMan/TED-5000-Electricity-Tracking) (which is now dead) and charting is migrating from the server side code handled with [pChart](http://www.pchart.net/) to a [client side drawing library](https://www.amcharts.com/).  Here's a sneak peek of it.

![](https://lh3.googleusercontent.com/-2YVLWW5WIyM/WznU-ESQR0I/AAAAAAAAAEM/8r66SWZt68oH-bPsDPr9DVjvp-jowMfuwCL0BGAs/w530-d-h291-n-rw/NewCharting.jpg)

## 2.1
As part of the push to version 3.0 (which should have intentional support for multiple thermostats instead of the accidental support which now exists and also support multiple users) [unlstorm](https://github.com/unlstorm) split the set points out into their own table.  This move will stop the temperature history table fro growing absurdly large as more users, thermostats, and history accumulate.  This does create a small DB incompatibility with older code.

## 2.0
With a push from [phareous](https://github.com/phareous) I added multiple thermostats and changed the internal SQL to use prepared statements.  I also really tweaked the charts to a more people friendly presentation of the data.  The tabs were converted from a JavaScript implementation to a pure CSS3 implementation (which is separately downloadable to add to your own projects [here](https://github.com/ThermoMan/Tabbed-Interface-CSS-Only))

## 1.0
This is a slightly cleaned up copy of what runs at home.  It still needs some features in order to be useful to less technical folks, but in general I think it will only appeal to the at least slightly geeky amongst us.

###To Do
1. Install script (I'm thinking of the installer for phpBB as a model, one nice install.php that sets up everything)
1. Maintenance tools.  Something that is structurally aware of the tables and can clean up old data if you think your archives are too long.  Should also be able to fix broken indexes etc.
1. Access control.  Depending on where you install this, it might have a public face.  Certainly any admin functions should be behind a password, and depending on how you feel about privacy you might want some or all data to be private.  Perhaps only let month old data be visible publicly.
1. Now that it's been released into the wild, adding other thermostat models (It mostly ought to already work with the other [Radio Thermostat](http://www.radiothermostat.com/) branded units, but I don't own them so cannot test) and operating platforms would make this more useful to a wider audience.  That is beyond the scope of what I'll (ThermoMan) attempt.


Look here for a more detailed [Road Map](https://github.com/ThermoMan/3M-50-Thermostat-Tracking/wiki/Road-Map)

###Where this came from.
I own an [HP EX495](http://h10025.www1.hp.com/ewfrf/wc/product?cc=us&lc=en&dlc=en&product=3969718) on which I added [xampp](http://www.apachefriends.org/en/xampp-windows.html).  In November of 2011 I wrote a small piece of code to start pulling temperature history off my thermostat.  The database grew "organically" (polite words for hacked together without prior planning based on whims) and bits of code are left over from old charting packages.  Hopefully from version "1.0" it will become cleaner and leaner.