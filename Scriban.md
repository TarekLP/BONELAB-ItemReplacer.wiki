# 1 - How to use the properties

By default, properties of the Crate for the Spawnable being spawned are imported. What that means is you can access any property of that crate just by writing the properties name. 

For example: 
```
{{ tags | array.contains `NPC` }}
```

# 2 - Types

## 2.1 - Crate

Crates hold the actual spawnable.

### `type` (type: `CrateType`)

This property provides what kind of Crate is it. Available values: `Spawnable`, `Avatar`, `Level`, `VFX`

### `barcode` (type: `string`)

This is a unique identifier for the Crate, no other Crate can have the same one

### `title` (type: `string`)

This is the title of the Crate. This is intended to be shown in for example the Spawn Gun

### `description` (type: `string`)

This is the description of the Crate. This is intended to be shown in for example the Spawn Gun

### `redacted` (type: `boolean`)

Whether or not the Crate should be accessible to the player.

### `unlockable` (type: `boolean`)

Whether or not the Crate can be unlocked by the player. (using the Gacha Machine)

### `tags` (type: `array<string>`)

This is a list of tags (strings/text). Tags are usually intended to mark their core functionality. For example NPCs usually have the tag `NPC`.

### `bone_tags` (type: `array<BoneTag>`)

This is a list of Bone Tags. BoneTags provide references to things like the Player.

### `pallet` (type: `Pallet`)

This is the Pallet that contains the crate.

## 2.2 - Pallet

Pallets contain the information about the mod, they also hold all of the crates

### `barcode` (type: `string`)

This is a unique identifier for the Pallet, no other Pallet can have the same one

### `title` (type: `string`)

This is the title of the Pallet. This is intended to be shown in for example the Spawn Gun

### `description` (type: `string`)

This is the description of the Pallet. This is intended to be shown in for example the Spawn Gun

### `author` (type: `string`)

This property has the author of the Pallet. This can be used to filter pallets by author in the Spawn Gun

### `redacted` (type: `boolean`)

Whether or not the Pallet should be accessible to the player.

### `unlockable` (type: `boolean`)

Whether or not the Pallet can be unlocked by the player.

### `tags` (type: `array<string>`)

This is a list of tags (strings/text). Tags are usually intended to mark their core functionality. For example NPCs usually have the tag `NPC`.

### `version` (type: `string`)

This is the version of the Pallet.

### `sdk_version` (type: `string`)

This is the version of the MarrowSDK.

### `crates` (type: `array<Crate>`)

This is a list of Crates that the Pallet contains.

### `change_logs` (type: `array<ChangeLog>`)

This is a list of ChangeLogs. The array contains a ChangeLog for each version, if provided by the mod creator.

### `data_cards` (type: `array<DataCard>`)

This is a list of DataCards. DataCards contain music and ambience tracks and/or BoneTags (BoneTag = DataCard)

### `dependencies` (type: `array<string>`)

This is a list of dependencies.

## 2.3 - ChangeLog

A ChangeLog provides details about what was changed in a provided version

### `title` (type: `string`)

This is the title of the ChangeLog.

### `version` (type: `string`)

This is the version that the ChangeLog is for

### `text` (type: `string`)

This is the text. It contains the actual list of changes in the version, if provided by the mod creator

## 2.4 - DataCard/BoneTag

DataCard and BoneTag are basically the same. DataCards contain music and ambience tracks and/or BoneTags

### `barcode` (type: `string`)

This is a unique identifier for the DataCard, no other DataCard can have the same one

### `title` (type: `string`)

This is the title of the DataCard.

### `description` (type: `string`)

This is the description of the DataCard.

### `redacted` (type: `boolean`)

Whether or not the DataCard should be accessible to the player.

### `unlockable` (type: `boolean`)

Whether or not the DataCard can be unlocked by the player.

