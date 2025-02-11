## Item Augmentation Data Map
> 📄: [Data Maps | NeoForge](https://docs.neoforged.net/docs/resources/server/datamaps/)
>
> 📄: [Upgrading Essence Gear](https://blakesmods.com/wiki/mysticalagriculture/guides/upgrading-essence-gear) 

Mod determines whether to allow augmentation for the item based on the data attached to it.
> 🏷️: `data/mysticalaugments/datamaps/item/item_augment_types.json`

Data map has the following structure:
```json
{
  "values": {
    "{item_tag}": {
      "value": [
        {
          "name": "{augmentable_type}"
        },
        ...
      ]
    },
    "{item_id}": {
      "value": [
        {
          "name": "{augmentable_type}"
        },
        ...
      ]
    },
    ...
  }
}
```
Where:
* `{item_id}` → Item resource location. Example `"minecraft:diamond_axe"`
* `{item_tag}` → ItemTag resource location. Example `"#mysticalaugments:mystical_augment_sword_like"`
* `{augmentable_type}` → Enum representing augmentable type in mystical agriculture mod. One of the following values:
  * `armor` → Augment that can be attached to an armor piece
  * `helmet` → Augment that can be attached to a helmet
  * `chestplate` → Augment that can be attached to a chestplate
  * `leggings` → Augment that can be attached to leggings
  * `boots` → Augment that can be attached to boots
  * `tool` → Augment that can be attached to a tool
  * `weapon` → Augment that can be attached to a weapon
  * `axe` → Augment that can be attached to an axe
  * `pickaxe` → Augment that can be attached to a pickaxe
  * `hoe` → Augment that can be attached to a hoe
  * `shovel` → Augment that can be attached to a shovel
  * `sword` → Augment that can be attached to a sword

### Example For Item Augmentation Data Map
So with the information above, an example for the data map enabling augments for axe items, assuming item tag `#mymod:axe_items` exists, would be:
```json
{
  "values": {
    "#mymod:axe_items": {
      "value": [
        {
          "name": "tool"
        },
        {
          "name": "weapon"
        },
        {
          "name": "axe"
        }
      ]
    }
  }
}
```
This would enable any item in the `#mymod:axe_items` item tag to have `tool|weapon|axe` augments applied in the [Tinkering Table](https://blakesmods.com/wiki/mysticalagriculture/guides/upgrading-essence-gear)

## Default Datapack
By default, the mod comes with a preconfigured data map and several tags to easily append augmentable items. No need to touch the `data/mysticalaugments/datamaps/item/item_augment_types.json`, items can be configured by adding them to the appropriate tags:

### Axe Like
> `( tool | weapon | axe )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_axe_like.json`

### Pickaxe Like
> `( tool | pickaxe )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_pickaxe_like.json`

### Hoe Like
> `( tool | hoe )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_hoe_like.json`

### Shovel Like
> `( tool | shovel )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_shovel_like.json`

### Sword Like
> `( weapon | sword )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_sword_like.json`

### Helmet Like
> `( armor | helmet )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_helmet_like.json`

### Chestplate Like
> `( armor | chestplate )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_chestplate_like.json`

### Leggings Like
> `( armor | leggings )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_leggings_like.json`

### Boots Like
> `( armor | boots )`
>
> 🏷️: `data/mysticalaugments/tags/item/mystical_augment_boots_like.json`