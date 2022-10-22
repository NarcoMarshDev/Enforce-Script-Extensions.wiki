Welcome to the Enforce-Script-Extensions wiki!

See all topics and classes on the right hand side
# Getting Started
- [Setting Up ESE](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/Setting-Up-ESE)
    - [Adding Custom Aliases In Your Mod](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/Adding-Custom-Aliases-In-Your-Mod)
- Function Library Classes
    - [ESE - Generic methods](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE-Class)
    - [ESE_Entities - Manipulating and managing entities](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_Entities-Class)
    - [ESE_IO - File handling and other IO](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_IO-Class)
    - [ESE_Math - New math methods and constants](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_Math-Class)
    - [ESE_Aliases - Collection of resource name aliases](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_Aliases-Class)
- Collections
    - [ESE_Queue\<T\>](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_Queue-Class)
    - [ESE_DynamicQueue\<T\>](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_DynamicQueue-Class)
    - [ESE_Stack\<T\>](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_Stack-Class)
    - [ESE_DynamicStack\<T\>](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki/ESE_DynamicStack-Class)

# Known Issues
- Uniform and equipment aliases are currently missing
- Modded core classes and custom core data types under `ESE_EXPERIMENTAL` are currently broken, and will crash the workbench on restart even if it compiles without any errors. (This will unfortunately probably stay this way unless we get support for it on the engine side)
- If you try to add a custom alias in a file that alphabetically appears before `!ESE_Config.c` it will not work due to the config #define statements not yet being run at compile time. (Highly unlikely with any normal naming scheme)
- `ESE_Entities.RestoreMaterial()` will sometimes restore to the wrong variant of the passed entity, for example burlap sandbag walls always restoring to plastic ones.