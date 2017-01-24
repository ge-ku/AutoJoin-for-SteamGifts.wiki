I know myself, and when there's too much to read, it's TL;DR. I'll try to keep this as short as possible.

### What does a chrome extension look like?

It's a folder with code and other stuff inside.

### How do I setup my workspace to make extensions?

Go to chrome://extensions and enable developer mode. Drag and drop your extension folder in this tab to load it.

### How does chrome recognize an extension?

Every extension has file named manifest.json in its root folder. For short, it holds:
* The extension ID (called key)
* The extension's name, description, and icons
* The extension's permissions
* The extension's settings page
* The pages on which the extension activates

Official doc:
[Manifest](https://developer.chrome.com/extensions/manifest)

### What languages are used, and what are the differencces with "classic" js?

Extensions use JavaScript, which allows the use of jquery.js. When you're visiting a page that "triggers" the extension, the associated resources defined in the manifest will be injected on the page. See the content_scripts on the manifest, or [read this](https://developer.chrome.com/extensions/content_scripts).

### How do you store settings within the extension?

chrome.storage.sync.set and chrome.storage.sync.get are here to help us with that. They kindof work like .ini files. Settings are stored with a key and a value. Values can be stored with different variable types.

### Is that everything?

Yes. Thats's it, easy enough, eh 👍 

[Next Chapter](https://github.com/ge-ku/AutoJoin-for-SteamGifts/wiki/%5BEN%5D-Background-and-foreground-joining)