
***
**These either tweaks or how-to's for Lossy's Server [US|CST]. This list may grow and change as ideas are explored.**
<br><br>
**Anything below may or maynot be live on server**
***

## Server.cfg
```php

// Disable Environmental Muzzleflashes
sm_cvar muzzleflash_light 0
sm_cvar r_flashlightmuzzleflashfov 0
sm_cvar r_flashlightmuzzleflash 0

// Zombie Damage Effects
sm_cvar survivor_damage_speed_factor 0.35 // Controls slowdown from common attacks // Default = 0.25
sm_cvar z_claw_hit_pitch_max 5    // Controls screenshake from all attacks except friendly fire //Default = 20
sm_cvar z_claw_hit_pitch_min -5   // Default = -20  
sm_cvar z_claw_hit_yaw_max 5      // Default = 20  
sm_cvar z_claw_hit_yaw_min -5     // Default = -20 

// The slowdown applied when you get hit by a common the chainsaw ones are cvars for the chainsaws range and AoE
survivor_damage_speed_factor 0.45 // was 0.35

// Melee Force Settings
sm_cvar melee_force_scalar 50
sm_cvar melee_force_scalar_combat_character 50

// Chainsaw
chainsaw_attack_cone = "30.0"			//
chainsaw_attack_distance = "50.0"		//
chainsaw_attack_force = "400.0"			//
chainsaw_attract_distance = "500.0"		//
chainsaw_damage = "100.0"				//
chainsaw_debug = "0"					//
chainsaw_hit_interval = "0.1"			// 
chainsaw_startup_fadeout_time = "0.1"	// 
z_hit_chainsawer_factor = "0.5"			// Damage multiplier if zombie hits someone using a chainsaw
``` 

## Synchronize Weapon Values
1. Edit any weapon values in `server.cfg`
2. Edit any weapon values in `l4d2_nav_loot_spawner.cfg`
3. (Optional) Add/Edit any weapon cvars from GunControl [below] into `server.cfg`
```php
   l4d2_guncontrol_assaultammo (default 360) - ammo for assault rifles
   l4d2_guncontrol_smgammo (default 650) - ammo for SMGs
   l4d2_guncontrol_shotgunammo (default 56) - ammo for pump shotguns
   l4d2_guncontrol_autoshotgunammo (default 90) - ammo for automatic shotguns
   l4d2_guncontrol_huntingrifleammo (default 150) - ammo for the HR
   l4d2_guncontrol_sniperrifleammo (default 180) - ammo for the Milit. Sniper, AWP, and Scout
   l4d2_guncontrol_grenadelauncherammo (default 30) - ammo for the Grenade Launcher
   l4d2_guncontrol_m60ammo (default 150) - ammo for the M60
   l4d2_guncontrol_allowgrenadereplenish (default 1) - allow Grenade Launcher Resupply at Ammo Dumps
   l4d2_guncontrol_allowm60replenish (default 1) - allow M60 Resupply at Ammo Dumps
   l4d2_guncontrol_incendammomulti (default 3) - how many clips of incendiary ammo you get off an ammopack
   l4d2_guncontrol_explosiveammomulti (default 1) - how many clips of explosive ammo you get off an ammopack
   l4d2_guncontrol_turnGLintoM60chance (default 2) - Turns GL spawns on all maps into M60 spawns. Works as chance setting. 1 is FULL/100% chance, 2 is half/50% chance, 3 one third and so on
```

