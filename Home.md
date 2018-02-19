# Welcome to the LastMinerStanding wiki!

## First setup of LastMinerStanding
**Version 1.1.14**
| _Version 2.0.0 will have a new first setup guideline!_

_The values for "xyz" can be set as you wish it to be. Limit: 1-16 letters or numbers, no spaces, nothing else._

1. Stop your server
2. Put your downloaded LastMinerStanding.jar into the "plugins" folder
3. Start your server
4. Stop your server again
5. Create a copy of the _ExampleMap.yml file inside the "worlds" folder and rename it (e.g. "playworld.yml")
6. Edit the copy of the _ExampleMap.yml file (Most important: "enabled: true", "world_folder: xyz", "backup_world_folder: xyz")
7. Create a folder in the same folder like your spigot.jar and rename it to the value you've set in "world_folder"
8. Place all of your world files into the folder of Step #7
9. Create a new folder in the same folder like your spigot.jar and rename it to the value you've set in "backup_world_folder"
10. Place all of your world files into the folder of Step #9
11. Start your server
12. Now you should see that a map was loaded. From here on, you are good to go.

If you wish to change any further settings in other configuration files, please stop your server and edit them. After that, start your server again and you should be good to go.



***


**Version 2.0.0** (NOT RELEASED YET!!!)

_The values for "<...>" can be set as you wish it to be._

**Setting up the playworld**

_coming soon_


**Setting up your first arena**
1. Create the arena: `/lms create <arena_name>`
2. Start the setup: `/lms setup <arena_name>`
3. Set the min. amount of players: `/lms min <arena_name> <amount>`
4. Set the max. amount of players: `/lms max <arena_name> <amount>`
5. Set the lobby spawn location to YOUR CURRENT LOCATION: `/lms setlobby <arena_name>`
6. Set the spectator respawn location to YOUR CURRENT LOCATION: `/lms setspectator <arena_name>`
7. Set your fallback server/ world (where players will be send when the game ends!):
* For **Multiverse-Servers**, use this command: `/lms fallback world <world_name>`
* For **Bungeecord-Servers**, use this command: `/lms fallback server <server_name>`
8. Enable your arena: `/lms enable <arena_name>`