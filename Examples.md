# Examples of custom upgradable familiars


```lua
local CactusMod = RegisterMod("Cactus", 1);

CollectibleType.COLLECTIBLE_CACTUS = Isaac.GetItemIdByName("Cactus")
FamiliarVariant.CACTUS = Isaac.GetEntityVariantByName("Cactus")


function CactusMod:UpgradeCactus(cactus)
    local fData = cactus:GetData()
    sewingMachineMod.sewnFamiliars:customCollision(cactus, CactusMod.CactusCollision)
    if sewingMachineMod:isUltra(fData) then
        sewingMachineMod.sewnFamiliars:customKillEnemy(cactus, sewnFamiliars.CactusKill)
    end
end
function CactusMod:CactusCollision(cactus, collider)
    if collider:IsVulnerableEnemy() then
        collider:AddEntityFlags(EntityFlag.FLAG_BLEED_OUT)
    end
end
function CactusMod:CactusKill(cactus, enemy)
    local npcs = Isaac.FindInRadius(cactus.Position, 50, EntityPartition.ENEMY))
    for _, npc in ipairs(npcs) do
        npc:TakeDamage(10, 0, EntityRef(cactus), 3)
    end
end

if sewingMachineMod ~= nil then
    sewingMachineMod:makeFamiliarAvailable(FamiliarVariant.CACTUS, CollectibleType.COLLECTIBLE_CACTUS, CactusMod.UpgradeCactus)
end
```