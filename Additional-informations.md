The only global variable used by Sewing Machine is `Sewn_API`. You can easily check if the player has the mod enable with :
```lua
if Sewn_API then
    -- Sewing Machine is enabled
end
```

## Storing data in Sewing Machines

You can store data in any entities in the game with :
```lua
local data = entity:GetData()
data.x = y
```
For players, familiars and every entities with the flag "FLAG_PERSISTENT" data are persistent between rooms. For others they get reset on new rooms.

Slot machines, and so Sewing Machine, aren't persistent so if you try to store data they will get reset on new rooms. Sometimes you'll need to store things in the machine, for example when Guppy's Hairball enter the machine the mod store it state, so when the player get it back it has the appropriate state.

Sewing Machines have a special variable which is not reset on new rooms, you can access it with :
```lua
local mData = machine:GetData().SewingMachineData
```
The variable `SewingMachineData` is persistent and will not get reset on new rooms.

## Useful variables

**Sewn_noUpgrade** : Prevent the familiar from upgrades. It store `Sewn_API.Enums.NoUpgrade`, see [NoUpgrade enum](https://github.com/valentinLampriere/Isaac_Sewing-Machine/wiki/API-functions-and-enums#noupgrade)
```lua
local fData = familiar:GetData()
fData.Sewn_noUpgrade = Sewn_API.Enums.NoUpgrade.NONE -- Default, do not prevent upgrades
fData.Sewn_noUpgrade = Sewn_API.Enums.NoUpgrade.MACHINE -- Prevent from machine upgrades
fData.Sewn_noUpgrade = Sewn_API.Enums.NoUpgrade.TEMPORARY -- Prevent from temporary upgrades
fData.Sewn_noUpgrade = Sewn_API.Enums.NoUpgrade.ANY -- Prevent from both upgrades types
```

**Sewn_upgradeLevel** : Store the actual level (permanent level) of a familiar
```lua
local fData = familiar:GetData()
print(fData.Sewn_upgradeLevel)
```

**Sewn_upgradeLevel_temporary** : Store the temporary level of a familiar
```lua
local fData = familiar:GetData()
print(fData.Sewn_upgradeLevel_temporary)
```