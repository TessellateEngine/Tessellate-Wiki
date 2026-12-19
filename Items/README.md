# Items

This section lists item definitions currently present in Tessellate's content assets.

An item can represent a placeable block, a tool, or a material. The identifier is the stable namespaced ID used by the content system. Display names and stack limits below come from the JSON definitions where explicitly provided.

## Block items

| Item | Identifier |
|---|---|
| Air | `tessellate:air` |
| Grass Block | `tessellate:grass` |
| Dirt | `tessellate:dirt` |
| Stone | `tessellate:stone` |
| Glass | `tessellate:glass` |
| Sand | `tessellate:sand` |
| Cobblestone | `tessellate:cobblestone` |
| Oak Log | `tessellate:oak_log` |
| Oak Leaves | `tessellate:leaves` |
| Oak Planks | `tessellate:oak_planks` |
| Torch | `tessellate:torch` |
| Coal Ore | `tessellate:coal_ore` |
| Copper Ore | `tessellate:copper_ore` |
| Iron Ore | `tessellate:iron_ore` |
| Sapphire Ore | `tessellate:sapphire_ore` |
| Rubidium Ore | `tessellate:rubidium_ore` |

The listed block items use the `BLOCK` item type and reference their corresponding block identifier.

## Tools

| Item | Identifier | Tool type | Material |
|---|---|---|---|
| Copper Pickaxe | `tessellate:copper_pickaxe` | Pickaxe | `tessellate:copper` |
| Iron Pickaxe | `tessellate:iron_pickaxe` | Pickaxe | `tessellate:iron` |

The pickaxe definitions also contain layered texture references. Their mining statistics should be documented on dedicated tool pages once the complete material and mining rules have been verified.

## Materials

| Item | Identifier |
|---|---|
| Rubidium Ingot | `tessellate:rubidium_ingot` |

## Debug and developer content

The source includes additional entries such as Debug Bug, Debug Wand, Greener, and Thing That Goes Brrr. They are intentionally omitted from the ordinary player item list until their intended player-facing status is confirmed.

## Sources

- [Item JSON definitions](https://github.com/alert-bake/Tessellate/tree/main/app/src/main/assets/content/items)
- [Item definition schema](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/registry/ContentDefinitions.kt)
- [Item registry](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/item/ItemRegistry.kt)

**Documentation status:** Source-derived snapshot. Acquisition, use, and release availability need in-game verification.
