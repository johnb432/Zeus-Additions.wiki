## AI Crew Behaviour

The purpose of this module is to make AI behave a bit better when crewing a vehicle.

- **Passenger dismount in combat:** Allow passengers to dismount while in combat.
- **Crew dismount in combat:** Allow crews to dismount while in combat.
- **Crew stay in immobile vehicles:** Allow crews to stay in immobile vehicles.
- **Allow AI to Turn Out:** Makes the AI able to turn out or not. If AI aren't allowed to turn out and the AI turns out, it's forced to turn back in.

## [WIP] AI Driver

The purpose of this module is to be able to give players an AI driver who's controlled directly by the player commanding the vehicle. The player doesn't have to be in the commander's slot, but must be the leader of the vehicle.

## Attack Dog

This module spawns a dog that can attack various sides.

- **Side:** The side that the dog will spawn as. Only the first one selected chronologically will be taken into account.
- **Attack:** Defines which sides the dog can attack. If none are selected, the dog will remain peaceful and won't attack anyone.
- **Search radius:** How far the dog will search for targets. The search center is the current position of the dog, which moves with the dog's movement.
- **Damage:** How much damage the dog deals. When ACE medical is enabled, it will change the slider limits to allow for more damage.
- **Disable AI Pathing:** The value is only used if the dog is peaceful. If the AI pathing is disabled, it will disable animal behaviour (see [BIS_fnc_animalBehaviour](https://community.bistudio.com/wiki/BIS_fnc_animalBehaviour))