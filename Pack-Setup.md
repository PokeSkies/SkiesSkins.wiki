This page is a work in progress! For now, a short guide has been created, though several things are unexplained. You do not need to use `cobblemon` as your namespace (and I personally don't for organization sake), but this tutorial will assume you do.

## 1 - Resource Pack
Create your base Resource Pack files, including a pack.mcmeta file. Within it, place your texture files in the `assets/cobblemon/textures/pokemon/` folder following the same organization, formatting, and naming structure that Cobblemon uses [here](https://gitlab.com/cable-mc/cobblemon/-/tree/main/common/src/main/resources/assets/cobblemon/textures/pokemon?ref_type=heads).

Example:
bulbasaur_test.png -> `assets/cobblemon/textures/pokemon/0001_bulbasaur/bulbasaur_test.png`

## 2 - Data Pack
Create your base Data Pack files, including a pack.mcmeta file. Within it, create a species feature file within `data/cobblemon/species_features/`. This file should contain information about your aspect, including the name and Pokemon it applies to.
> ```json
> {
>   "name": ["test"],
>   "pokemon": ["cobblemon:bulbasaur"]
> }
> ```

You can then test if the implementation worked by spawning in the Pokemon with `/pokegive bulbasaur test`

## 3 - SkiesSkins Files
Once your Resource Pack and Datapack are ready to go, begin creating your Skin file using the aspect you created! Check out the [Skins Configuration](https://github.com/PokeSkies/SkiesSkins/wiki/Skins-Configuration) page to learn more.