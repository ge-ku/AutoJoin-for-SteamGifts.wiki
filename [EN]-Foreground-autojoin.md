It starts with autoentry.js. Everything tin this file is pretty self explanatory. The code entry point is $(document).ready near the beginning of the page.

### Autojoin button and cog icon

`$('<div id="info"></div>').prependTo('.featured__summary');

	$('<div id="buttonsAJ"><button id="btnSettings"><i class="fa fa-cog fa-4x fa-inverse"></i></button></div>').prependTo('.featured__summary');

	$('<input type="button" value="AutoJoin" id="btnAutoJoin">')

		.prependTo('#buttonsAJ')

		.click(function(){

				$('#btnAutoJoin').prop("disabled", true);

				if (settings.LoadFive && pagesLoaded < 5){

					$('#btnAutoJoin').val("Loading Pages..");

				}	


		});`

This part is in the middle of the file.

### Join buttons next to giveaways

Ctrl+F `value="Join"` will take you to this part.

### Settings overlay

Now this is THE interesting part of the extension to my eyes. The HTML of the overlay is stored in settings.html, and the CSS in general.css. 
These files are used twice:
* On steamgifts.com, settings.html is appended at the end of the page, but is hidden.
* On the chrome options. Right click on the extension's icon and click options to get there.

Settings are loaded via the loadsettings function, that can be found in settings.js. This file also holds all the functions relative to saving and loading the settings in the overlay div.

### Autojoin function

Ctrl+F `fireautojoin`