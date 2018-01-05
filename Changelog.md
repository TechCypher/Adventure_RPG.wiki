# Changelog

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