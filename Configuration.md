# Configuration Values
* `respawnMarkerName` - variable name of marker used for respawn location
* `sideRespawnMarkerName` - variable name of the sided ARMA respawn marker
* `loadoutVariableName` - variable name used internally for saving loadouts
* `respawnDistanceMinimum` - minimum distance to search for a safe position to respawn near current respawn position
* `respawnDistanceMaximum` - maximum distance to search for a safe position to respawn near current respawn position
* `showRespawnNotification` - 1: enables notifications of respawn position updates, 0: disables
* `EnterVehicleTypeRespawn.active` - 1: enables EnterVehicleTypeRespawn, 0: disables
* `EnterVehicleTypeRespawn.vehicleType` - vehicle type used for EnterVehicleTypeRespawn
* `ParachuteRespawn.aboveTerrainLevel` - height above terrain level players will respawn
* `ParachuteRespawn.vehicleType` - vehicle class used for player parachute if `aboveTerrainLevel` is greater than 0
* `ACETaggingRespawn.active` - 1: enables ACETaggingRespawn, 0: disables;
* `ACETaggingRespawn.respawnTexture` - texture file name of tag that will be used to mark respawn location

# Vehicle Respawn Configuration Values
* `VehicleRespawn.respawnMarkerName` - variable name of marker used for vehicle respawn location
* `VehicleRespawn.respawnTime` - delay in seconds before destroyed or abandoned vehicles are respawned
* `VehicleRespawn.markerActive` - 1: use marker respawn system, 0: uses starting location respawn system
* `VehicleRespawn.respawnOnMarkerPositionUpdate` - 1: untouched vehicles will respawn at a captured location, 0: disables
* `VehicleRespawn.invulnerabilitySafety` - 1: untouched vehicles are immunue to damage for safety, 0: disables
* `VehicleRespawn.deleteWrecks` - 1: vehicle wrecks are deleted on respawn, 0: disables
* `VehicleRespawn.respawnDistanceMinimum` - minimum distance to search for a safe position to respawn near current vehicle respawn position
* `VehicleRespawn.respawnDistanceMaximum` - maximum distance to search for a safe position to respawn near current vehicle respawn position

# Configuration Notes
1. If the ARMA respawn marker (e.g. `respawn_west`) is placed at an alternate location because the mission start is not a safe location then the BDRM respawn marker should be manually created in Eden and placed at the starting location.
    * The name of this marker is controlled by the `respawnMarkerName` configuration value and is `bdrm_respawn` by default.
2. Using an object respawn setup will override the BDRM respawn marker. If the object is destroyed respawns will default to the marker location.
3. If a BDRM respawn marker is not created manually in Eden then one will be created at the position of the marker indicated by `sideRespawnMarkerName` at mission start.
4. Object Respawn (aka Box Respawn) will continue to work even if the object is loaded into a vehicle.
