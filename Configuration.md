All configuration is done in the default config file `plugins/Alveran/config.yml`. The messages are stored in `messagey.yml`. There is no way to change the configuration at runtime.

## Startup
### passiveMode: false
In passive mode the plugin engine is not initialized, only the Java objects are avail. You had to instanciate your own orchestratator and register it as API. Use this option only if you customize the Java objects itself.

### enableSanctuary: false
To avoid the use of CommandBlocks you can have an automatic trigger for alveran: Place a pressure plate inside your "alveran" region. Every time a player steps on this plate, the alveran blessing is executed, which means the checks for priest etc. are done, and - if fulfilled - the blessing is granted.

## General
### player-can-execute-command: false
Define if players can execute the alveran command. If not, only Console/RCON and command blocks can execute it. (The main purpose of Alveran is to be called by command blocks or using the pressure plate automatism).

### enableDebug: false
Print debug messages to console.

## Protection
### region: alveran
The player must stay in a specific region to get blessed. If more than one player with the appropriate permission stay inside this region, all of them are blessed. The Region must be defined in WorldGuard. The flags of the region do not matter (e.g. passthrough).

### actorPermission: alveran.priest
At least on player with actorPermission mut stay inside the region to perform the blessing. Permission check is done by LuckPerms, so this plugin is mandantory. The permission name is hard coded in plugin.yml so please change it here only if you know what you are doing.

### receivePermission: alveran.acolyte
Only players having the receivePermission can be blessed. Permission check is done by LuckPerms, so this plugin is mandantory. The permission name is hard coded in plugin.yml so please change it here only if you know what you are doing

## Action
### destination-group: alveran
The name of the group which is temporary added to the players. This group must already exists in LuckPerms. It is added as a temporary group. When the timer expires LuckPerms will remove membership automatically.

### blessing-duration-hours: 24
Define how log the player should be member of the the group. Please enter an integer. For Re-Blessing see LuckPerms config option "temporary-add-behaviour".

### unbless-on-leave: true
Select what happens if the player is logging out. If enabled, on every login and logout Alveran checks membership and removes the group from the player, regardless of the timer.

### notify-on-unbless: true 
Specify if the player should get noticed when the blessing has reached its lifetime and LuckPerms has removed the group from the player (or the blessing was removed manually by a LuckPerm command). The bless and optional unbless whisper to the player are sent regardless if the groupmembership was changed by Alveran or manually by a LuckPerms command or API call, so you can only use the notification part of Alveran without using the command.

### notifySound: "UI_TOAST_CHALLENGE_COMPLETE"
Play a sound to the player when he receives the blessing  of Alveran. Enter a valid sound name from https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html or an empty string for no sound.

## Messages (Localization)
The whisper sent to the player depends on the player language. The language is taken from the player's locale. Per default, only the "default" langage is active which means all messages are sent in english. Please see the example in the config file how to modify the messages and add additional langauges.