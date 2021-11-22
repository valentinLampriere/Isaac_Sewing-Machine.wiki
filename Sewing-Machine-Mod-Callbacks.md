# Sewing Machine Mod Callbacks

**Sewing Machine** Mod has callbacks you can use to run code depending on events.
To register a callback you can use this function :
```lua
Sewn_API:AddCallback([ModCallback] callbackId, [function] functionToCall, [number] familiarVariant, [FamiliarLevelFlag] (optional), levelFlag (optional), ... additional arguments (optional))
```