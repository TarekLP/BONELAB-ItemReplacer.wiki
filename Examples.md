# 1 - Basics

This is an example that explains in detail how the Config file works.

### Example Code

```json
{
  "$schema": "https://raw.githubusercontent.com/TarekLP/BONELAB-ItemReplacer/refs/heads/master/Utilities/schema.json",
  "name": "Simple",
  "color": "#FFEA00",
  "id": "simple",
  "enabled": true,
  "categories": [
    {
      "name": "AKM",
      "enabled": true,
      "entries": [
        {
          "original": "c1534c5a-a6b5-4177-beb8-04d947756e41",
          "replacement": "Remox.RemoxsWeaponPack.Spawnable.AKM",
        }
      ]
    }
  ]
}

```

<img width="340" height="80" alt="The Button that appears in the BoneMenu" src="https://github.com/user-attachments/assets/45222f17-1215-4d66-9649-62db5749effc" />


The first two properties - `name` and `color` are purely you could say decorational. They are used when creating the page & button in the Menu (as shown in the picture above).

The `id` is a property that MUST be unique, you cannot register two configs with the same ID.

The `$schema` property allows for a code/text editor (like [Visual Studio Code](https://code.visualstudio.com/)) to know how the config file is supposed to work, providing autocompletion, showing descriptions of properties and other useful things.

The replacer can be disabled or enabled using the `enabled` property.

The way replacements are handled is pretty simple:

- The config file has categories, which can be enabled or disabled by the player via the BoneMenu.

- These categories hold `entries`, which contain the actual replacements.

- For each replacement, you have to define the original (this is a barcode, you can use RegEx here, see the `02 - RegEx` example for more information) and a replacement (`replacement` property, also a barcode).

In this case, the replacer has only ONE category - **AKM**. This category contains one entry, which replaces `c1534c5a-a6b5-4177-beb8-04d947756e41` (base game AKM. For list of barcodes of the base game spawnables, go to the [Barcode List](https://github.com/TarekLP/BONELAB-ItemReplacer/blob/master/Utilities/BarcodeList.md)) with the [Remox's Weapon Pack AKM](https://mod.io/g/bonelab/m/remoxs-weapon-pack).

This is about it. This might change in the future.

# 2 - Advanced

This example will showcase the more advanced options that the ItemReplacer offers. In most cases you won't have to use them.

### Example Code

```json
{
  "$schema": "https://raw.githubusercontent.com/TarekLP/BONELAB-ItemReplacer/refs/heads/master/Utilities/schema.json",
  "name": "Miku",
  "description": "A silly replacer that has Hatsune Miku replacements. Why did I do this? Purely for testing purposes",
  "color": "#00FFFF",
  "id": "miku-all",
  "dependencies": [
    {
      "title": "Baba's Toybox",
      "barcode": "BaBaCorp.BaBasToybox",
      "modId": 5029559
    },
    {
      "title": "Hatsune Miku NPCs",
      "barcode": "QuAd.HatsuneMiku",
      "modId": 5629247
    }
  ],
  "enabled": true,
  "categories": [
    {
      "name": "Miku Plush",
      "enabled": false,
      "entries": [
        {
          "original": "(.*?)",
          "replacement": "BaBaCorp.BaBasToybox.Spawnable.MikuPlush",
          "type": "regex"
        }
      ]
    },
    {
      "name": "Miku NPC",
      "description": "Replaces all NPCs with a Hatsune Miku NPC",
      "enabled": true,
      "entries": [
        {
          "original": "{{ tags | array.contains `NPC` }}",
          "replacement": "QuAd.HatsuneMiku.Spawnable.HatsuneMiku",
          "type": "scriban"
        }
      ]
    }
  ]
}
```

Because there are A LOT of things here, let's split this into multiple sections.

## 2.1 - RegEx

Let's focus on a little fragment of code, an entry in a category in this case.

```json
{
  "name": "Miku Plush",
  "enabled": true,
  "entries": [
    {
      "original": "(.*?)",
      "replacement": "BaBaCorp.BaBasToybox.Spawnable.MikuPlush",
      "type": "regex"
    }
  ]
}
```

To use regex, in the entry you have to set the `type` property to `regex`.

Now what `(.*?)` does is match EVERYTHING. That means it's gonna replace EVERYTHING with a [Miku Plush](https://mod.io/g/bonelab/m/babacorps-toybox). I doubt any genuine serious replacer would need to do that, but you can.

Does it actually have any real use case that's not replacing everything? If barcodes for different variants of code are similar, then you can simply use one entry to replace all of the variants with something.

## 2.2 - Scriban

You've probably never heard this word before, it's a library that allows for really complex and cool things

Let's focus on another entry

```json
{
  "name": "Miku NPC",
  "description": "Replaces all NPCs with a Hatsune Miku NPC",
  "enabled": true,
  "entries": [
    {
      "original": "{{ tags | array.contains `NPC` }}",
      "replacement": "QuAd.HatsuneMiku.Spawnable.HatsuneMiku",
      "type": "scriban"
    }
  ]
}
```

Now what this does is... you can already see in the description.

To use [Scriban](https://github.com/scriban/scriban), you have to set the `type` property to `scriban`. This will allow you do all sorts of interesting replacements. But what does the `original` property actually do?

The `original` has a structure like this:
- All of the contents are in `{{ }}`, this signals to the parser for Scriban that it should replace things here
- We reference the `tags` property, which is an array of strings/text. The tags allow to differentiate crates, for example NPCs have the `NPC` tag, melee weapons have the `Melee` tag and so on.
- Typically, to use a method in C# you would have to do `method(args)`, but here it's a bit different. To call a method on a property you have to add `|` and the name of the method. In this case that would be `array.contains` which checks if the array (`tags`) has a value, this value is indicated by a parameter in the method (parameters are after the method, example: `method param1 param2`). In this case the parameter is `NPC`.

This will either replace the entire thing with `true` or `false`. If `true`, it will be replaced.

A list of the methods available in Scriban and generally how to work /w it can be found [here](https://github.com/scriban/scriban/tree/master/doc).

A list of properties can be found here (page not created yet).

### THIS IS A WORK IN PROGRESS!!!