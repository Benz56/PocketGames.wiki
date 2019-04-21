**PocketGames** has a lot of customizable options and settings.  
Consequently, it is only logical that there are a reasonable amount of commands and a lot of permissions for you to tinker with. This page provides an in-depth guide on each command and its permission. Furthermore, an explanation of the non-command related permissions.  
<br>

### Commands:
All commands have hover and click events in-game. (`/pg help`)  
`pocketgames.commands` permission is needed to use any of the following commands!  

`<>` = required, `[]` = optional.  

| Command | Permission | Description | Type |
| :---: | :---: | :---: | :---: |
| `/pocketgames`, `/pocket`<br>`pocketg`, `pgames`, `pg`| `pocketgames.commands.menu` | Opens the game menu. | Player |
| `/pg help` | `pocketgames.commands.help` | Displays the pocketgames help page. | Player &<br>Console |
| `/pg menu [player]` | `pocketgames.commands.menu` | Opens the game menu. | Player &<br>Console |
| `/pg multiplayer [player]` | `pocketgames.commands.multiplayer` | Opens the multiplayer<br>game menu. | Player &<br>Console |
| `/pg spectate [player]` | `pocketgames.spectate` | Opens the spectate menu. | Player &<br>Console |
| `/pg play <game> [player]` | `pocketgames.game._gameID_` | Starts the specified game.<br>Scroll down for all gameID's.<br><br>_Implementation:_<br>/pg play GapJump<br>/pg play GapJump Benz56<br>/pg play gaP jUmP | Player &<br>Limited Console |
| `/pg highscore <game> [player]` | `pocketgames.game._gameID_` | View the highscore for the specified game. This command utilizes the same implementation as the play command. | Player &<br>Limited Console |
| `/pg duel <a/d/player> [game]` | `pocketgames.commands.duel` | Accept/Deny a challenge, or duel another player. | Player |
| `/pg check <player>` | `pocketgames.commands.check` | Check if a player is playing a Pocket Game and if so, which game. | Player &<br>Console |
| `/pg list` | `pocketgames.commands.list` | View a list of all available games. Click on any title to play the game, *permission still required*. Disabled games are not shown unless you have `pocketgames.bypass.enabled`. | Player &<br>Console |
<br>

| Command | Permission | Description | Type |
| :---: | :---: | :---: | :---: |
| `/pocketgamesadmin`, `/pocketa`<br>`pocketga`, `pgamesa`, `pga`| `pocketgames.admin` | Displays the pocketgames admin help page. | Player &<br>Console |
| `/pga reset file <file> [section]` | `pocketgames.admin` | Reset any configuration file to default or reset a section. The section parameter is only supported for `highscores.yml`.<br><br>_Implementation:<br>_/pga reset file settings<br>/pga reset file settings.yml<br>/pga reset file highscores.yml 2048 | Player &<br>Console |
| `/pga reset database [table]` | `pocketgames.admin` | Reset the whole database or just one of the tables.<br><br>_Implementation:<br>_/pga reset database<br>/pga reset database 2048 | Player &<br>Console |
| `/pga info` | `pocketgames.admin` | Displays version info and offers quick links for new versions and support. | Player &<br>Console |
| `/pga reload` | `pocketgames.admin` | Reload all configuration files. | Player &<br>Console |
 
### Non-commands related Permissions:
| Permission | Usage |
| :---: | :---: |
| `pocketgames.sudo` | Permission to use any of the optional [player] arguments. Using the [player] argument will execute the command for the designated player. (They do not need the games permission for this to work) |
| `pocketgames.restart` | Permission to use the hotbar restart item. You can only restart games you have permission to play. If the game was started for you through the console and you do not have the games permission, you will not be able to restart. |
| `pocketgames.bypass.enabled` | Permission to bypass the enabled settings configured in settings.yml. Disabled games will be playable and shown in the selector and `/pg list` command. _This does not bypass game permissions, which are still required!_ |
| `pocketgames.bypass.world` | Permission to bypass disabled worlds configured in config.yml. You will be able to open the selector, play games, and view high scores in blacklisted worlds. _This does not bypass game permissions, which are still required!_  Blacklisted worlds are also bypassed by console commands and sudo commands _only if the player executing the command has this permission_. |
| `pocketgames.spectate` | Permission to use the spectator mode. |
| `pocketgames.multiplayer` | Permission to open the Multiplayer GUI. |
| `pocketgames.update` | Permission to receive the update message when a new version is available. |
<br>

### Game ID's:
_All game ID's are **lower case**!_  

_Single Player_:  
`diamondcollect`, `applecatch`, `flappybird`, `matchit`, `dinorun`, `2048`, `super2048`, `simonSays`, `gapjump`, `whacamole`, `droptower`, `nameit`, `thequiz`, `basket`, `overunder`, `fallingblocks`, `cavein`, `cookieclicker`, `snake`, `speedclicker`, `blockcrush`, `donttap`, `tetris`, `flow`, `minesweeper`  

_Multiplayer_:  
`connect4`, `dustflip`, `flappybird`, `rockpaperscissors`, `snake`, `tictactoe`, `gomoku`
<br>
<br>

### Default user permissions (example):
- pocketgames.commands
- pocketgames.commands.menu
- pocketgames.commands.help
- pocketgames.multiplayer
- pocketgames.spectate

And some games. If all games then give this permission node:
- pocketgames.game.*  
- pocketgames.multiplayergame.*  

  _If you are using another permissions plugin than PEX e.g. GroupManager and the above permissions do not work then use:_
- pocketgames.game
- pocketgames.multiplayergame