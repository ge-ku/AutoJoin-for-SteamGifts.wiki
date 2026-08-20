## backgroundpage.js breakdown

### chrome.alarms.onAlarm.addListener

We create chrome alarms to call all these functions. Everytime the alarm "routine" is fired, the code inside the function block will be executed.

In this block, two things will occur:
* A new alarm is created and will be fired in 30 minutes
* checkVersionAndFormat() is called.

### In short, a single function is called every 30 minutes?

Exactly. This function will call another one, that will call another one, that will call another one, etc.

### Function signatures

1. **checkVersionAndFormat()** Self Explanatory. Checks version and makes sure to load default settings if something goes wrong.
2. **loadsettings()** Stores all the settings in an object called settings
3. **settingsloaded()** This function is well commented. It mainly loads pages and checks for won gifts.
4. **scanpage(wholeHTMLPage)** All giveaways that must be entered are pushed in an array called "arr"
5. **pagesloaded()** This function is called once all pages have been parsed. This sends the requests to steamgifts
