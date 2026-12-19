# Blocks

This section documents the block definitions currently present in Tessellate's content assets.

The tables below are derived from the game's JSON definitions. They describe configured properties, not a guarantee that every block has been exposed in a public release. Acquisition methods, drops, and special interactions are left undocumented until verified in-game.

## Natural and building blocks

| Block | Identifier | Hardness | Required power | Notes |
|---|---|---:|---:|---|
| Air | `tessellate:air` | 0.0 | — | Non-solid; not opaque |
| Grass Block | `tessellate:grass` | 0.6 | — | Separate top, side, and bottom textures |
| Dirt | `tessellate:dirt` | 0.5 | 0.0 | Solid, opaque block |
| Stone | `tessellate:stone` | 1.5 | 1.0 | Solid, opaque block |
| Glass | `tessellate:glass` | 0.3 | — | Transparent and non-opaque |
| Sand | `tessellate:sand` | 0.5 | — | Solid, opaque block |
| Cobblestone | `tessellate:cobblestone` | 2.0 | 1.0 | Solid, opaque block |
| Oak Log | `tessellate:oak_log` | 2.0 | 0.0 | Solid, opaque block |
| Oak Planks | `tessellate:oak_planks` | 2.0 | — | Solid, opaque block |
| Oak Leaves | `tessellate:leaves` | 0.2 | — | Transparent; configured as solid |
| Torch | `tessellate:torch` | 0.0 | — | Cross model; emits configured light level 15 |

A dash means the JSON definition does not explicitly set that value; it should not be read as a confirmed gameplay value of zero.

## Ore blocks

| Block | Identifier | Hardness | Required power |
|---|---|---:|---:|
| Coal Ore | `tessellate:coal_ore` | 2.5 | 1.0 |
| Copper Ore | `tessellate:copper_ore` | 3.0 | 1.5 |
| Iron Ore | `tessellate:iron_ore` | 3.5 | 2.0 |
| Sapphire Ore | `tessellate:sapphire_ore` | 4.0 | 2.5 |
| Rubidium Ore | `tessellate:rubidium_ore` | 4.5 | 3.0 |

## Other namespaces

The source also contains prototype and developer/debug content. These are not listed as ordinary player-facing blocks here because their availability and intended use need separate confirmation.

## Sources

- [Block JSON definitions](https://github.com/alert-bake/Tessellate/tree/main/app/src/main/assets/content/blocks)
- [Block definition schema](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/registry/ContentDefinitions.kt)
- [Block registry](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/world/BlockRegistry.kt)

**Documentation status:** Source-derived snapshot. Gameplay behavior and release availability still need in-game verification.
