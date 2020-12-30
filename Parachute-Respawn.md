
Parachute respawn is used in conjunction with the above respawn mechanics. Players will respawn in the air above the respawn position with a deployed parachute.

## Mission Setup
1. Follow the steps for [Mission Setup](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#mission-setup). in any of the above sections.

## Configuration
1. Follow the steps for [Configuration](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#configuration) in any of the above sections.
2. In `Description.ext`:
    * Set the `ParachuteRespawn.aboveTerrainLevel` to the height above terrain level that players will respawn.
    * Set the `ParachuteRespawn.vehicleType` value to desired parachute's vehicle type or leave the default `rhs_d6_Parachute` value.
    * Increase the `respawnDistanceMinimum` and `respawnDistanceMaximum` to suit your spawn location.
    * Increasing these values will increase the radius players' potential spawn but allow for safer descent with more seperation.