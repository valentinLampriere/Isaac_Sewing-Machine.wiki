# Sewing Machine Mod Callbacks

## How to use Sewing Machine mod callbacks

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


***


## The Callbacks

All those callbacks are accessible with :
```lua
Sewn_API.Enums.ModCallbacks.[Name of the callback]
```

***

### POST_MACHINE_UPDATE
**Description :**

Called each frames for each machines in the room.

**Function argument(s) :**

[Entity] : the slot machine

**Optional argument(s) :**

[number] : the slot machine variant. It will only be called for this machine variants (default : -1)
[boolean] : Does the callback should be called when the machine is broken ? (default : false)

***

### POST_PLAYER_TOUCH_MACHINE
**Description :**

Called when a player touch a machine. This is not called only once the player touch the machine, as long as the player is close enough to the machine the function is called.

**Function argument(s) :**

[EntityPlayer] : the player who touch the machine
[Entity] : the slot machine which is touched by the player

**Optional argument(s) :**

[number] : the slot machine variant. It will only be called for this machine variants (default : -1)

***

### POST_MACHINE_DESTROY
**Description :**

Called when a machine broke.

**Function argument(s) :**

[Entity] : the slot machine which broke

**Optional argument(s) :**

[number] : the slot machine variant. It will only be called for this machine variants (default : -1)

**Return value :**

Returning true remove pickups which spawn by default from the machine. Returning false spawn pickups.
The last function to be called wins

***

### POST_TEAR_INIT
**Description :**

Called on the first frame of a tear. The original "POST_TEAR_INIT" is broken, this one does the same thing but everything is set properly here.

**Function argument(s) :**

[EntityTear] : the tear

***

### POST_FAMILIAR_FIRE_TEAR
**Description :**

Called when a familiar fire a tear.

**Function argument(s) :**

[EntityFamiliar] : the familiar who fire
[EntityTear] : the fired tear

**Optional argument(s) :**

[FamiliarVariant] : Familiar Variant so it is called only for the specified familiar
[FamiliarLevelFlag] : A flag which correspond to the level of the familiar. The function will be called as long as the familiar level match this flag 


***

### POST_LASER_INIT
**Description :**

Called on the first frame of a laser. The original "POST_LASER_INIT" is broken, this one does the same thing but everything is set properly here.

**Function argument(s) :**

[EntityLaser] : the fired laser


***

### POST_FAMILIAR_FIRE_LASER
**Description :**

Called when a familiar fire a laser.

**Function argument(s) :**

[EntityFamiliar] : the familiar who fire
[EntityLaser] : the fired laser

**Optional argument(s) :**

[FamiliarVariant] : Familiar Variant so it is called only for the specified familiar
[FamiliarLevelFlag] : A flag which correspond to the level of the familiar. The function will be called as long as the familiar level match this flag 


***

### POST_FAMILIAR_TEAR_UPDATE
**Description :**

Called each frames when a familiar tear is updated.

**Function argument(s) :**

[EntityFamiliar] : the familiar who fire
[EntityLaser] : the fired laser

**Optional argument(s) :**

[FamiliarVariant] : Familiar Variant so it is called only for the specified familiar
[FamiliarLevelFlag] : A flag which correspond to the level of the familiar. The function will be called as long as the familiar level match this flag


***

### GET_LOSE_COLLECTIBLE
**Description :**

Called when a player get or lose a collectible. Note the collectible has to be set.

**Function argument(s) :**

[EntityPlayer] : the player who get/lose the item
[boolean] : true if he get the item, false if he lose it

**Required argument(s) :**

[CollectibleType] : The ID of the collectible


***

### GET_LOSE_TRINKET
**Description :**

Called when a player get or lose a trinket. Note the trinket has to be set.

**Function argument(s) :**

[EntityPlayer] : the player who get/lose the trinket
[boolean] : true if he get the trinket, false if he lose it

**Required argument(s) :**

[TrinketType] : The ID of the 


***

### PRE_GET_FAMILIAR_FROM_SEWING_MACHINE
**Description :**

Called after a player touch a Sewing Machine to get a familiar from the machine.
At this point the familiar does not exist.

**Function argument(s) :**

[Entity] : The sewing machine
[EntityPlayer] : The player who try to retrieve the familiar back
[FamiliarVariant] : The variant of the familiar in the machine
[FamiliarLevel] : The actual level of the familiar in the machine
[boolean] : True if the player try to get the familiar back with an upgrade, false otherwise. It can be false when the player get the familiar back with Pin Cushion

**Optional argument(s) :**

[FamiliarVariant] : Familiar Variant so it is called only for the specified familiar

**Return value :**

Return true to prevent from upgrading the familiar
