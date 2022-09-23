ESE Contains a class of aliases for easy references to resource names, constants, etc. You can add your own aliases to ESE in your own mod using the following steps.
## Checking ESE Is Installed
To make sure your mod will work with or without ESE being installed and doesn't cause any errors, it's important to put everything to do with it in an '#ifdef' statement like the following:
```
#ifdef ESE_INSTALLED
// Your ESE additions here...
#endif
```
With this, you can ensure that none of your ESE code will get compiled if it isn't installed, and no errors should occur. (Except one potential scenario, see [this](https://github.com/NarcoMarshDev/Enforce-Script-Extensions/wiki#known-issues)