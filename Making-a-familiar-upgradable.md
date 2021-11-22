# Making a familiar upgradable


***

## Set a familiar available for the **Sewing Machine**

**Sewing Machine** can work with any modded familiars as long as they have been registered.

To make a familiar available for Sewing Machine, a single function call is needed :

```lua
Sewn_API:MakeFamiliarAvailable(familiarVariantID, CollectibleID)
```

This function allows the familiar with the ID `familiarVariantID` to go in the **Sewing Machine**. It do not have any upgrades yet, upgrades can be added by linking functions to callbacks (like for the Isaac API).


***


## Setting upgrades for a familiar

**Sewing Machine** has been written to upgrade vanilla familiars. Many callbacks allow the mod to run code on events for vanilla familiars. You can use these callbacks for your modded familiars if needed (but this is not required for modded familiars).

To register a **Sewing Machine** callback you can use the function :
```lua
local function myFamiliarUpdateDefault(_, myFamiliar)
   -- Called each frames for the familiar (super and ultra)
end
local function myFamiliarUpdateUltra_, myFamiliar)
   -- Called each frames for the ultra familiar
end

Sewn_API:AddCallback(Sewn_API.Enums.ModCallbacks.FAMILIAR_UPDATE, myFamiliarUpdateDefault, familiarVariantID)
Sewn_API:AddCallback(Sewn_API.Enums.ModCallbacks.FAMILIAR_UPDATE, myFamiliarUpdateDefault, familiarVariantID,  Sewn_API.Enums.FamiliarLevelFlag.FLAG_ULTRA)
```
