Assuming the code works as intended in Firefox (what I'm choosing to call the target platform) it's a secondary and extra effort to make it look right in other browsers.  Mostly it is because of the varying degrees of CSS support.


Some issues need a screenshot to help explain them - after all a picture is worth a thousand words.


![Two CSS issues in Chrome](http://www.theinscrutable.us/i_made_this/thermo0/screenshots/tab_space_chrome.png)
Since the application was designed with Firefox in mind, the spacing issues are considered to be in Chrome.  The vertical spacing between the tabs and the body of the content really should not happen (perhaps caused by different interpretations of "em" and could be fixed by switching to "px"?)
The horizontal spacing issues are caused because Chrome has an added feature with a drop down indicator showing a calendar selection tool.  They also recently (a couple versions back) added the up/down one click editing tools which take up even more horizontal space.  There is no real way around this - and once Firefox fully supports HTML5 they tool will add a similar device for editing dates.




![IE gets it's own screen](http://www.theinscrutable.us/i_made_this/thermo0/screenshots/daily_iexplore_9_bad_css.png)
IE 9 renders it so badly that it gets it's own screenshot.  There is no support for CSS3 in IE 9 I guess?  It is beyond the scope of the project to make the application development look good in IE.  Use a real browser folks...  (Update: In IE 11 it is certainly a better looking thing!)