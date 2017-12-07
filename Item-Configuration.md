This page explains how the configuration system works and how you can edit any item including game items.
<br>

**Important:**  
If you use color codes in a string or configure an `item:` with a `:` you have to use single quotes: `'&eYour string'`. _If you get a YAML error when you use `/pg reload` do **NOT** press yes when notepad++ asks if you want to reload. This will reset the whole configuration and you will lose everything! Press no, take a backup, fix the error, and try again._
<br><br>

## Required setting:  
Only one setting is required to create a valid item. Pick one of the below: (_Cannot contain both._)  

| Option | Type | Examples | Description |
| :---: | :---: | :---: | :---: |
| item: | String<br>or<br>Integer| Stone<br>Stone:1<br>1:1 | Items are case-insensitive. An item is created from a Material ID or Material Name and optionally a Data value. Material and Data are separated by a colon. |
| head: | Playername<br>or<br>URL | Benz56<br>[URL Example](https://i.imgur.com/KwVSotI.png) | Use either a playername or a head URL. |  
<br>

## Optional settings:  
All of the settings below affect the item visually.  

| Setting | Type | Default | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Example&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :---: | :---: | :---: | :---: | :---: |
| name: | String | none | '&aGrass' | Set the name of the item/head. Supports placeholders from PlaceholderAPI. _%player_name% is supported without PlaceholderAPI._ |
| lore: | List | none | lore:<br>&nbsp;&nbsp;- '&aHi'<br>&nbsp;&nbsp;- '&e%player_name%' | Set the lore of the item/head. Supports placeholders from PlaceholderAPI. _%player_name% is supported without PlaceholderAPI._ |
| glow: | Boolean | false | true | Add enchantment glow to any item. |
| itemFlags: | List | none | - HIDE_ATTRIBUTES | Add itemFlags to your items to hide things like how much damage a sword deals or how much protection a piece of armor provides. |  
<br>

# Other configuration settings below:

### Main Selector Options:
_Uses general item configuration._  
* **header:** Set the main gui header title.  
* **border:** Configure the border of the selector.  
  * **enabled:** Enable/Disable (true/false) the border.  
* **Info:** Selector info item.
  * **enabled:** Enable/Disable (true/false) the border.  
<br>

### Game Item Settings:
_Each game can be configured in their designated file in the GameConfigurations folder._  
* **Enabled:** Enable/Disable (true/false) the game. Hides the game from the selector & /pg list.  
  * This is bypassed with either _OP_ or the _pocketgames.bypass.enabled_ permission.  
* **GameHeader:** Set the gui header of the game. Changing a games header changes the play command along with it!  
  * Play command implementation: /pg play _'header'_.  
<br>

### No Permission Item:
_This item will show whenever a player clicks an item which function they do not have permission for._  
* **ShowTicks:** Set a number of ticks the item will be shown for (20 ticks = 1 second).  
&nbsp;

### Hotbar Settings:
_Items can be disabled by setting enabled: to false._  
* **SoundToggle:** It is possible to configure both states (on/off) of the sound item.  
* **CustomMenu:** If true the Main Menu button will execute a command instead of opening the Main Menu.
* **Command:** Will execute this command if the prior is set to true. Valid placeholder: %player%. _Make sure the command does not open an inventory that saves the inventory._  
&nbsp;

### Countdown Settings:
_Uses general item configuration._  
* **Enabled:** Option to enable or completely disable the countdown.  
* **Numbers:** Set the appearance of the numbers 3, 2, and 1.  
* **Underline:**  
  * **Enabled:** Enable/Disable the underline. If disabled the numbers will move one row down.  
* **Filler:**  
  * **Enabled:** Enable/Disable the filler item. _Fills the remaining space with the configured item._  
&nbsp;

### Game Over Settings:
_Uses general item configuration._  
* **border:** Configure the border of the game over gui.  
* **Result:**  
  * **Lore1:** Displays if a player did not enter the high score.  
  * **Lore2:** Displays if a player did enter the high score.  
_%time%_ and _%points%_ are valid placeholders in the lores.  
&nbsp;

### Highscore Settings:
_Uses general item configuration._  
* **border:** Configure the border of the high score gui.  
* **top:** Configure the name and lore of the top five heads. Placeholders:
  * **%position%:** Can be used in default name and default lore.
  * **%player%:** Can be used in 1, 2, 3, 4, and 5 names and lore.
  * **%score%:** Can be used in 1, 2, 3, 4, and 5 names and lore.