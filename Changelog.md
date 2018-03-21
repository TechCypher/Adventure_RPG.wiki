# Changelog

## 21/03/18 - Major Update
### Fixes
- UI now scales to screen correctly
- Map does not tear as often
- Coordinates now update when the player is moving
- Fixed issue when moving between areas and the player is destroyed and then created again - all of the areas are in the same scene now
-  Fixed a bug where the player can get stuck on random objects and connot move. Fixed by changing the hitbox on the player. If the bug is recreated, the user can use a predefined keybinds to move the player to a default location or load the last save game state.
- Fixed a bug where the shop would keep loading when the player exits because the trigger is still active as the player hasn't moved outside of the area

### Added
- NPC's
- Extra Areas
- Triggers and keybindings to move between areas
- Ability to save and load the game
- New scripts to move between areas, controlling NPC's and managing the UI system
- Keybindings for saving and loading the game
- Shop (WIP)

### Need to fix
- The NPC's can easily move the player around the map
- The NPC's can move off the edge of the map because they are not colliding with the map bounds

### Things to add in next versions
- Dialogue and quest systems
- Health and XP
- Inventory
- Music
- Skills
- Shop and currency
- More settings and ability to add or edit keybindings
- Enemies and attacking mechanisms

## 05/01/18 - New Area & Bug fixes
### Fixes
- Changed Camera clear flag option to don't clear in an attempt to stop map tearing
- Fixed player speed
- Player now shows on main camera

### Added
- Coordinate update script for the minimap coordinates
- New Area

### Removed
- Camera Control Class - no longer need because both cameras are child of the main player

### Need To Fix
- Pause Menu
- Make boundaries so that the map doesn't mess up - the map currently tears


## 03/01/18 - Set up game
### Added
- Box collider to player so it can collide with map objects
- Added prefabs for the UI system
- Added a script to control the camera so it can follow the player
(already made in another project)
- Added my Game Manager script to allow the game to be paused, loaded
and saved
- Added basic UI menu and a button manager so that the buttons can
activate events (Button manager already made in another of my projects)
- Added basic minimap

### Things to fix
- Player speed
- Player not showing during gameplay on main camera but shows on minimap
camera
- Make a script to update the coordinates
- Make new areas and create a script to move between them

## 01/01/18
Cloned new project because old version scripts corrupted