# Sewing Machine Mod Callbacks

**Sewing Machine** Mod has callbacks you can use to run code depending on events.
To register a callback you can use this function :
```lua
Sewn_API:AddCallback(callbackId, functionToCall, familiarVariant, levelFlag, ...)
```
`Sewn_API.AddCallback` takes several arguments as :
* [Sewn_API.Enums.ModCallbacks] : The Callback id
* [function] : the function which will be called
* [number] (optional) : A familiar variant, specify this so the callback will only be called for this familiar. If it is not set it will be called for every familiars
* [Sewn_API.Enums.FamiliarLevelFlag] (optional) : Specify the level of the familiar, the function will be called only for the familiar with this level. By default it is `Sewn_API.Enums.FamiliarLevelFlag.FLAG_SUPER | Sewn_API.Enums.FamiliarLevelFlag.FLAG_ULTRA`, so it is called only for upgraded familiars
* [...] : Aditional arguments depending on callbacks