# ESE_Entities class
Category: Static  
Path: [scripts/Game/ESE_Entities.c](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/blob/master/scripts/Game/ESE_Entities.c)

ESE static methods for handling entities. Versions of these may appear on a modded `IEntity` class in the future, if this happens it will be mentioned here and be made obvious on the [home page](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki).

### Overview
The methods in this class primarily handle the following aspects of working with entities:
- Spawning and deleting entities
- Manipulating entities
- Entity physics and collision
- Materials and models

# Methods
Name⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ | Return⠀⠀⠀⠀⠀ | Description
| :--- | :--- | :---
GetAllChildren(IEntity ent) | array\<IEntity\> | Returns array of all child entities of a given `IEntity`, children must have `Hierarchy` component to be found by this method.
GetAllChildrenByType(IEntity ent, typename childClass) | array\<IEntity\> | Same as `GetAllChildren()` but only returns children that inherit from the given type.
DeleteEntity(IEntity ent) | void | Deletes given entity server side, replicating to all connected clients.
GetPlayerEntity(int playerId) | ChimeraCharacter | Finds player character from given player id, returns null is no entity is found.
GetLocalPlayerEntity() | ChimeraCharacter | Returns current controlled player character on local machine, returns null if no entity is found.
GetPlayerId(IEntity ent) | int | Returns integer player id from given controlled entity.
GetCurrentWeapon(ChimeraCharacter player) | BaseWeaponComponent | Returns currently equipped weapon of given player, returns null if no weapon or weapon is holstered.
HolsterCurrentWeapon(ChimeraCharacter player) | void | Sets given player's current weapon to null, holstering it or doing nothing if no weapon is equipped.
IsEntityOnScreen(IEntity ent) | bool | Checks if given entity is visible on screen on local machine, returns true if so and false if not or no valid world position for the entity is found. __WIP AND CURRENTLY DISABLED BY DEFAULT__
FetchMagazines(ChimeraCharacter char, BaseWeaponComponent wep, inout array\<MagazineComponent\> mags) | void (inout) | Finds and outputs all valid magazines matching the given weapon in the inventory of the given character into an array.
GetAllSiblings(IEntity ent, notnull inout array<IEntity> allSiblings) | void (inout) | Finds and outputs all siblings of a given entity to an array, `Hierarchy` component needed on siblings to be found. __WIP AND CURRENTLY DISABLED BY DEFAULT__