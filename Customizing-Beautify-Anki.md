![](https://github.com/my-Anki/Beautify-Anki/blob/master/screenshots/deckbrowser.png?raw=true)

> The default customization settings are stored in the config file which you can access through: <br>
> Anki's menu bar ➡️ tools ➡️ add-ons choose "Beautify Anki" then > Configuration

***
# 1. Styling

### Deck Browser Backgrounds
There are five images that alternate in the home screen of Anki 
The images are placed in: <br>
`addon folder ➡️ assets` and named <br>
`background.jpg `, `background2.jpg `, `background3.jpg `, `background4.jpg `, `background5.jpg `

you can replace any of them with your favorite images.
### Decks' Icons
![](https://github.com/my-Anki/Beautify-Anki/blob/master/screenshots/icons.png?raw=true)
* The default icon for all the decks is stored in: <br>
`addon folder ➡️ assets ➡️ deck_icons ➡️ default.png`
to change it replace `default.png` with your desired icon [must be a png file]
* To add a custom icon for each Deck add an icon that matches the deck name in the folder <br> `addon folder ➡️ assets ➡️ deck_icons ➡️ `

### Decks' Backgrounds
* The default icon for all the decks is stored in: <br>
`addon folder ➡️ assets ➡️ background.jpg `
to change it replace ` background.jpg` with your desired image [must be a jpg file]
* To add a custom background for each Deck add an image that matches the deck name in the folder <br> `addon folder ➡️ assets ➡️ deck_backgrounds ➡️ `



###  The Colors
![](https://github.com/my-Anki/Beautify-Anki/blob/master/screenshots/stats.PNG?raw=true) <br>
This addon uses [materialize css](https://materializecss.com/) library. So, to change any of the default colors in the config file you'll need to get the color name from [here](https://materializecss.com/color.html) Under the Color Palette section

### The statistics Icons
![](https://github.com/my-Anki/Beautify-Anki/blob/master/screenshots/stats2.PNG?raw=true) <br>
Same as the colors you can pick a different icon from [here](https://materializecss.com/icons.html) and replace it with the default icon


# 2. Other Options
These options are borrowed from ["More Overview Stats 2.1"](https://ankiweb.net/shared/info/738807903)

### Displaying Notes stats instead of cards
If you want the add-on to display the number of notes in a deck, instead of the number of cards
in the config Edit the `note_correction_factors` as follows to add a line that includes the beginning of the deck name (including all superdecks) and the number of different cards in the note type in the deck.<br>
example : <br>
`"note_correction_factors": {
            "Custom": 2 , "English" : 3
          }`

### Date format
to change the date format use any of :<br>
* "us" displays as "%m/%d/%Y", meaning Month/Day/Year, ex: 04/26/1994
* "asia" displays as "%Y/%m/%d", meaning Year/Month/Day, ex: 1994/04/26
* "eu" displays as "%d.%m.%Y", meaning Day.Month.Year, ex: 26.04.1994

For further options take a look at the table [here](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior)
