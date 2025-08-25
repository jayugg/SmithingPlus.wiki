This page provides guidance for modders on using and extending features in this mod, including custom metal materials and character class traits.

---
## Recipe attributes
The mod enables the use of some recipe attributes to achieve certain effect. These are used internally but can also be used by other modders for compatibility reasons. These are:
#### Smithing recipes
- `repairOnly` - Recipe will only be available when repairing a broken tool head. The mod uses this to make the Forlorn Hope estoc repairable but uncraftable with this recipe:
```json
{
  "code": "forlornblade",
  "ingredient": {
    "type": "item",
    "code": "game:ingot-*",
    "name": "metal",
    "recipeAttributes": { "repairOnly": true },
    "allowedVariants": [ "meteoriciron" ]
  },
  "pattern": [ [ "________########", "################", "________########" ] ],
  "output": { "type": "item", "code": "forlornblade-{metal}" }
}
```
- `nuggetRecipe` - Recipe will only be available when smithing with a bit or nugget. The mod uses this to make smaller recipes for arrows and butchering hooks, that are useless when using ingots but come in handy when using nuggets. Example:
```json
  {
    "ingredient": {
      "type": "item",
      "code": "game:ingot-*",
      "recipeAttributes": { "nuggetRecipe": true },
      "name": "metal",
      "allowedVariants": [
        "copper",
        "tinbronze",
        "bismuthbronze",
        "blackbronze",
        "silver",
        "gold",
        "iron",
        "meteoriciron",
        "steel"
      ]
    },
    "pattern": [ [ "____", "_##_", "_#__", "____" ] ],
    "name": "1 Arrowhead",
    "output": { "type": "item", "code": "game:arrowhead-{metal}", "stacksize": 1 }
  }
```
#### Crafting recipes
- `recyclingRecipe` - Currently unused by the mod, and unnecessary for chisel recipes. Useful for balancing reasons, capping the amount of recycled metal bits that the recipe can output based on the cheapest smithing recipe that produces the recycled item. Note: this only works for 'workable' bits, that the mod makes available for smithing.
## Custom Metal Materials

You can now conveniently define **custom metal materials** for use in bits recovery and other mechanics.

### **How Metal Materials Work**

- **Default materials** are loaded from `worldproperties/block/metal.json` and follow vanilla conventions (i.e., items must have a `"metal"` or `"material"` variant that matches the metal worldproperty name).
- **Override defaults**: Any item or block can specify a `metalMaterial` attribute (with the metal code). This overrides default detection and allows, for example, copper arrows to drop silver bits.

### **Adding Custom Metal Materials**

You can add new materials in `config/metalmaterials.json`:

```json
[
  {
    "code": "smithingplus:testmaterial",
    "ingot": "game:ingot-copper",
    "metalbit": "game:calcined-flint",
    "workitem": "smithingplus:testworkitem-mithril"
  }
]
```
- **`code`**: Must be in the form `domain:path`. If omitted, defaults to the `game` domain. If the code matches a metal in `worldproperties/block/metal.json`, it overrides it.
- **`ingot`**: The ingot item (must have `ItemIngot` class).
- **`metalbit`**: The item used as a bit (can be any item).
- **`workitem`**: An item with the `WorkItem` class, used for smithing with the ingot or metalbit.

**Note**: only items are supported, block codes won't be recognised.

### **Where Metal Materials Are Used**

Metal materials play a role in the following mechanics:

- Determining the **metalbit recovered**:
  - From crucible scraping (output of crucible melting)
  - During bits recovery (from workitem in use)
  - During helve hammer bits recovery (from workitem in use)
  - When arrows break
- Determining the **material of generated work items**
  - When tools drop **broken tool heads**
  - For **cast tool head refining** on an anvil
  - For smithing with **nuggets, metal bits, and rods**
- Providing **extra handbook information** on smithing
- Displaying the **ingredient count** for a smithing recipe in the recipe selector

---

## Modifying or Adding Class Traits

This mod introduces **traits** that can be patched into any character class to modify smithing-related stats.

### **Available Traits**

- **Smith**  
  *Reduces tool repair penalty by 20%*  
  *Increases smithing project durability by 20%*
- **Dross-hand**  
  *Increases tool repair penalty by 10%*  
  *Decreases smithing project durability by 10%*

The traits affect the player stats `sp:toolRepairPenalty` and `sp:smithingQuality`, which are also available for other custom traits to modify.

### **How to Add Traits via JSON Patch**

You can patch these traits onto any class in `game:config/characterclasses.json` like so:
```json
[
  {
    "file": "game:config/characterclasses.json",
    "op": "addeach",
    "path": "/0/traits/-",
    "value": [
      "sp:smith",
      "sp:drosshand"
    ]
  }
]
```

The modifiers can be changed by editing the patch in `smithingplus/patches/traits.json`.

---

### **Questions?**

If you have suggestions or want to see more features exposed for modding, please open an issue or discussion on the repo!
