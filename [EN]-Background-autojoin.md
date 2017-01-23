### backgroundpage.js breakdown

I consider myself as a very "procedural" programmer, and at first, I was very concerned not to see the `main()` of this page. It all begins by the end of the file where there is the comment "Funtion declarations over".

### chrome.alarms.onAlarm.addListener

We create chrome alarms to call all these functions. Everytime the alarm "routine" is fired, the code inside the function block will be executed.

In this block, two things will occur:
* A new alarm is created and will be fired in 30 minutes
* checkVersionAndFormat() is called.

### In short, a single function is called every 30 minutes?

Exactly. This function will call another one, that will call another one, that will call another one, etc.

### Tchoo tchoo here comes the train

1. **checkVersionAndFormat()** Self Explanatory. Checks version and makes sure to load default settings if something goes wrong.
2. **loadsettings()** Stores all the settings in an object called settings
3. **settingsloaded()** Fortunately, this functions has comments. It mainly loads pages and checks for won gifts.
4. **scanpage(wholeHTMLPage)** All giveaways that must be entered are pushed in an array called "arr"
5. **pagesloaded()** This function is called once all pages have been parsed. This sends the requests to steamgifts

That's about it, we hope this page helped you identify the part you're looking for :)