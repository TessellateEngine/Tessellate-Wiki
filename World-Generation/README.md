# World generation

Tessellate currently defines three world-generation modes: **Default**, **Flat**, and **Debug**. The details below are derived from the current implementation and should be checked against an in-game release before being treated as version-final.

## Default worlds

Default generation runs an ordered sequence of world-generation passes. The built-in passes are sorted by priority:

| Priority | Pass | Current behavior |
|---:|---|---|
| 0 | Base | Fills the chunk with Stone. |
| 10 | Surface | Uses a 2D Perlin-noise heightmap. Surface height ranges from Y=40 to Y=80. Grass forms the surface, the four blocks below it are Dirt, and blocks above it are cleared to Air. |
| 30 | Caves | Uses 3D noise to carve caves below Y=60. |
| 40 | Structoids | Runs the registered structoid generation pass. |
| 50 | Ore | Replaces some remaining Stone with Cobblestone as the current ore placeholder. |
| 60 | Tree feature | Attempts to place Oak trees on Grass columns. |

### Surface terrain

The surface height is determined from the world seed and horizontal position. The configured height range is 40 through 80.

### Caves

Cave carving is limited to positions below Y=60. The pass uses 3D noise and replaces selected blocks with Air.

### Trees

Tree candidates are checked on Grass columns. The configured chance is 2% per candidate column. A generated tree has a 4–6 block Oak Log trunk and a 3×3 Leaves canopy near the top. The implementation handles features crossing chunk boundaries.

### Ore placeholder

The current built-in ore pass replaces Stone with Cobblestone at a configured chance of 4.5%. Despite the pass name, this is explicitly a placeholder and should not be mistaken for the final distribution of Coal, Copper, Iron, Sapphire, or Rubidium ores.

## Flat worlds

Flat generation creates a simple horizontal layer stack:

- Stone below Y=8.
- Dirt from Y=8 through Y=10.
- Grass at Y=11.
- Air above the surface.

## Debug worlds

Debug generation creates a Stone platform with a Proto Stone layer and a grid of registered blocks. This is a development/testing mode, not a normal survival-world description.

## Biomes

The current default surface generator described above does not establish a biome system. No biome entries are documented here until biome definitions and player-visible biome behavior exist.

## Sources

- [Built-in generation passes](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/worldgen/VanillaPasses.kt)
- [World-generation registry and world types](https://github.com/alert-bake/Tessellate/blob/main/core/src/main/java/com/nitrous/tessellate/worldgen/WorldGenRegistry.kt)
- [World generation definitions](https://github.com/alert-bake/Tessellate/tree/main/app/src/main/assets/content/worldgen)

**Documentation status:** Implementation-derived snapshot. Confirm behavior in the target game build before attaching a release version.
