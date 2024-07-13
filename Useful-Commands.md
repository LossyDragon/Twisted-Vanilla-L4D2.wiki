***
**Console Commands**
***
## Source Commands
[List of Left 4 Dead 2 console commands and variables](https://developer.valvesoftware.com/wiki/List_of_Left_4_Dead_2_console_commands_and_variables)


<br><br>
***
**SourceMod Commands**
***
## Gun Cabinets
```php
sm_gun_cabinet         // Opens a menu to spawn and save a Gun Cabinet to the data config for auto spawning.
sm_gun_cabinet_del     // Removes the Gun Cabinet you are pointing at and deletes from the config.
sm_gun_cabinet_clear   // Removes all Gun Cabinets from the current map.
sm_gun_cabinet_wipe    // Removes all Gun Cabinets from the current map and deletes them from the config.
sm_gun_cabinet_glow    // Toggle to enable glow on all Gun Cabinets to see where they are placed.
sm_gun_cabinet_list    // Display a list of Gun Cabinet positions and the total number of.
sm_gun_cabinet_reload  // Reloads the plugin, reads the preset data config and spawns any save Gun Cabinets.
sm_gun_cabinet_tele    // Teleport to a Gun Cabinet (Usage: sm_gun_cabinet_tele <index: 1 to MAX_SPAWNS (5)>).
sm_gun_cabinet_ang     // Displays a menu to adjust the Gun Cabinet angles your crosshair is over.
sm_gun_cabinet_pos     // Displays a menu to adjust the Gun Cabinet origin your crosshair is over.
```

## Health Vending Machines
```php
sm_vendor         // Spawns a temporary vending machine at your crosshair. Usage: sm_vendor <1|2|3|4|5|6>.
sm_vendorsave     // Spawns a vending machine at your crosshair and saves to config. Usage: sm_vendorsave <1|2|3|4|5|6>.
sm_vendordel      // Removes the vending machine your crosshair is pointing at and deletes from the config if saved.
sm_vendorwipe     // Removes all vendors from the current map and deletes them from the config.
sm_vendorglow     // Toggle to enable glow on all vendors to see where they are placed.
sm_vendorlist     // Display a list vending machine positions and the total number of.
sm_vendorang      // Displays a menu to adjust the vendor angles your crosshair is over.
sm_vendorpos      // Displays a menu to adjust the vendor origin your crosshair is over. 
```

## Foot Lockers
```php
sm_locker        // Spawns a footlocker at crosshair. <type: 1=Molotov, 2=Pipebomb, 4=Vomitjar, 8=Adrenaline, 16=Pain Pills, 32=Fireworks crate, w=Witch> <count: 0=infinite>
sm_lockersave    // Same as above. (Lockers cannot be saved with the Witch, the 'w' command is for temporary lockers only.
sm_lockerdel     // Removes the footlocker your crosshair is pointing at.
sm_lockerclear   // Removes the footlockers from the current map only.
sm_lockerwipe    // Removes all footlockers from the current map and deletes them from the config.
sm_lockerglow    // Toggle to enable glow on all footlockers to see where they are placed.
sm_lockerlist    // Display a list footlocker positions and the number of footlockers.
sm_lockertele    // Teleport to a footlocker (Usage: sm_lockertele <index: 1 to MAX_FOOTLOCKERS>). 
```

## Medicine Cabinets
```php
sm_cabinet        // Spawns a temporary Health Cabinet at your crosshair.
sm_cabinetsave    // Spawns a Health Cabinet at your crosshair and saves to config. Usage: sm_cabinetsave <first> <pills> <adren> <defib>.
sm_cabinetlist    // Displays a list of Health Cabinets spawned by the plugin and their locations.
sm_cabinetglow    // (L4D2 only). Toggle to enable glow on all cabinets to see where they are placed.
sm_cabinettele    // Teleport to a cabinet (Usage: sm_cabinettele <index: 1 to MAX_CABINETS>).
sm_cabinetdel     // Removes the Health Cabinet you are aiming at and deletes from the config if saved.
sm_cabinetclear   // Removes all Health Cabinets from the current map.
sm_cabinetwipe    // Removes all Health Cabinets from the current map and deletes them from the config.
sm_cabinetang     // Displays a menu to adjust the cabinet angles your crosshair is over.
sm_cabinetpos     // Displays a menu to adjust the cabinet origin your crosshair is over.
```

## Weapon Spawn
```php
sm_weapon_spawn         // Opens a menu of weapons/items to spawn. Spawns a temporary weapon at your crosshair.
sm_weapon_spawn_save    // Opens a menu of weapons/items to spawn. Spawns a weapon at your crosshair and saves to config.
sm_weapon_spawn_del     // Removes the weapon you are pointing at and deletes from the config if saved.
sm_weapon_spawn_clear   // Removes all weapons spawned by this plugin from the current map.
sm_weapon_spawn_wipe    // Removes all weapons spawned by this plugin from the current map and deletes them from the config.
sm_weapon_spawn_glow    // Toggle to enable glow on all weapons to see where they are placed.
sm_weapon_spawn_list    // Display a list weapon positions and the total number of.
sm_weapon_spawn_tele    // Teleport to a weapon (Usage: sm_weapon_spawn_tele <index: 1 to MAX_SPAWNS (32)>).
sm_weapon_spawn_ang     // Displays a menu to adjust the weapon angles your crosshair is over.
sm_weapon_spawn_mov     // Move weapon. Usage: sm_weapon_spawn_mov {x|y|z} {distance}
sm_weapon_spawn_pos     // Displays a menu to adjust the weapon origin your crosshair is over.
sm_weapon_spawn_rot     // Rotate weapon. Usage: sm_weapon_spawn_rot {x|y|z|} {degree} 
```

## SourceMod
```php
sm plugins reload   // TODO comment
sm plugins refresh  // TODO comment
sm_reloadadmins // Reload admins list
```
