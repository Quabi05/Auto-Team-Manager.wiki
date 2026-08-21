# Welcome to the Auto Team Manager wiki!
_You may wanted to see full logic of commands that exist in the mod. If so, go here:_ https://github.com/Quabi05/Auto-Team-Manager/wiki/Command-Reference

### Instructions in numbered order:

### 1. /atm game [...]
- **start** - Starts the game. If the game is inactive, it won't start with this command. The behavior of the mod after running this command depends on the chosen game start mode. You can see how to change the game start mode in [5 par](https://github.com/Quabi05/Auto-Team-Manager/wiki/Command-instructions#5-atm-config-).
- **status** - Checks the status of the game. Actually, this is the only way to check if the game is started.
- **stop** - Stops the game. Players will be returned to their previous spawnpoint. Doesn't work when the game is inactive.
- **restart** - Initiates the **[stop]** and then the **[start]** command.

### 2. /atm solo-start [player]
Displays the team selection menu for a specific player. Works only if the game is active.

### 3. /atm spawn [...]
- **set** [team] [coordinates] [yaw] [pitch] - Sets the team spawnpoint.
- **list** - Shows info about all team spawnpoints, their coords, yaw, and pitch.
- **reset** - Resets all team spawnpoints for all teams.

### 4. /atm kit [...]
- **create** [team] [name] [limit] [display_name] - Creates a team kit with a custom name and a limit on the max players that can play with this kit at one time.
- **list** - Shows the list of all kits for all teams and other info about them.
- **load** [team] [name] - Gives the kit's content to the player's inventory.
- **turn-on** [team] [name] - Turns on the kit.
- **turn-off** [team] [name] - Turns off the kit. A turned-off kit won't be displayed in the kit selection menu.
- **remove** [team] [name] - Completely removes the kit.
- **modify** [team] [name] [option] - Changes an existing kit. Check the options list below.

**Options:**

1. **name** [name] - New technical name.
2. **display-name** [display_name] - New display name.
3. **loot** [dummy value] - Overwrites the kit's loot with items from the player's inventory.
4. **limit** [value] - Changes the number of players able to play with the kit at the same time.
5. **icon** [item_id] - Sets an item as a kit icon. To remove the icon, you can set `air` as it.

### 5. /atm config [...]
- **get** [key] - Gets the current value of a config parameter.
- **set** [key] [value] - Sets the value of a config parameter to the specified value.
- **list** - Shows a list of all config parameters and their current values. The list of all parameters is shown below.

**Config parameters (default values):**
* team1-id = blue
* team1-color = blue
* team2-id = red
* team2-color = red
* team3-id =
* team3-color =
* team4-id =
* team4-color =
* spectators-enabled = true
* spectators-team-id = spectators
* spectators-color = gray
* auto-balance-enabled = false
* max-team-difference = 2
* game-start-mode = RESPAWN
* kit-reissue-mode = STANDART
* allow-esc-team-menu = false
* allow-esc-kit-menu = false
* allow-hotkey-menu = false