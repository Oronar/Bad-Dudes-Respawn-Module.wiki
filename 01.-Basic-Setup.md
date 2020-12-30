## Mission Setup
1. Copy the `bdrm` folder to your mission's root directory.
2. Copy the `Description.ext`, `initPlayerLocal.sqf` and `initServer.sqf` files to your mission's root directory.
    * Note if you already have any of these files for your mission you will need to merge the contents instead.
3. In Eden add a marker to your mission with the variable name for the players' side.
    * `respawn_west` for BLUFOR
    * `respawn_east` for REDFOR
    * `respawn_guerrila` for GREENFOR
    * `respawn_civilian` for civilians
    * Note that this marker should be placed at the mission start or an alternative safe location. It determines where dead/spectating players will be located until they respawn.

## Configuration
1. In `Description.ext` locate the `sideRespawnMarkerName` value and set it to the respawn marker set in Basic Setup (e.g. `respawn_west`, `respawn_east` etc.)
    * Note the default value is `respawn_west` and does not need to be changed if players are BLUFOR.