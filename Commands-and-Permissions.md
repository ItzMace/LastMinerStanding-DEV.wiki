## Commands and Permissions

**Here you can find a general overview of all existing commands and permissions.**

**_NOTE: Just for Version 2.0.0 and newer!_**

Syntax: `/command` [_Permission_]: _Description_


***

**Gameplay commands**
* `/lms start` [LMS.cmd.start]: Sets the countdown of the arena to 11 seconds. (added in Version 2.0.6)
* `/lms forcestart` [LMS.cmd.forcestart]: Same as `/lms start` and ignores min. amount of players to start a game. (added in Version 2.0.6)
* `/lms join <arena>`: Joins the specified arena.
* `/lms quit`: Leaves the current arena.

**General commands**
* `/lms fallback world <world_name>` [LMS.cmd.configure]: Sets the world where players will be send when game ends.
* `/lms fallback server <server_name>` [LMS.cmd.configure]: Sets the server where players will be send when game ends.

**Arena commands**
* `/lms create <arena_name>` [LMS.cmd.arena]: Creates a new arena with given name.
* `/lms setup <arena_name>` [LMS.cmd.arena]: Starts the arena setup guide.
* `/lms min <arena_name> <amount>` [LMS.cmd.arena]: Sets the min. amount of players for the game to start.
* `/lms max <arena_name> <amount>` [LMS.cmd.arena]: Sets the max. amount of players allowed for the arena.
* `/lms setlobby <arena_name>` [LMS.cmd.arena]: Sets the lobby spawn location to YOUR CURRENT LOCATION.
* `/lms setspectator <arena_name>`[LMS.cmd.arena]: Sets the spectator respawn location to YOUR CURRENT LOCATION.
* `/lms [enable/ disable] <arena_name>` [LMS.cmd.arena]: Enables/ Disables the given arena.

**Playworld commands**
* `/lms playworld name <Name of the Map>` [LMS.cmd.playworld]: Sets the name of the playworld.
* `/lms playworld builder <Builder of the Map>` [LMS.cmd.playworld]: Sets the builder name of the playworld.
* `/lms playworld center <X> <Z>` [LMS.cmd.playworld]: Sets the worldborder center location.
* `/lms playworld center` [LMS.cmd.playworld]: Sets the worldborder center location.
* `/lms playworld radius <radius in blocks>` [LMS.cmd.playworld]: Sets the worldborder radius of the playworld.
* `/lms playworld item` [LMS.cmd.playworld]: Gives the player an stick to select exact item spawn locations.
* `/lms playworld [enable/ disable]` [LMS.cmd.playworld]: Enables/ disables the playworld.
* `/lms playworld findchests [<Chest Material, e.g. CHEST>]`: Finds chests in area selected with worldedit.