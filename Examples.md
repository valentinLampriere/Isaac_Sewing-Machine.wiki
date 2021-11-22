# Examples of custom upgradable familiars


```lua
local CactusMod = RegisterMod("Cactus", 1);

CactusMod.CollectibleID = Isaac.GetItemIdByName("Cactus")
CactusMod.FamiliarVariant = Isaac.GetEntityVariantByName("Cactus")


-- Default cactus behaviour
function CactusMod:CactusUpdate(cactus)
    if cactus.FrameCount % 60 == 0 then
        Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.PLAYER_CREEP_GREEN, 0, cactus.Position, Vector(0, 0), cactus)
    end
end
-- Cactus behaviour when upgraded (super and ultra)
function CactusMod:CactusUpdateUpgraded(cactus)
    if cactus.FrameCount % 90 == 0 then
        local amountOfTears = 6
        if Sewn_API:IsUltra(cactus:GetData()) then
            amountOfTears = 10
        end
        for i = 1, amountOfTears  do
            local velocity = Vector(6, 6)
            velocity = velocity:Rotated((360 / amountOfTears ) * i)
            local tear = Isaac.Spawn(EntityType.ENTITY_TEAR, TearVariant.BLOOD, 0, position, velocity, cactus)
        end
    end
end

-- Cactus get out of Sewing Machine
function CactusMod:CactusGetFromMachine(cactus, player, sewingMachine, isUpgraded, newLevel)
    if isUpgraded and newLevel == Sewn_API.Enums.FamiliarLevel.ULTRA then
        Isaac.Spawn(EntityType.ENTITY_FAMILIAR, FamiliarVariant.BLUE_SPIDER, 0, cactus.Position, Vector(0, 0), cactus)
    end
end

-- On new room for Ultra cactus
function CactusMod:CactusNewRoom(cactus)
    local sprite = cactus:GetSprite()
    sprite:Play("Dance", true)
end

CactusMod:AddCallback(ModCallbacks.MC_FAMILIAR_UPDATE, CactusMod.CactusUpdate, CactusMod.FamiliarVariant)
if Sewn_API then

    Sewn_API:MakeFamiliarAvailable(CactusMod.FamiliarVariant, CactusMod.CollectibleID)

    Sewn_API:AddFamiliarDescription(
        CactusMod.FamiliarVariant,
        "Fire tears in all directions every 3 seconds",
        "Fire more tears every 3 seconds#Dance when clearing a room"
    )

    Sewn_API:AddCallback(Sewn_API.Enums.ModCallbacks.FAMILIAR_UPDATE, CactusMod.CactusUpdateUpgraded, CactusMod.FamiliarVariant)
    Sewn_API:AddCallback(Sewn_API.Enums.ModCallbacks.POST_GET_FAMILIAR_FROM_SEWING_MACHINE, CactusMod.CactusGetFromMachine, CactusMod.FamiliarVariant)
    Sewn_API:AddCallback(Sewn_API.Enums.ModCallbacks.POST_FAMILIAR_NEW_ROOM, CactusMod.CactusNewRoom, CactusMod.FamiliarVariant, Sewn_API.Enums.FamiliarLevelFlag.FLAG_ULTRA)
end
```