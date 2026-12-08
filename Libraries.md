Various libraries that can be used in your cutscenes, these can range from moving the player to interacting with the level.  

To include a library, you can use `local [library] = loadCelesteAsset("Assets/LuaUtils/[library]")`, where [library] is the library you want to load in lowercase.  

You can find documentation for all the libraries below.  

***WIP***

## Camera
Functions for manipulating and zooming the camera.  

### `camera.zoomTo(screenX, screenY, factor, time)`  
Zooms the camera smoothly to a point.  
  - `screenX (number)` The X position to zoom to in screen coordinates.  
  - `screenY (number)` The Y position to zoom to in screen coordinates.  
  - `factor (number)` How far to zoom in as a multiplier to the default zoom level.  
  - `time (number)` The time that it should take to reach the specified zoom level, in seconds.  

### `camera.zoomChange(screenX, screenY, factor, time)`  
Smoothly changes the zoom level and position while already zoomed.
  - `screenX (number)` The X position to move to in screen coordinates.  
  - `screenY (number)` The Y position to move to in screen coordinates.  
  - `factor (number)` How far to zoom in as a multiplier to the default zoom level.  
  - `time (number)` The time that it should take to reach the specified zoom level and position, in seconds.

### `camera.zoomSet(screenX, screenY, factor)`  
Snaps the zoom to a point.
  - `screenX (number)` The X position to zoom to in screen coordinates.  
  - `screenY (number)` The Y position to zoom to in screen coordinates.  
  - `factor (number)` How far to zoom in as a multiplier to the default zoom level. 

### `camera.zoomReturn(time)`  
Returns the zoom to default over a set time.  
  - `time (number)` The time that it should take to return the zoom.  

### `camera.zoomReset()`  
Snaps the zoom to the default level.

## Util
Miscellaneous utilities for getting values.  

***UNDER CONSTRUCTION***