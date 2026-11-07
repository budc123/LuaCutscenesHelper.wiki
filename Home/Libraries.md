This mod provides various libraries that can be used in your cutscenes, these can range from moving the player to interacting with the level.  

To include a library, you can use `local [library] = loadCelesteAsset("Assets/LuaUtils/[library]")`.  
To use a function from a library, just use `[library].[function]()`.  

An example cutscene using some functions included in this mod.  
```lua
      local camera = loadCelesteAsset("Assets/LuaUtils/camera")

   function onBegin()
    disableMovement()
    say("MY_CUTSCENE_INTO")

    camera.zoomTo(100, 50, 3, 2)
    say("MY_CUTSCENE_ZOOM")

    camera.zoomChange(150, 50, 3, 2)
    say("MY_CUTSCENE_RESPONSE")

    camera.zoomReturn(1)
   end

   function onEnd(room, wasSkipped)
    enableMovement()
    camera.zoomReset()
   end
```

You can find documentation for all the libraries below.  

## Camera

### `camera.zoomTo(screenX, screenY, factor, time)`  
Zooms the camera smoothly to a point  
  - `screenX (number)` The X position to zoom to in screen coordinates.  
  - `screenY (number)` The Y position to zoom to in screen coordinates.  
  - `factor (number)` How far to zoom in as a multiplier to the default zoom level.  
  - `time (number)` The time that it should take to reach the specified zoom level, in seconds.  

### `camera.zoomChange(screenX, screenY, factor, time)`  
Smoothly changes the zoom level and position while already zoomed
  - `screenX (number)` The X position to move to in screen coordinates.  
  - `screenY (number)` The Y position to move to in screen coordinates.  
  - `factor (number)` How far to zoom in as a multiplier to the default zoom level.  
  - `time (number)` The time that it should take to reach the specified zoom level and position, in seconds.

### `camera.zoomReturn(time)`  
Returns the zoom to default over a set time  
  - `time (number)` The time that it should take to return the zoom  

### `camera.zoomReset()`  
Snaps the zoom to the default level
