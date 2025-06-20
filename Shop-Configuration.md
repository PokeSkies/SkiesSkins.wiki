This guide explains how to configure a Shop file! Each Shop file located in `/config/skiesskins/shops/` is it's own instance with unique settings available to it. The ID of the Shop is the name of the file itself.

# Shop Options
These are options that will apply to this entire Shop file.

## Title
The name of the Shop displayed at the top of the GUI. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "title": "<gray>Example Shop"
> ```

## Size
The number of rows the Shop GUI should have. Integer value between `1` and `6`.
> ```json
> "size": 6
> ```

## Aliases
A list of commands that can be used to access this Shop. Each entry is a new command, which should only be one word and unused by another mod. A restart is required to register commands!
> ```json
> "alias_commands": [
>   "example"
> ]
> ```

## Economy
This is the economy settings to use for this Shop by default, if not overriden by a specific Shop entry. 
> ```json
> "economy": {
>   "provider": "IMPACTOR",
>   "currency": "impactor:dollars"
> }
> ```

### Economy Provider
This is the Economy Service to use for economy related actions and checks. Refer to [Supported Economies](https://github.com/PokeSkies/SkiesSkins/wiki/Supported-Economies) for information on supported mods.
> ```json
> "provider": "IMPACTOR"
> ```

### Economy Currency
This is the currency from the configured provider to use. This setting is only used when the provider supports multiple currencies.
> ```json
> "crurency": "impactor:dollars"
> ```

# Skins
This section defines the skin entries that can appear within the shop. This section is split into 3 different "types" of entries that each are a unique way of selling skins. Each type has unique settings and separate limiters allowing for a lot of customization.
> ```json
> "skins": {
>   "random": {},
>   "static": {},
>   "package": {}
> }
> ```

## Random Entries
The Random entry type takes in a list of possible skins and will randomly select an amount of them uniquely for each player, optionally resetting the list every so often. The amount selected is based on how many slots are defined in the GUI section. Skins are selected based on the specified weight for each skin entry.
> ```json
> "random": {
>   "example_random_entry": {
>     "gui": {},
>     "skins": {},
>     "reset_times": []
>   }
> }
> ```

### GUI Options
Defines how skins in this entry appear when being displayed in the GUI. Available and Max Uses are item configurations and are switched between for a given slot depending on whether the user has reached the purchasing limits for that skin.
> ```json
> "gui": {
>   "slots": [],
>   "available": {},
>   "max_uses": {}
> }
> ```

#### Slots
Defines the slots that skins from this random entry will appear in. This also determines the amount selected for the player out of the possible pool.
> ```json
> "slots": [
>   0, 1, 2
> ]
> ```

#### Available Item
Item formatting to use when the skin entry is available for purchase. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "available": {
>   "item": "cobblemon:pokemon_model",
>   "name": "<green><b>%name% %species%",
>   "lore": [
>     "",
>     "<gray>%description%",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<green>Resets In: <white>%reset_time%",
>     "",
>     "<aqua>Click to purchase skin"
>   ]
> }
> ```

#### Max Uses Item
Item formatting to use when the skin entry has reached the max purchase limit. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "max_uses": {
>   "item": "cobblemon:pokemon_model",
>   "name": "<red><b>%name% %species%",
>   "lore": [
>     "",
>     "<gray>%description%",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<green>Resets In: <white>%reset_time%",
>     "",
>     "<red>Purchase limit reached"
>   ]
> }
> ```

### Skins
A list of skins that can randomly appear depending on the specified weight.
>```json
> "skins": {
>   "pikachu_example": {
>     "cost": [
>       {
>         "currency": "impactor:dollars",
>         "amount": 5
>       },
>       {
>         "currency": "impactor:coins",
>         "amount": 5
>       }
>     ],
>     "weight": 1
>   },
>   "charmander_example": {
>     "cost": {
>       "amount": 5
>     },
>     "weight": 1,
>     "limit": 100
>   }
> }
>```

#### Cost
A set of costs that the player must have in order to purchase this skin. This can be a list of costs, or a single instance. If  the provider or currency settings are not provided, the default configured in [Shop Options](#shop-options) will be used instead.
>```json
> "cost": [
>   {
>     "provider": "IMPACTOR",
>     "currency": "impactor:dollars",
>     "amount": 5
>   },
>   {
>     "currency": "impactor:coins",
>     "amount": 5
>   }
> ]
>```

#### Weight
The relative chance that this skin will appear compared to other entries. This is an integer number 1 to infinity. The chance of this skin entry is the weight specified compared to the total weight of all skins. If you have Skin 1 at weight 9 and Skin 2 at weight 1, there's a 90% chance of Skin 1 compared to 10% chance of Skin 2.
>```json
> "weight": 1
>```

#### Limit
Sets a purchase limit for this skin, unique for each player.
>```json
> "limit": 10
>```

### Reset Times
The times to reset this entry at. This will rotate the skin selection for all players. The time is in the format `HH:MM`, where `HH` is `00`-`24`. The timezone is based on the setting in the main configuration file.
>```json
> "reset_times": [
>   "00:00",
>   "06:00",
>   "12:00",
>   "12:37"
> ]
>```

## Static Entries
The Static entry type takes in a list of skins and will place them in their specified slots.
> ```json
> "static": {
>   "example_static_entry": {
>     "gui": {},
>     "skins": {}
>   }
> }
> ```

### GUI Options
Defines how skins in this entry appear when being displayed in the GUI. Available and Max Uses are item configurations and are switched between for a given slot depending on whether the user has reached the purchasing limits for that skin.
> ```json
> "gui": {
>   "available": {},
>   "max_uses": {}
> }
> ```

#### Available Item
Item formatting to use when the skin entry is available for purchase. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "available": {
>   "item": "cobblemon:pokemon_model",
>   "name": "<green><b>%name% %species%",
>   "lore": [
>     "",
>     "<gray>%description%",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<aqua>Click to purchase skin"
>   ]
> }
> ```

#### Max Uses Item
Item formatting to use when the skin entry has reached the max purchase limit. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "max_uses": {
>   "item": "cobblemon:pokemon_model",
>   "name": "<red><b>%name% %species%",
>   "lore": [
>     "",
>     "<gray>%description%",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<red>Purchase limit reached"
>   ]
> }
> ```

### Skins
A list of skins that can randomly appear depending on the specified weight.
>```json
> "skins": {
>   "charmander_example": {
>     "slots": 19,
>     "cost": {
>       "amount": 5
>     },
>     "limit": 3
>   },
>   "bulbasaur_example": {
>     "slots": 25,
>     "cost": {
>       "amount": 5
>     },
>     "limit": 3
>   }
> }
>```

#### Slots
Defines the slots that this skin will appear in. If multiple slots are specified, they share the same skin and limit settings.
> ```json
> "slots": [
>   0, 1, 2
> ]
> ```

#### Cost
A set of costs that the player must have in order to purchase this skin. This can be a list of costs, or a single instance. If  the provider or currency settings are not provided, the default configured in [Shop Options](#shop-options) will be used instead.
>```json
> "cost": [
>   {
>     "provider": "IMPACTOR",
>     "currency": "impactor:dollars",
>     "amount": 5
>   },
>   {
>     "currency": "impactor:coins",
>     "amount": 5
>   }
> ]
>```

#### Limit
Sets a purchase limit for this skin, unique for each player.
>```json
> "limit": 10
>```


## Package Entries
The Package entry type takes in a list of skins and will deliver them all when the package is purchased.
> ```json
> "packages": {
>   "example_package_entry": {
>     "name": "Epic Example Bundle",
>     "gui": {},
>     "cost": {},
>     "limit": 1,
>     "skins": [
>       "example_skin"
>     ]
>   }
> }
> ```

### GUI Options
Defines how skins in this entry appear when being displayed in the GUI. Available and Max Uses are item configurations and are switched between for the given slot depending on whether the user has reached the purchasing limits for this package.
> ```json
> "gui": {
>   "slots": [],
>   "available": {},
>   "max_uses": {}
> }
> ```

#### Slots
Defines the slots that this package will appear in. All slots will contain the same item and data for this package.
> ```json
> "slots": [
>   0, 1, 2
> ]
> ```

#### Available Item
Item formatting to use when the skin entry is available for purchase. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "available": {
>   "item": "minecraft:lime_stained_glass_pane",
>   "name": "<green><b>%name%",
>   "lore": [
>     "",
>     "<gray>Example Ivysaur and Venusaur Skins",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<aqua>Click to purchase package"
>   ]
> }
> ```

#### Max Uses Item
Item formatting to use when the skin entry has reached the max purchase limit. Available placeholders are used in the example below. See the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) page for information on configurable options.
> ```json
> "max_uses": {
>   "item": "minecraft:red_stained_glass_pane",
>   "name": "<red><b>Epic Example Bundle",
>   "lore": [
>     "",
>     "<gray>Example Ivysaur and Venusaur Skins",
>     "",
>     "<green>Cost: <white>%cost%",
>     "<green>Limit: <white>%purchases%/%limit%",
>     "",
>     "<red>Purchase limit reached"
>   ]
> }
> ```

### Cost
A set of costs that the player must have in order to purchase this skin. This can be a list of costs, or a single instance. If  the provider or currency settings are not provided, the default configured in [Shop Options](#shop-options) will be used instead.
>```json
> "cost": [
>   {
>     "provider": "IMPACTOR",
>     "currency": "impactor:dollars",
>     "amount": 5
>   },
>   {
>     "currency": "impactor:coins",
>     "amount": 5
>   }
> ]
>```

### Limit
Sets a purchase limit for this package, unique for each player.
>```json
> "limit": 10
>```

### Skins
A list of skins IDs that will be given to the player when the package is purchased.
>```json
> "skins": [
>   "example_skin"
> ]
>```

# Items
A list of generic items that have no implemented action, typically used for background elements. These follow the [Item Options](https://github.com/PokeSkies/SkiesSkins/wiki/Item-Options) formatting.
>```json
> "items": {
>   "background": {
>     "slots": [
>       0, 1, 2, 3, 4, 5, 6, 7, 8,
>       9, 10, 11, 15, 16, 17,
>       18, 20, 24, 26,
>       27, 28, 29, 30, 31, 32, 33, 34, 35,
>       36, 37, 43, 44,
>       45, 46, 47, 48, 49, 50, 51, 52, 53
>     ],
>     "item": "minecraft:gray_stained_glass_pane",
>     "name": ""
>   }
> }
>```