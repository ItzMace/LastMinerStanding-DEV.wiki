# Setup-Guide for AmongMiners

_The values for "<...>" can be set as you wish it to be._

## Step 1: Installing the plugin

1. Stop your server.
2. Put your downloaded AmongMiners-[version].jar into the "plugins" folder.
3. Start your server.

All required files will be created when the plugin starts for the first time. 


## Step 2: Setting up your first arena
1. Create the arena with the command `/am create <arena_name>`.
2. Set the **minimum amount of players** there have to be to start the game with `/am min <arena_name> <amount>`.
3. Set the **maximum amount of players** there can be in the arena with `/am max <arena_name> <amount>`.
4. Set the lobby spawn location to **your current location** using the command `/am setlobby <arena_name>`. Players, that join the arena will be teleported to this location to wait for the game to begin.
5. Set your fallback server/ world. This is the location/ server, where players will be send to, when the game ends or they leave the arena manually. For **Multiverse-Servers**, use the command `/am fallback <arena_name> world <world_name>` to set the world they will be send to. For **Bungeecord-Servers**, use the command `/am fallback <arena_name> server <server_name>` to send players to the given server (Note: You cannot set a world or a location in the fallback server for Bungeecord-Servers. You have to use another plugin on the fallback server to handle incoming players).
7. Enable your arena using the command `/am enable <arena_name>`.


## Step 3: Setting up the playworld

_The playworld is disabled by default. You need to configure it first and then enable it._

**Copy the files and join the playworld:**

1. Copy all of your world files into the directory `plugins/AmongMiners/playworld_worldfiles/`. The *playworld_worldfiles* directory should not contain a world folder, but the world files like your *level.dat*. The filepaths of the files should look like this: *plugins/AmongMiners/playworld_worldfiles/level.dat*, ...
2. Enter the `/am playworld join` command to create an instance of the playworld so that you can configure it correctly.

**Setting general information of the playworld:**

3. Set the name of the map using the command `/am playworld name <Name of the map>`
4. Set the name of the builder/ building-team using the command `/am playworld builder <Builder of the Map>`

**Enable your playworld:**

5. Please check if you have executed all the previous commands. If you forget to execute one of the previous commands, the plugin might malfunction.
6 After you have set the configuration options of your playworld, you can enable the playworld using the command `/am playworld enable`
