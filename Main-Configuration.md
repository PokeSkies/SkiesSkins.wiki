This guide explains configuring the main `config.json` file for SkiesSkins
> ```json
> {
>   "debug": false,
>   "timezone": "America/Chicago",
>   "storage": {
>     "type": "SQLITE",
>     "host": "",
>     "port": 27017,
>     "database":  "skiesskins",
>     "username": "admin",
>     "password": ""
>   },
>   "find_equivalent": false,
>   "untradable": true,
>   "ticks_per_update": 20
> }
> ```

# Config Options
### Debug
Toggles the debugging status to make finding mistakes easier. Actual errors will still be displayed even if false. This is not recommended to leave enabled as it can display a lot of information. Can also be toggled using the command `/skins debug`.
>```json
> "debug": false
>```
### Timezone
Sets the timezone for various timed shop features. This is a TZ Identifier, a list of which can be found [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List).
>```json
> "timezone": "America/Chicago"
>```
### Find Equivalent
Enables counting equivalent Pokemon that do not have a skin applied directly, but their aspects match a skin's aspect list. This is an unrecommended feature, but it allows for more backwards compatibility with existing Pokemon with skin aspects.
>```json
> "find_equivalent": false
>```
### Untradable
Applies an untradable flag to skins when they are applied.
>```json
> "untradable": true
>```
### Ticks per Update
The amount of time in ticks (20 per second) between each check of the shop for being past a timer.
>```json
> "ticks_per_update": 20
>```
