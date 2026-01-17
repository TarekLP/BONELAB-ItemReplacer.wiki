# 1 - How to use the properties

By default, properties of the crate for the spawnable being spawned are imported. What that means is you can access any property of that crate just by writing the properties name. For example `{{ tags | array.contains ``NPC`` }}` (replace `` with `).

# 2 - Types

## 2.1 - Crate

Crates hold the actual spawnable.

### `Type` (type: `CrateType`)

This property provides what kind of crate is it. Available values: `Spawnable`, `Avatar`, `Level`, `VFX`

### `Barcode` (type: `string`)

This is a unique identifier for the crate, no other crate can have the same one

### `Title` (type: `string`)

This is the title of the crate. This is intended to be shown in for example the Spawn Gun

### `Description` (type: `string`)

This is the description of the crate. This is intended to be shown in for example the Spawn Gun

### `Redacted` (type: `boolean`)

Whether or not the crate should be accessible to the player.

### `Unlockable` (type: `boolean`)

Whether or not the crate can be unlocked by the player. (using the Gacha Machine)

### `Tags` (type: `array<string>`)

This is a list of tags (strings/text). Tags are usually intended to mark their core functionality. For example NPCs usually have the tag `NPC`.

### `BoneTags` (type: `array<BoneTag>`)

This is a list of Bone Tags.

### `Pallet` (type: `Pallet`)

This is the pallet that contains the crate.

## 2.2 - Pallet

### `Barcode` (type: `string`)

This is a unique identifier for the pallet, no other pallet can have the same one

### `Title` (type: `string`)

This is the title of the pallet. This is intended to be shown in for example the Spawn Gun

### `Description` (type: `string`)

This is the description of the pallet. This is intended to be shown in for example the Spawn Gun

### `Author` (type `string`)

This property has the author of the pallet. This can be used to filter pallets by author in the Spawn Gun

### `Redacted` (type: `boolean`)

Whether or not the pallet should be accessible to the player.

### `Unlockable` (type: `boolean`)

Whether or not the pallet can be unlocked by the player.

### `Tags` (type: `array<string>`)

This is a list of tags (strings/text). Tags are usually intended to mark their core functionality. For example NPCs usually have the tag `NPC`.

# WIP