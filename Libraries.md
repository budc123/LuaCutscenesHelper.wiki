This mod provides various libraries that can be used in your cutscenes, these can range from moving the player to interacting with the level.

To include a library, you can use `local [library] = loadCelesteAsset("Assets/LuaUtils/[library]")`
To use a function from a library, just use `[library].[function]()`

An example cutscene using some functions included in this mod
```lua
   local camera = loadCelesteAsset("Assets/LuaUtils/camera")

   function onBegin()
    disableMovement()
    say("MY_CUTSCENE_INTO")

    camera.zoomTo(100, 50, 3, 2)
    say("MY_CUTSCENE_ZOOM")

    camera.zoomChange(150, 50, 3, 2)
    say("MY_CUTSCENE_RESPONSE")

    camera.zoomChange(0, 0, 1, 2)
   end

   function onEnd(room, wasSkipped)
    enableMovement()
    camera.ResetZoom()
   end
```