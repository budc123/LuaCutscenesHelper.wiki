Examples cutscenes for how to use the functions this mod includes.  

All of these are free to use and modify for any of your own maps/cutscenes!

***WIP***

---

Basic camera zooming.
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