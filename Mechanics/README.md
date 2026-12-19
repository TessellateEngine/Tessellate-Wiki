# Mechanics

This section explains gameplay systems and rules that are implemented in Tessellate.

## Mining blocks

Mining targets the block currently under the player's aim. Mining progress is updated over time using the block's hardness and the active tool's mining statistics.

Each block definition can specify:

- **Hardness:** contributes to the time required to break the block.
- **Required power:** the minimum mining power needed to harvest it normally.

When the active tool's mining power is below a block's required power, mining progresses at 10% of the otherwise effective speed. The block can still be broken, but the normal block-drop path is gated: the item drop is spawned only when the tool meets the required power or Creative insta-mine is active.

A block with zero or lower hardness is completed immediately by the mining update.

## Block drops

When a mined block is eligible to drop an item, the game looks up the item associated with that block in the item registry. If no associated item exists, no item-drop entity is created.

## Placing blocks

A placeable block item refers to an associated block definition. Placement targets the adjacent block position on the face being looked at.

Placement is rejected when the target is outside the world's bounds, when the target is already solid or transparent, or when the new block would intersect the player's bounding box.

In non-Creative play, a successful placement consumes one item from the selected stack. Creative placement does not consume the stack.

## Sources

- [Mining and placement implementation](https://github.com/alert-bake/Tessellate/blob/main/app/src/main/java/com/nitrous/tessellate/scene/WorldScene.kt)
- [Block definitions](https://github.com/alert-bake/Tessellate/tree/main/app/src/main/assets/content/blocks)
- [Item definitions](https://github.com/alert-bake/Tessellate/tree/main/app/src/main/assets/content/items)

**Documentation status:** Implementation-derived snapshot. Player-facing controls and exact release behavior should be verified in-game.
