BDRM provides a vehicle respawn system with two respawn mechanics: starting location and marker. In both setups vehicles will respawn when destroyed or when abandoned by players via an ACE interact action.

# Starting Location Respawn
In this setup vehicles will respawn in the position they were in at the start of the mission. Note that vehicles will respawn _exactly_ where they started and there is currently no safety mechanism to prevent collisions. The starting area should be open and kept clear of obstructions.

## Mission Setup
1. Follow the steps for [Mission Setup in Basic Setup](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#mission-setup).
2. For each vehicle that should respawn when destroyed, edit the vehicle and in the init box call the registration function show in the examples below.
    * This function has an optional parameter to provide an init function that will be executed on the original vehicle and all respawns.
```
[this] call BDRM_fnc_registerVehicleRespawn;
```
```
_vinit = { 
    if(!isServer) exitWith {}; 
    _this addWeaponCargoGlobal ["arifle_AK12_F", 1]; 
};
[this, _vinit] call BDRM_fnc_registerVehicleRespawn;
```

## Configuration
1. Follow the steps for [Configuration in Basic Setup](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#configuration).
2. In `Description.ext`:
    * Set the value for `VehicleRespawn.respawnTime` to the number of seconds before a destroyed vehicle will be respawned.
    * Setting the value for `VehicleRespawn.invulnerabilitySafety` to `1` will make all registered vehicles and their respawns invulnerable to damage until entered by a player. 
    * Setting the value for `VehicleRespawn.deleteWrecks` to `1` will delete wrecks of destroyed vehicles when they are respawned. Note that all wrecks will be deleted if within 100 meters of the respawn location even if set to `0`.

# Marker Respawn
In this setup vehicles will respawn in a safe position around a configured marker. The marker's position can be updated be actions added to objects such as flag poles at various stages in a mission.

## Mission Setup
1. Follow the steps for Mission Setup in Starting Location setup above.
2. In Eden add a marker with the name of the value indicated by the `VehicleRespawn.respawnMarkerName` configuration value in `Description.ext`. By default this value is `bdrm_respawn_vehicle`. This marker should be placed in a large open area near the starting location of the mission.
3. Add a distinguishable object such as a flag pole at each point that will be a respawn location in Eden.
4. Edit each flag object and in the init field of each execute the script shown in the examples below.
    * This script has two required for the object and the respawn position, and three optional arguments for the name of the action, activation distance, and a texture to use as a flag if the object is a flag pole.
    * `[this, "Claim vehicle depot", 25, ""]` are the default values
    * The last argument is a texture that the flag will be set to when activated. When omitted or set to "" the flag texture will not change.
    * If the flag pole is not centered in an ideal location to spawn vehicles (large open areas such as a field or courtyard) then the position of a better area should be provided in the second argument. Adding a marker to the map to retrieve the position easily is ideal for this.
    * The action can be added to the same flag pole object as used in the player respawn system.

## Configuration
1. Follow the steps for Configuration in Starting Location setup above.
2. In `Description.ext`:
    * Set `VehicleRespawn.markerActive` to `1`
    * Set `VehicleRespawn.respawnOnMarkerPositionUpdate` to `1` if registered vehicles that have not yet been moved by a player should respawn at a new respawn location when it is captured.
    * Set `VehicleRespawn.respawnDistanceMinimum` and `VehicleRespawn.respawnDistanceMaximum` to define the range vehicles should spawn in the the set respawn position. These values will have to be tuned to each respawn position's available space.


```
[this, getPos this] execVM "bdrm\scripts\helpers\addSetVehicleRespawnPositionAction.sqf";
```
```
[this, getPos this, "Claim vehicle depot", 25, "bdrm\assets\bad_dudes_head.paa"] execVM "bdrm\scripts\helpers\addSetVehicleRespawnPositionAction.sqf";
```
```
[this, getMarkerPos "secondVehicleSpawnLocation"] execVM "bdrm\scripts\helpers\addSetVehicleRespawnPositionAction.sqf";
```