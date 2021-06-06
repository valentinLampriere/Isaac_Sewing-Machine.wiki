Sewing machine add special callbacks and functions which works for familiars.
Those callbacks allows you to upgrade your familiars easily, but they aren't required at all.

Those functions have to be called once when the familiar is upgraded.

Note : Every of those function have a `familiar` parameter. This correspond to the EntityFamiliar of the familiar you want to apply the callback.

## Stats up
Those functions have been made for vanilla familiars. You probably don't need them, but they exist.

### Tears Up
Reduce the FireCooldown of the familiar by the given bonus after it fires.

`sewingMachineMod.sewnFamiliars:setTearRateBonus(familiar, bonus)`
* `bonus` [integer] : The fire rate bonus in frames.


### Damage Up
Increase tears (and lasers) damage for the given familiar.

`sewingMachineMod.sewnFamiliars:setDamageTearMultiplier(familiar, multiplier)`
* `multiplier` [number] : A damage multiplier which will be applied on tears fired.


## Special callbacks

Those functions can be used to run special functions depending on events, just like the game did.

Given functions will always receive the familiar as the first parameter. Some of those functions can have additional parameters.

### Fire Tear callback

Called when the familiar fire a tear (or a laser)

Arguments :

*`tear` [EntityTear] : the tear which have been fired.

`sewingMachineMod.sewnFamiliars:customFireInit(familiar, functionName)`


### Tear collision callback

Called when a tear which came from this familiar collide with another entity.

Arguments :

*`tear` [EntityTear] : the tear which has collide.

*`collider` [Entity] : the collider of the tear.

`sewingMachineMod.sewnFamiliars:customTearCollision(familiar, functionName)`


### Tear fall callback

Called when a tear which came from this familiar fall to the ground

Arguments :

*`tear` [EntityTear] : the tear which has fall.

`sewingMachineMod.sewnFamiliars:customTearFall(familiar, functionName)`


### Animation callback

Called while the given animation name is played.

`sewingMachineMod.sewnFamiliars:customAnimation(familiar, functionName, animation_s)`

*`animation_s` [string or array of strings] : The animation name (or animation names) which will trigger the function.


### Update callback

Called every frames. Basically the same as `MC_FAMILIAR_UPDATE`.

`sewingMachineMod.sewnFamiliars:customUpdate(familiar, functionName)`


### Collision callback

Called when this familiar collide with another entity. Basically the same as `MC_PRE_FAMILIAR_COLLISION`.

Arguments :

*`collider` [Entity]: the entity it collide with.

`sewingMachineMod.sewnFamiliars:customCollision(familiar, functionName)`


### New Room callback

Called when the player enter a new room. Basically the same as `MC_POST_NEW_ROOM`.

Arguments :

*`room` [Room]: The room you enter one. Basically the same as `Game():GetRoom()`

`sewingMachineMod.sewnFamiliars:customNewRoom(familiar, functionName)`


### Cache callback

Called when the game evaluate the cache of the familiar's player. Called on `MC_EVALUATE_CACHE` but you can't specify a CacheFlag here.

Arguments :

*`cacheFlag` [CacheFlag]: The current evaluated cache.

`sewingMachineMod.sewnFamiliars:customCache(familiar, functionName)`


### Clean room callback

Called when the player clear a room.

`sewingMachineMod.sewnFamiliars:customCleanAward(familiar, functionName)`


### Player hit callback

Called when the familiar's player get hit.

Arguments :

*`damageSource` [EntityRef] : The source of the damage.

*`damageAmount` [integer] : The amount of damage the player takes.

*`damageFlags` [integer] : The damage flag.

`sewingMachineMod.sewnFamiliars:customPlayerTakeDamage(familiar, functionName)`


### Hit enemy callback

Called when the familiar hit an enemy.

Arguments :

*`entity` [Entity] : The enemy which takes damage.

Return : false to ignore the damage

`sewingMachineMod.sewnFamiliars:customHitEnemy(familiar, functionName)`


### Kill enemy callback

Called when the familiar kill an enemy

Arguments :

*`entity` [Entity] : The enemy which dies.

`sewingMachineMod.sewnFamiliars:customKillEnemy(familiar, functionName)`


### Enemy death callback

Called when an enemy dies (independently from this familiar)

Arguments :

*`entity` [Entity] : The enemy which dies.

*`source` [EntityRef] : The source of the death.

`sewingMachineMod.sewnFamiliars:customEnemyDies(familiar, functionName)`


## Prevent a familiar from upgrades

To prevent a familiar to be upgradable (for exemple for copy familiar of King Baby)

`familiar:GetData().Sewn_noUpgrade = true`