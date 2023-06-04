## alwaysPickFlowersFromPots
Right-clicking on a flowerpot containing a flower will always put the flower into your inventory.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
  
## creativePlayerOneHitKill
Allows players in Creative mode to kill entities in one hit.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
  
## disableMobSpawningInEnd
Disables mobs from spawning in the End  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
  
## disableMobSpawningInNether
Disables mobs from spawning in the Nether  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
  
## disableMobSpawningInOverworld
Disables mobs from spawning in the Overworld  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
  
## disablePhantomSpawningForCreativePlayers
Phantoms will no longer spawn for creative players.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `CREATIVE`, `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
  
## disablePhantomSpawningInMushroomFields
Phantoms will no longer spawn around a player that is in a mushroom fields biome.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
  
## dispensersPlaceEyesOfEnder
Dispensers can place eyes of ender into end portal frames.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `DISPENSER`, `CARPET-ADDONS-NOT-FOUND`  
  
## dispensersRemoveEyesOfEnder
Dispensers can remove eyes of ender from full end portal frames. Any connecting end portals will break.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `EXPERIMENTAL`, `DISPENSER`, `CARPET-ADDONS-NOT-FOUND`  
  
## dropEyesOfEnderFromEndPortalFrame
A full end portal frame will drop an eye of ender when right clicked by a player, turning into an empty end portal frame in the process. Any connecting end portals will break.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## movableEmptyEndPortalFrames
Allows empty end portal frames to be moved.
The `drop_as_items_on_explosion` option will allow end portal frames to drop as items when an explosion occurs whilst being pushed by a piston.  
* Type: `MovableBlockOptions`  
* Default value: `false`  
* Allowed options: `true`, `false`, `drop_as_item_on_explosion`  
* Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## movableSpawners
Allows spawners to be moved.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `EXPERIMENTAL`, `CARPET-ADDONS-NOT-FOUND`  
* Additional notes:  
  * This requires the `movableBlockEntities` carpet rule to be enabled  
  
## netheriteAxeInstantMineWood
A netherite axe with efficiency V combined with the haste II status effect will instant mine wood and nether wood type blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## netheritePickaxeInstantMineBlueIce
A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine blue ice blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## netheritePickaxeInstantMineCobblestone
A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine cobblestone type blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## netheritePickaxeInstantMineDeepslate
A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine deepslate type blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## netheritePickaxeInstantMineEndStone
A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine end stone type blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## netheritePickaxeInstantMineNetherBricks
A netherite pickaxe with efficiency V combined with the haste II status effect will instant mine nether brick type blocks.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## phantomsObeyHostileMobCap
Phantoms will no longer spawn if the hostile mobcap is full. This is per player.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
  
## portalSpectatorDelay
Amount of delay ticks to use a nether portal in spectator mode. Requires the `spectatorPlayersUsePortals` rule to be enabled.  
* Type: `Integer`  
* Default value: `1`  
* Suggested options: `1`, `40`, `80`, `72000`  
* Categories: `SPECTATOR`, `CARPET-ADDONS-NOT-FOUND`  
* Additional notes:  
  * You must choose a value from 1 to 72000  
  
## replaceableFlowers
Placing blocks on flowers will replace them like grass.  
* Type: `ReplaceableFlowersOptions`  
* Default value: `false`  
* Allowed options: `false`, `one_tall_flowers`, `all_flowers`  
* Categories: `FEATURE`, `SURVIVAL`, `CARPET-ADDONS-NOT-FOUND`  
  
## spawnEggsSpawnMobsWithNoAI
A spawn egg will spawn a mob with no AI.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CREATIVE`, `CARPET-ADDONS-NOT-FOUND`  
  
## spectatorPlayersUsePortals
Spectator players can go through nether portals, end portals and end gateways.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `SPECTATOR`, `CARPET-ADDONS-NOT-FOUND`  
  
## xpBubbleColumnInteraction
Bubble columns will push or pull XP orb entities like with other entities and items.  
* Type: `Boolean`  
* Default value: `false`  
* Allowed options: `true`, `false`  
* Categories: `FEATURE`, `CARPET-ADDONS-NOT-FOUND`  
  
