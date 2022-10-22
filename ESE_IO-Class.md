Category: Static  
Path: [scripts/Game/ESE_IO.c](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/blob/master/scripts/Game/ESE_IO.c)

Class for file handling and other related methods.

### Overview
Todo

# Methods
Name⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ | Return⠀⠀⠀⠀⠀ | Description
| :--- | :--- | :---
ReadFileAsArray (string path, inout array\<string\> arr, int len) | int (inout) | Opens file at given path and reads contents to the passed array. Returns length of read data.
ReadSpaceDelimitedFileAsArray (string path, inout array\<string\> arr) | int (inout) | Opens file at given path and reads contents to the passed array. File entries are seperated by line and by spaces between strings in file.
ReadFileAsString (string path) | string | Opens file at given path and returns whole file contents as one string. __WIP AND CURRENTLY DISABLED BY DEFAULT__
GenerateGUID () | string | Generates a sortable random string id built out of `year + month + day + hour + min + sec + long random number`. Useful for unique client tokens. Credit to [Armazac](https://github.com/armazac) for [this code](https://github.com/ArmaOverthrow/Overthrow.Arma4/blob/main/Scripts/Game/Components/Player/OVT_PlayerIdentityComponent.c#L67).