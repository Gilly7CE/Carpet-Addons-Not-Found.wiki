
Welcome to Gradle 8.1.1!

Here are the highlights of this release:
 - Stable configuration cache
 - Experimental Kotlin DSL assignment syntax
 - Building with Java 20

For more details see https://docs.gradle.org/8.1.1/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

> Configure project :
Fabric Loom: 1.2.7
:remapping 1 mods from modImplementation (java-api)

> Task :compileJava

> Task :processResources
> Task :classes
> Task :generateDLIConfig
> Task :generateLog4jConfig
> Task :generateRemapClasspath
> Task :configureLaunch

> Task :runServer
[34m[15:51:42][m [32m[main/INFO][m [36m(FabricLoader/GameProvider)[m [0mLoading Minecraft 1.19.4 with Fabric Loader 0.14.19
[m[34m[15:51:43][m [32m[main/INFO][m [36m(FabricLoader)[m [0mLoading 5 mods:
	- carpet 1.4.101+v230319
	- carpet-addons-not-found 1.2.0
	- fabricloader 0.14.19
	- java 17
	- minecraft 1.19.4
[m[34m[15:51:43][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mSpongePowered MIXIN Subsystem Version=0.8.5 Source=file:/home/runner/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.12.4+mixin.0.8.5/e13b4069fe3555969811d4474f78576c707bbe1c/sponge-mixin-0.12.4+mixin.0.8.5.jar Service=Knot/Fabric Env=SERVER
[m[34m[15:51:43][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mLoaded Fabric development mappings for mixin remapper!
[m[34m[15:51:43][m [32m[main/INFO][m [36m(FabricLoader/Mixin)[m [0mCompatibility level set to JAVA_17
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: # Carpet Mod Settings
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## allowSpawningOfflinePlayers
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Spawn offline players in online mode if online-mode player with specified name does not exist  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## alwaysPickFlowersFromPots
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Right-clicking on a flowerpot containing a flower will always put the flower into your inventory.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## antiCheatDisabled
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Prevents players from rubberbanding when moving too fast  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ... or being kicked out for 'flying'  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Puts more trust in clients positioning  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Increases player allowed mining distance to 32 blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## carpetCommandPermissionLevel
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Carpet command permission level. Can only be set via .conf file  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `ops`, `2`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * This setting can only be set by admins with op level 4  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## carpets
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Placing carpets may issue carpet commands for non-op players  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## chainStone
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Chains will stick to each other on the long ends  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: and will stick to other blocks that connect to them directly.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: With stick_to_all: it will stick even if not visually connected  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `ChainStoneMode`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `stick_to_all`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `EXPERIMENTAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## cleanLogs
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Removes obnoxious messages from the logs  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Doesn't display 'Maximum sound pool size 247 reached'  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Which is normal with decent farms and contraptions  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandDistance
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /distance command to measure in game distance between points  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Also enables brown carpet placement action if 'carpets' rule is turned on as well  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandDraw
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /draw commands  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ... allows for drawing simple shapes or  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: other shapes which are sorta difficult to do normally  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandInfo
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /info command for blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Also enables gray carpet placement action  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: if 'carpets' rule is turned on as well  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandLog
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /log command to monitor events via chat and overlays  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandPerimeterInfo
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /perimeterinfo command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ... that scans the area around the block for potential spawnable spots  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandPlayer
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /player command to control/spawn players  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandProfile
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /profile command to monitor game performance  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: subset of /tick command capabilities  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandScript
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /script command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: An in-game scripting API for Scarpet programming language  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`, `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandScriptACE
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables restrictions for arbitrary code execution with scarpet  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Users that don't have this permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: won't be able to load apps or /script run.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: It is also the permission level apps will  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: have when running commands with run()  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * When changing the rule, you must at least have the permission level you are trying to give it  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandSpawn
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /spawn command for spawn tracking  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandTick
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /tick command to control game clocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## commandTrackAI
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows to track mobs AI via /track command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `ops`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `ops`, `0`, `1`, `2`, `3`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Can be limited to 'ops' only, true/false for everyone/no one, or a custom permission level  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## creativeFlyDrag
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Creative air drag  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Increased drag will slow down your flight  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: So need to adjust speed accordingly  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: With 1.0 drag, using speed of 11 seems to matching vanilla speeds.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Purely client side setting, meaning that  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: having it set on the decicated server has no effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: but this also means it will work on vanilla servers as well  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Double`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `0.09`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be between 0 and 1  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## creativeFlySpeed
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Creative flying speed multiplier  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Purely client side setting, meaning that  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: having it set on the decicated server has no effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: but this also means it will work on vanilla servers as well  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Double`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `1.0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be a positive number or 0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## creativeNoClip
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Creative No Clip  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: On servers it needs to be set on both   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: client and server to function properly.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Has no effect when set on the server only  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Can allow to phase through walls  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: if only set on the carpet client side  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: but requires some trapdoor magic to  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: allow the player to enter blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## creativePlayerOneHitKill
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows players in Creative mode to kill entities in one hit.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## creativePlayersLoadChunks
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Creative players load chunks, or they don't! Just like spectators!  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Toggling behaves exactly as if the player is in spectator mode and toggling the gamerule spectatorsGenerateChunks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## ctrlQCraftingFix
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Dropping entire stacks works also from on the crafting UI result slot  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `BUGFIX`, `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## customMOTD
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Sets a different motd message on client trying to connect to the server  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: use '_' to use the startup setting from server.properties  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `_`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `_`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## defaultLoggers
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: sets these loggers in their default configurations for all new players  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: use csv, like 'tps,mobcaps' for multiple loggers, none for nothing  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `none`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `none`, `tps`, `mobcaps,tps`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## desertShrubs
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Saplings turn into dead shrubs in hot climates and no water access  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## disableMobSpawningInEnd
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Disables mobs from spawning in the End  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## disableMobSpawningInNether
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Disables mobs from spawning in the Nether  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## disableMobSpawningInOverworld
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Disables mobs from spawning in the Overworld  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## disablePhantomSpawningForCreativePlayers
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Phantoms will no longer spawn for creative players.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## disablePhantomSpawningInMushroomFields
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Phantoms will no longer spawn around a player that is in a mushroom fields biome.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## dispensersPlaceEyesOfEnder
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Dispensers can place eyes of ender into end portal frames.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `DISPENSER`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## dispensersRemoveEyesOfEnder
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Dispensers can remove eyes of ender from full end portal frames. Any connecting end portals will break.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `EXPERIMENTAL`, `DISPENSER`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## dropEyesOfEnderFromEndPortalFrame
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A full end portal frame will drop an eye of ender when right clicked by a player, turning into an empty end portal frame in the process. Any connecting end portals will break.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## explosionNoBlockDamage
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Explosions won't destroy blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## fastRedstoneDust
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Lag optimizations for redstone dust  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: by Theosib  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: .. also fixes some locational behaviours or vanilla redstone MC-11193  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: so behaviour of locational vanilla contraptions is not guaranteed  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `EXPERIMENTAL`, `OPTIMIZATION`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## fillLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: [Deprecated] Customizable fill/fillbiome/clone volume limit  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Use vanilla gamerule instead. This setting will be removed in 1.20.0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `32768`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `32768`, `250000`, `1000000`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * The value of this rule will be migrated to the gamerule  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## fillUpdates
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: fill/clone/setblock and structure blocks cause block updates  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## flippinCactus
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Players can flip and rotate blocks when holding cactus  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Doesn't cause block updates when rotated/flipped  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Applies to pistons, observers, droppers, repeaters, stairs, glazed terracotta etc...  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## fogOff
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Removes fog from client in the nether and the end  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Improves visibility, but looks weird  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## forceloadLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable forceload chunk limit  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `256`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `256`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 20M  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## hardcodeTNTangle
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Sets the horizontal random angle on TNT for debugging of TNT contraptions  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Set to -1 for default behavior  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Double`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `-1.0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `-1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be between 0 and 2pi, or -1  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## hopperCounters
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: hoppers pointing to wool will count items passing through them  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables /counter command, and actions while placing red and green carpets on wool blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Use /counter <color?> reset to reset the counter, and /counter <color?> to query  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: In survival, place green carpet on same color wool to query, red to reset the counters  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Counters are global and shared between players, 16 channels available  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Items counted are destroyed, count up to one stack per tick per hopper  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `COMMAND`, `CREATIVE`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * It has an accompanying command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## huskSpawningInTemples
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Only husks spawn in desert temples  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## interactionUpdates
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: placing blocks cause block updates  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## lagFreeSpawning
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Spawning requires much less CPU and Memory  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `OPTIMIZATION`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## language
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Sets the language for Carpet  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `en_us`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `en_us`, `pt_br`, `zh_cn`, `zh_tw`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## lightEngineMaxBatchSize
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Changes maximum light tasks batch size  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows for a higher light suppression tolerance  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: setting it to 5 - Default limit defined by the game  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `5`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `5`, `50`, `100`, `200`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `EXPERIMENTAL`, `OPTIMIZATION`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## lightningKillsDropsFix
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Lightning kills the items that drop when lightning kills an entity  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Setting to true will prevent lightning from killing drops  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Fixes [MC-206922](https://bugs.mojang.com/browse/MC-206922).  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `BUGFIX`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## liquidDamageDisabled
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Disables breaking of blocks caused by flowing liquids  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## maxEntityCollisions
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable maximal entity collision limits, 0 for no limits  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `0`, `1`, `20`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `OPTIMIZATION`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be a positive number or 0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## mergeTNT
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Merges stationary primed TNT entities  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## missingTools
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Glass can be broken faster with pickaxes  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## moreBlueSkulls
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Increases for testing purposes number of blue skulls shot by the wither  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## movableAmethyst
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows Budding Amethyst blocks to be moved  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allow for them to be moved by pistons  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: as well as adds extra drop when mining with silk touch pickaxe  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## movableBlockEntities
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Pistons can push block entities, like hoppers, chests etc.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `EXPERIMENTAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## movableEmptyEndPortalFrames
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows empty end portal frames to be moved.
The `drop_as_items_on_explosion` option will allow end portal frames to drop as items when an explosion occurs whilst being pushed by a piston.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `MovableBlockOptions`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`, `drop_as_item_on_explosion`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## movableSpawners
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows spawners to be moved.
This requires the carpet movableBlockEntities rule to be enabled  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheriteAxeInstantMineWood
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite axe with efficiency V combined with the haste II status effect will instant mine wood and nether wood type blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheritePickaxeInstantMineBlueIce
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine blue ice blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheritePickaxeInstantMineCobblestone
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine cobblestone type blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheritePickaxeInstantMineDeepslate
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine deepslate type blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheritePickaxeInstantMineEndStone
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine end stone type blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## netheritePickaxeInstantMineNetherBricks
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine nether brick type blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## optimizedTNT
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: TNT causes less lag when exploding in the same spot and in liquids  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## perfPermissionLevel
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Required permission level for /perf command  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `2`, `4`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## persistentParrots
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Parrots don't get of your shoulders until you receive proper damage  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## phantomsObeyHostileMobCap
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Phantoms will no longer spawn if the hostile mobcap is full. This is per player.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## piglinsSpawningInBastions
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Piglins will respawn in bastion remnants  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Includes piglins, brutes, and a few hoglins  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## pingPlayerListLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable server list ping (Multiplayer menu) playerlist sample limit  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `12`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `0`, `12`, `20`, `40`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be a positive number or 0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## placementRotationFix
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: fixes block placement rotation issue when player rotates quickly while placing blocks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `BUGFIX`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## portalCreativeDelay
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Amount of delay ticks to use a nether portal in creative  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `1`, `40`, `80`, `72000`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 72000  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## portalSpectatorDelay
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Amount of delay ticks to use a nether portal in spectator mode. Requires the `spectatorPlayersUsePortals` rule to be enabled.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `1`, `40`, `80`, `72000`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SPECTATOR`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 72000  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## portalSurvivalDelay
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Amount of delay ticks to use a nether portal in survival  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `80`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `1`, `40`, `80`, `72000`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 72000  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## pushLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable piston push limit  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `12`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `10`, `12`, `14`, `100`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 1024  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## quasiConnectivity
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Pistons, droppers, and dispensers check for power to the block(s) above them.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Defines the range at which pistons, droppers, and dispensers check for 'quasi power'.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## railPowerLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable powered rail power range  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `9`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `9`, `15`, `30`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 1024  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## renewableBlackstone
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Nether basalt generator without soul sand below   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   .. will convert into blackstone instead  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## renewableCoral
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Coral structures will grow with bonemeal from coral plants  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Expanded also allows growing from coral fans for sustainable farming outside of warm oceans  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `RenewableCoralMode`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `false`, `expanded`, `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## renewableDeepslate
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Lava and water generate deepslate and cobbled deepslate instead below Y0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## renewableSponges
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Guardians turn into Elder Guardian when struck by lightning  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## replaceableFlowers
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Placing blocks on flowers will replace them like grass.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `ReplaceableFlowersOptions`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `false`, `one_tall_flowers`, `all_flowers`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## rotatorBlock
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Cactus in dispensers rotates blocks.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Rotates block anti-clockwise if possible  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `DISPENSER`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## scriptsAppStore
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Location of the online repository of scarpet apps  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: set to 'none' to disable.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Point to any github repo with scarpet apps  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: using <user>/<repo>/contents/<path...>  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `gnembon/scarpet/contents/programs`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Appstore link should point to a valid github repository  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## scriptsAutoload
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Scarpet script from world files will autoload on server/world start   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: if /script is enabled  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## scriptsDebugging
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables scripts debugging messages in system log  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## scriptsOptimization
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Enables scripts optimization  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `true`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SCARPET`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## sculkSensorRange
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable sculk sensor range  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `8`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `8`, `16`, `32`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 1 to 1024  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## shulkerSpawningInEndCities
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Shulkers will respawn in end cities  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## silverFishDropGravel
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Silverfish drop a gravel item when breaking out of a block  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## simulationDistance
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Changes the simulation distance of the server.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Set to 0 to not override the value in server settings.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `0`, `12`, `16`, `32`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 0 (use server settings) to 32  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## smoothClientAnimations
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: smooth client animations with low tps settings  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: works only in SP, and will slow down players  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## spawnChunksSize
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Changes size of spawn chunks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Defines new radius  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: setting it to 0 - disables spawn chunks  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `11`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `0`, `11`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## spawnEggsSpawnMobsWithNoAI
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: A spawn egg will spawn a mob with no AI.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## spectatorPlayersUsePortals
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Spectator players can go through nether portals, end portals and end gateways.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SPECTATOR`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## stackableShulkerBoxes
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Empty shulker boxes can stack when thrown on the ground.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: .. or when manipulated inside the inventories  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `false`, `true`, `16`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Value must either be true, false, or a number between 2-64  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## structureBlockIgnored
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Changes the block ignored by the Structure Block  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `String`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `minecraft:structure_void`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `minecraft:structure_void`, `minecraft:air`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## structureBlockLimit
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable structure block limit of each axis  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: WARNING: Needs to be permanent for correct loading.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Setting 'structureBlockIgnored' to air is recommended  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: when saving massive structures.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Required on client of player editing the Structure Block.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: 'structureBlockOutlineDistance' may be required for  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: correct rendering of long structures.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `48`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `48`, `96`, `192`, `256`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You have to choose a value greater or equal to 48  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## structureBlockOutlineDistance
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Customizable Structure Block outline render distance  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Required on client to work properly  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `96`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `96`, `192`, `2048`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Must be a positive number or 0  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## summonNaturalLightning
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: summoning a lightning bolt has all the side effects of natural lightning  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## superSecretSetting
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Gbhs sgnf sadsgras fhskdpri!!!  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `EXPERIMENTAL`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## thickFungusGrowth
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Allows to grow nether fungi with 3x3 base with bonemeal  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Setting to 'all' will make all nether fungi grow into 3x3 trees  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Setting to 'random' will make 6% of all nether fungi grow into 3x3 trees  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: (this being consistent with worldgen)  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `FungusFixMode`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `false`, `random`, `all`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## tickSyncedWorldBorders
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Makes world borders move based on in game time instead of real time  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: This has the effect that when the tick rate changes the world border speed also changes proportional to it  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## tntDoNotUpdate
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: TNT doesn't update when placed against a power source  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## tntPrimerMomentumRemoved
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Removes random TNT momentum when primed  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`, `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## tntRandomRange
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Sets the tnt random explosion range to a fixed value  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Set to -1 for default behavior  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Double`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `-1.0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `-1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `TNT`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * optimizedTNT must be enabled  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * Cannot be negative, except for -1  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## updateSuppressionBlock
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Placing an activator rail on top of a barrier block will fill the neighbor updater stack when the rail turns off.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: The integer entered is the amount of updates that should be left in the stack  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: -1 turns it off  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `-1`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `-1`, `0`, `10`, `50`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * This value represents the amount of updates required before the logger logs them. Must be -1 or larger  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## viewDistance
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Changes the view distance of the server.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Set to 0 to not override the value in server settings.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Integer`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `0`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Suggested options: `0`, `12`, `16`, `32`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Additional notes:  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   * You must choose a value from 0 (use server settings) to 32  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## xpBubbleColumnInteraction
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Bubble columns will push or pull XP orb entities like with other entities and items.  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## xpFromExplosions
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Experience will drop from all experience barring blocks with any explosion type  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: ## xpNoCooldown
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: Players absorb XP instantly, without delay  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Type: `Boolean`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Default value: `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Allowed options: `true`, `false`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]: * Categories: `CREATIVE`  
[m[34m[15:51:54][m [32m[main/INFO][m [36m(Minecraft)[m [0m[STDOUT]:   
[m
BUILD SUCCESSFUL in 47s
6 actionable tasks: 6 executed
