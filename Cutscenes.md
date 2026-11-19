Utility cutscenes for specific use cases, with their arguments and requirements.  

To use, place a Lua Cutscene or Lua Talker depending on what was specified in the documentation, and fill in the augments and filename as provided.  
For the filename, paste in the path specified in the documentation for a cutscene.  
For the arguments, paste in the provided templates and replace the text with the values you want (formatted the same way as function arguments).  

Documentation for the names, requirements, and arguments of the cutscenes are provided below.  

***WIP***

---

### Custom Door
A versatile teleport door cutscene that teleports the player to a specified location on interaction (or the closet spawnpoint to the target when changing rooms)  

- Type: Lua Talker  
- Path: `Assets/LuaUtils/Cutscenes/customDoor`  
- Requirements:  
A `Cutscene Node` entity at the place you want the door to exit with a unique name.  
Due to limitations, this entity must be attached to the room that the door is in  
(place in the room with the door, set the name, and drag it to the actual exit position)
- Arguments: `node`  
    - `node (string)` The name of the cutscene node the door exits at