The settings.yml file contains all of the GUI configurable options.  
This page explains what all of the different options changes and supports.  
All of the possible configuration methods have been used at least once in the default settings.yml file. Use that as a reference at any given time.  
&nbsp;

### General Item Configuration:
_Guide on how to configure items in general. Some configuration sections have unique options like **showticks**, **filler**, and **placeholders**. Those options will be explained in the proper sections_.
* **Name:** Set the name of the item. Supports colors and formatting.  
* **Lore:** Supports unlimited lines, color codes, and formatting. ( [ ] = no lore )  
* **Glow:** Enable/disable (true/false) enchant glow on any item.  
* **Item:** Set the material/item. Supported material values: '_35_', '_WOOL_', '_35:11_', '_WOOL:11_'.  
  * Material names: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html  
* **Amount:** Set the amount of the item shown.
* **Slot:** Set the slot in which the item should appear.
* **Slots:** Set the slots in which the specific item should appear. _Mainly borders have this option._  
* **ItemFlag:** Set the item flag of the item. _(Do not add ItemFlags to items that do not need them)_  
  * ItemFlags: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html  
&nbsp;

### Main Selector Options:
_Uses general item configuration._  
* **header:** Set the main gui header title.  
* **border:** Configure the border of the selector.  
  * **enabled:** Enable/Disable (true/false) the border.  
* **Info:** Selector info item. See _General item configuration._  
&nbsp;

### Game Item Settings:
_Each game item is configured using general item configuration + a few extra options._  
* **Enabled:** Enable/Disable (true/false) the game. Hides the game from the selector & /pg list.  
  * This is bypassed with either _OP_ or the _pocketgames.bypass.enabled_ permission.  
* **Header:** Set the gui header of the game. Changing a games header changes the play command along with it!  
  * Play command implementation: /pg play _'header'_.  
&nbsp;

### No Permission Item:
_This item will show whenever a player clicks an item which function they do not have permission for._  
* **ShowTicks:** Set a number of ticks the item will be shown for (20 ticks = 1 second).  
&nbsp;

### Hotbar Settings:
_Uses general item configuration._  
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