OK good!  You downloaded plugin, and you are actually taking the time to read this.  You wouldn't believe the number of people who download plugins, pop the in the plugins folder, and _expect the to magically work._  :/

Once you have put the plugin in your plugins folder, just stop the server there.  Do nothing else.  Simply issue the /stop command.

The first thing we will do is take a look at the config file.  As of the last time I have updated this page, this is what it looks like:
```
# Survival Games Config File
# This is a community project, join in http://dev.bukkit.org/bukkit-plugins/the-survival-games/.

# Bungeecord Mode  DO NOT USE THIS RIGHT NOW, I HAVE NOT EVEN RELEASED THE PROXY YET
bungeecord-mode: false

# SETTINGS IF BUNGEECORD MODE IS TRUE

# Define if the server should be a hub
hub-server: false

# END THOSE SETTINGS

# Allow Double-Jump in game
allow-double-jump-IG: false

# Allow Double-Jump in lobby
allow-double-jump: true

# Default points for new players
default-points: 100

# World to display the scoreboard and prevent block breaking
hub-world: world

# Welcome message
welcome-message:
  - '&eHi there, and welcome to'
  - '&a&lThe Survival Games Server'
  - '&2Read the book in your inventory for more information'

# Please enter acceptable item names, which can be found in http://jd.bukkit.org/rb/apidocs/org/bukkit/Material.html
breaks-allowed:
  - 'LEAVES'
  - 'LEAVES_2'
  - 'BROWN_MUSHROOM'
  - 'RED_MUSHROOM'
  - 'VINE'
  - 'WHEAT'
  - 'WEB'
  - 'CARROT'
  - 'POTATO'
```

I'm going to go over this option by option.

```
# Bungeecord Mode  DO NOT USE THIS RIGHT NOW, I HAVE NOT EVEN RELEASED THE PROXY YET
bungeecord-mode: false
```
The first option, Bungeecord Mode, is currently not ready.  I am working on a Bungeecord Plugin that will link points, kills, arenas, and other useful stuff across a Bungeecore server network.

The next few options have to do with the Bungeecord Mode; thus, I will not be covering them yet.

```
# Allow Double-Jump in game
allow-double-jump-IG: false
```
This will allow players to double jump whilst in a SG game.  Not recommended for traditional SG style servers, but I thought I'd throw this here anyway.

_Note: This will also disable any and all fall damage in an SG game as well._