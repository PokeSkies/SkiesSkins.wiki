This page is a work in progress! For now, a short guide has been created, though several things are unexplained. You do not need to use `cobblemon` as your namespace (and I personally don't for organization sake), but this tutorial will assume you do.

## 1 - Resource Pack
Create your base Resource Pack files, including a pack.mcmeta file. 

### 1-A - Texture Files
Within it, place your texture files in the `assets/cobblemon/textures/pokemon/` folder following the same organization, formatting, and naming structure that Cobblemon uses [here](https://gitlab.com/cable-mc/cobblemon/-/tree/main/common/src/main/resources/assets/cobblemon/textures/pokemon?ref_type=heads).

Example:
bulbasaur_test.png -> `assets/cobblemon/textures/pokemon/0001_bulbasaur/bulbasaur_test.png`

### 1-B - Resolver Files
In order for the texture to be used, Cobblemon needs to know the situation to use it in, and on what Pokemon. You do this through resolver files, which each Pokemon has at least one resolver file but they may have more if there are several variations of that Pokemon. For this example, create a new resolver file specifically for your skin. These files should be located under `assets/cobblemon/bedrock/pokemon/resolvers/`, where each Pokemon has it's own dedicated folder. Within this resolver file, you will need to define the species, the order of this resolver (0 is first, you should be +1 on Cobblemon's last used order), and a list of variations. Variations are a list of possible texture variations the Pokemon can have applied. These take in a list of aspects that the Pokemon must match, then optionally the texture or model to apply.
> ```json
> {
>   "species": "cobblemon:bulbasaur",
>   "order": 2,
>   "variations": [
>     {
>       "aspects": [
>         "test"
>       ],
>       "texture": "cobblemon:textures/pokemon/0001_bulbasaur/bulbasaur_test.png"
>     }
>   ]
> }
> ```

## 2 - Data Pack
Create your base Data Pack files, including a pack.mcmeta file. 

### 2-A - Species Feature
Within the your Data Pack, create a species feature file within `data/cobblemon/species_features/`. This file should contain information about your aspect, like the type of aspect and it's default state.
> ```json
> {
>   "keys": ["test"],
>   "type": "flag",
>   "isAspect": true,
>   "default": false
> }
> ```

### 2-B - Species Feature Assignments
Within the your Data Pack, also create a species feature file within `data/cobblemon/species_feature_assignments/`. This file should contain a list of the Pokemon your aspect applies to.
> ```json
> {
>   "pokemon": ["bulbasaur"],
>   "features": ["test"]
> }
> ```

You can then test if the implementation worked by spawning in the Pokemon with `/pokegive bulbasaur test`

## 3 - SkiesSkins Files
Once your Resource Pack and Datapack are ready to go, begin creating your Skin file using the aspect you created! Check out the [Skins Configuration](https://github.com/PokeSkies/SkiesSkins/wiki/Skins-Configuration) page to learn more.