# ESE class
Category: Static  
Path: [scripts/Game/ESE.c](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/blob/master/scripts/Game/ESE.c)

Base class for generic ESE static methods that don't fit into more specific classes.

### Overview
Most of the methods in this class are here because they either are unsuited to any other ESE class, or are shortened quality of life methods to help reduce the number of long one-liners like `GetGame().GetPlayerManager().GetPlayerIdFromControlledEntity(IEntity ent);` instead making them `ESE.GetPlayerId(IEntity ent)`

# Methods
Name⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ | Return⠀⠀⠀⠀⠀ | Description
| :--- | :--- | :---
GetAllChildren(IEntity ent) | array\<IEntity\> | Returns array of all child entities of a given `IEntity`, children must have `Hierarchy` component to be found by this method.
GetAllChildrenByType(IEntity ent, typename childClass) | array\<IEntity\> | Same as `GetAllChildren()` but only returns children that inherit from the given type.