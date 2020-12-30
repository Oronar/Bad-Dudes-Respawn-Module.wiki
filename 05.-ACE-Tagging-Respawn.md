
An alternative configuration that uses ACE spray cans to mark respawn positions. When the configured spray can is used to spray a `Bad Dudes Respawn` tag on the ground or object the respawn position will be relocated to the tag's position.

## Mission Setup
1. Follow the steps for [Mission Setup in Basic Setup](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#mission-setup).
2. Add a red spray paint can at the starting location or to a player unit's inventory.

## Configuration
1. Follow the steps for [Configuration in Basic Setup](https://github.com/Oronar/Bad-Dudes-Respawn-Module/wiki/Basic-Setup#configuration).
2. In `Description.ext` set the `ACETaggingRespawn.active` configuration value to `1`
3. Optionally set the `ACE_Tags.BDRM_bad_dude_tag.requiredItem` configuration value to an alternative item. (e.g. `ACE_SpraypaintBlack`, `ACE_SpraypaintRed`, `ACE_SpraypaintGreen`, `ACE_SpraypaintBlue`). This item will need to be added to the mission in place of the red spray paint can.