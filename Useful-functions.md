## Make your familiar upgradable

Make the familiar available for the Sewing Machine. This is the only function which is required.
This function have to be called only once. After it is called, the given familiar will be ready to be upgraded (even if you didn't set upgrades).
It works as other familiars, with two (and only two) upgrades.

`sewingMachineMod:makeFamiliarAvailable(familiarVariant, collectibleID, _function)`
* `familiarVariant` [integer]: The Variant of the familiar which will be upgradable
* `collectibleID` [integer]: The ID of the collectible which be displayed in the machine.
* `_function` [function]: (Optional) The function which will be called right after the familiar is upgraded.


## Check if a familiar is upgraded

Check if a familiar is upgraded as SUPER (gold crown)

`sewingMachineMod:isSuper(fData)`
* `fData` [userdata] : Userdata of the familiar (get with familiar:GetData())


Check if a familiar is upgraded as ULTRA (diamond crown)

`sewingMachineMod:isUltra(fData)`
* `fData` [userdata] : Userdata of the familiar (get with familiar:GetData())


## EID Compatibility : Add description to familiars

Add a description for familiars upgrades

`sewingMachineMod:AddDescriptionsForFamiliar(familiarVariant, firstUpgrade, secondUpgrade, color, optionalName)`
* `familiarVariant` [integer] : The Variant of the familiar which will be upgradable
* `firstUpgrade` [string] : The text of the first upgrade. EID markups can be used.
* `secondUpgrade` [string] : The text of the second upgrade. EID markups can be used.
* `color` [table] : (Optional) A table which stores three values as {Red, Green, Blue}. Default is white. Note there is an option from MCM which disable this
* `optionalName` [string] : (Optional) The name which will be displayed as the title of the description. Default is the collectible name.


## Handle crowns

Hide or show the crown of a familiar

`sewingMachineMod:hideCrown(familiar, hideCrown)`
* `familiar` [EntityFamiliar] : The familiar 
* `hideCrown` [boolean] : (optional) True to hide the crown, false otherwise. Default is true


Add an offset to the crown for a specific familiar, like so it's possible to choose where the crown will be displayed

`sewingMachineMod:addCrownOffset(familiar, offset)`
* `familiar` [EntityFamiliar] : The familiar 
* `hideCrown` [Vector] : The offset position of the crown


## Commands

The mod also have a command which allows you to ~~cheat~~ upgrade quickly your familiars for testing purpose.

The command works as :
`sewn up [super/ultra/[none]]`

It upgrades every familiars. Depending on the parameter (none, super, ultra) the command will work as :
* [none] : When the isn't parameters after `sewn up`, every familiars will be upgraded once, from normal to super or super to ultra.
* [super] : Every familiars will be upgraded to super, unless they were already super or ultra.
* [ultra] : every familiar will be upgraded to ultra, no matter their initial levels.