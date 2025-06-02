This guide explains creating and editing Skin files! Each Skin is a separate file located in the `/config/skiesskins/skins/` folder. The ID of the Skin is the name of the file.

# What is a Skin?
Typically, a Skin is referred to as a different than normal texture and/or model applied to a Pokemon. For SkiesSkins, a Skin is simply just a predefined set of aspects and options that are applied to a Pokemon as well as additional data tags to keep track of which Skin a Pokemon has specifically applied. This mod **does not handle managing your Resource Packs or Datapacks**. A guide is in progress to explain creating the aspects to create your skin. It will be available [here](https://github.com/PokeSkies/SkiesSkins/wiki/Pack-Setup)!

# Skin Options
These options define the Skin used and what settings are applied to it
> ```json
> {
>   "enabled": true,
>   "name": "<red>Example",
>   "species": "cobblemon:bulbasaur",
>   "description": [
>     "<gray><!i>Example Description",
>     "<gray><!i>With two lines!"
>   ],
>   "aspects": {
>     "apply": [
>       "test"
>     ],
>     "required": [],
>     "blacklist": [],
>     "remove": [
>       "test=false"
>     ]
>   },
>   "scrapping": {
>     "value": [
>       {
>         "provider": "IMPACTOR",
>         "currency": "impactor:dollars",
>         "amount": 100
>       }
>     ]
>   }
> }
> ```
### Enabled
Allows for disabling this Skin from being loaded. If set to false, Pokemon with this Skin will be treated as if they dont by SkiesSkins, but they will still have any aspects applied.
> ```json
> "enabled": true
> ```
### Name
Sets the name of the Skin that is used for display purposes to players. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "name": "<red>Example"
> ```
### Species
The ID of the Species that this skin can be applied to, in the format `"NAMESPACE:IDENTIFIER"`.
> ```json
> "species": "cobblemon:bulbasaur"
> ```
### Description
A description of this skin that replaces the `%description%` placeholder in some contexts. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "description": [
>   "<gray><!i>Example Description",
>   "<gray><!i>With two lines!"
> ]
> ```
### Aspects
A set of options to control how aspects are applied to a Pokemon on both add and removal of a Skin.
> ```json
> "aspects": {
>   "apply": [
>     "test"
>   ],
>   "required": [],
>   "blacklist": [],
>   "remove": [
>     "test=false"
>   ]
> }
> ```
#### Apply
A list of aspects to apply when this Skin is applied to a Pokemon. Uses the same format that /pokegive, /pokeedit, etc. use for aspects (ex: "test=true" and "example=value"). 
> ```json
> "apply": [
>   "test"
> ]
> ```
#### Required
A list of aspects that must already be applied to a Pokemon to apply a Skin. Uses the same format that /pokegive, /pokeedit, etc. use for aspects (ex: "test=true" and "example=value"). 
> ```json
> "required": [
>   "test"
> ]
> ```
#### Blacklist
A list of aspects cannot be applied to a Pokemon to apply a Skin. Pokemon can already not have another Skin applied. Uses the same format that /pokegive, /pokeedit, etc. use for aspects (ex: "test=true" and "example=value"). 
> ```json
> "required": [
>   "test"
> ]
> ```
#### Remove
A list of aspects to **apply** when this Skin is removed from a Pokemon. The key note here is the word apply, meaning you need to set what state an aspect should be in when a skin is being removed. Uses the same format that /pokegive, /pokeedit, etc. use for aspects (ex: "test=true" and "example=value"). 
> ```json
> "apply": [
>   "test=false"
> ]
> ```
### Scrapping
The options for scrapping this Skin. Remove this section to disable scrapping of this Skin.
> ```json
> "scrapping": {
>   "value": [
>     {
>       "provider": "IMPACTOR",
>       "currency": "impactor:dollars",
>       "amount": 100
>     }
>   ]
> }
> ```
#### Scrap Value
A list of currencies and amounts to give a player when this Skin is scrapped. Leave the list empty to give no currencies. Provider is an option from the list of supported economy mods [here](https://github.com/PokeSkies/SkiesSkins/wiki/Supported-Economies)
> ```json
> "value": [
>    {
>      "provider": "IMPACTOR",
>      "currency": "impactor:dollars",
>      "amount": 100
>    }
>  ]
> ```