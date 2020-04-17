# Setup-Guide for LastMinerStanding Version 2.0.0 and newer

_The values for "<...>" can be set as you wish it to be._

## Step 1: Installing the plugin

1. Stop your server.
2. Put your downloaded LastMinerStanding-[version].jar into the "plugins" folder.
3. Start your server.

All required files will be created when the plugin starts for the first time. 


## Step 2: Setting up your first arena
1. Create the arena with the command `/lms create <arena_name>`.
2. Start the setup of your previously created arena with the command `/lms setup <arena_name>`.
3. Set the **minimum amount of players** there have to be to start the game with `/lms min <arena_name> <amount>`.
4. Set the **maximum amount of players** there can be in the arena with `/lms max <arena_name> <amount>`.
5. Set the lobby spawn location to **your current location** using the command `/lms setlobby <arena_name>`. Players, that join the arena will be teleported to this location to wait for the game to begin.
6. Set the spectator respawn location to **your current location** using the command `/lms setspectator <arena_name>`. Players, that die during the game will be respawned at this location.
7. Set your fallback server/ world. This is the location/ server, where players will be send to, when the game ends or they leave the arena manually. For **Multiverse-Servers**, use the command `/lms fallback <arena_name> world <world_name>` to set the world they will be send to, and use the command `/lms fallback <arena_name> location <x> <y> <z>` to set the exact location they will be teleported to in the given world. For **Bungeecord-Servers**, use the command `/lms fallback <arena_name> server <server_name>` to send players to the given server (Note: You cannot set a world or a location in the fallback server for Bungeecord-Servers. You have to use another plugin on the fallback server to handle incoming players).
8. Enable your arena using the command `/lms enable <arena_name>`.


## Step 3: Setting up the playworld

_The playworld is disabled by default. You need to configure it first and then enable it._

**Upload the files and join the playworld:**

1. Copy all of your world files into the directory `plugins/LastMinerStanding/playworld_worldfiles/`. The *playworld_worldfiles* directory should not contain a world folder, but the world files like your *level.dat*. The filepaths of the files should look like this: *plugins/LastMinerStanding/playworld_worldfiles/level.dat*, ...
2. Enter the `/lms playworld join` command to create an instance of the playworld so that you can configure it correctly.

**Configure the Worldborder for your playworld:**

3. Set the center of the worldborder using the command `/lms playworld center <X> <Z>` (_alternatively you can use the command `/lms playworld center` to set the worldborder to the location, you are currently standing on_).
4. Set the radius of the worldborder using the command `/lms playworld radius <radius in blocks>`.
5. _LastMinerStanding has created a worldborder in your playworld after you entered command #3 and command #4. Please check if your playworld is properly surrounded by the worldborder._

**Set up the chests/ locations, where LastMinerStanding should spawn items:**

6. Enter the command `/lms playworld item` to get a playworld item. You can right-click blocks with this item to add the location to the system. The plugin will automatically fill the blocks with items when you play a round (_alternatively you can select the area of your playworld using WorldEdit and enter the command `/lms playworld findchests <Chest Material, e.g. CHEST>`. This will find all the blocks with the given material and save the locations._)

**Setting general information of the playworld:**

7. Set the name of the map using the command `/lms playworld name <Name of the map>`
8. Set the name of the builder/ building-team using the command `/lms playworld builder <Builder of the Map>`

**Enable your playworld:**

9. Please check if you have executed all the previous commands. If you forget to execute one of the previous commands, the plugin might malfunction.
10. After you have set the configuration options of your playworld, you can enable the playworld using the command `/lms playworld enable`
