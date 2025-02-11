## Item Augmentation Data Map
> 📄: [Data Maps | NeoForge](https://docs.neoforged.net/docs/resources/server/datamaps/)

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

## Engraveable Tool

### Axe Like
> 🏷️: Tag path : `data/mysticalaugments/tags/item/mystical_augment_axe_like.json`

### Pickaxe Like
> 🏷️: Tag path : `data/mysticalaugments/tags/item/mystical_augment_pickaxe_like.json`

### Hoe Like
> 🏷️: Tag path : `data/mysticalaugments/tags/item/mystical_augment_hoe_like.json`

### Shovel Like
> 🏷️: Tag path : `data/mysticalaugments/tags/item/mystical_augment_shovel_like.json`

### Sword Like
> 🏷️: Tag path : `data/mysticalaugments/tags/item/mystical_augment_sword_like.json`

## Engraveable Armor

### Helmet Like

### Chestplate Like

### Leggings Like

### Boots Like

