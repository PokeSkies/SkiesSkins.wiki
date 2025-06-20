This page describe how to configure generic items configs. Options specified here can usually be used everywhere, but certain ones like `slots` may not apply to all uses.

# Item Options
>```json
> "item_1": {
>   "item": "minecraft:diamond_sword",
>   "slots": [0],
>   "count": 1,
>   "name": "<blue><b>Example Sword",
>   "lore": ["<gray><italic>Example lore!"],
>   "nbt": {
>     "minecraft:enchantments": {
>       "levels": {
>         "minecraft:unbreaking": 3
>       },
>       "show_in_tooltip": false
>     },
>     "minecraft:hide_additional_tooltip": {}
>   }
> }
>```
### Item (required)
An item identifier (combination of `modid:itemid`). This can be any item, vanilla or modded. Unknown item stacks will default to `minecraft:air`.
> ```json
> "item": "minecraft:stone"
> ```
### Slots
A list of slots that this item will be inserted into. This value should be between `0` and the (`size` * 9) - 1. EX: if `"size: 3"`, then between `0` and `26`. Defaults to an empty list if not provided.
> ```json
> "slots": [0, 1, 7, 8]
> ```
### Amount
The amount of this item that should be displayed in each slot. Defaults to 1 if not provided.
> ```json
> "amount": 10
> ```
### Name
The name to override the item with. Defaults to the item's normal name if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "name": "<red>Example Stone"
> ```
### Lore
A list of lore to override the item with. Defaults to an empty list if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "lore": [
>   "<gray>Example Line 1",
>   "<gray>Example Line 2"
> ]
> ```
### NBT
An NBT Compound that is set onto the item. This follows the same formatting as applying NBT to an item via `/give`. No additional NBT is applied if not provided.
> ```json
> "nbt": {
>   "minecraft:enchantments": {
>     "levels": {
>     "minecraft:unbreaking": 3
>     },
>     "show_in_tooltip": false
>   },
>   "minecraft:hide_additional_tooltip": {}
> }
> ```