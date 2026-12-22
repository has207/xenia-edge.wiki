### Compatibility Tracking

xenia-edge does not have a full compatibility list like [xenia-canary's](https://github.com/xenia-canary/game-compatibility/issues). In general, you can assume that if a game is state-playable in canary, it will also be playable in xenia-edge.

Instead of tracking those games here, this list is dedicated to tracking the games with known issues still present for edge.

To edit the list below, I recommend using [this](https://www.markdowntableeditor.com/).

### Table

| Game                            | User                | GPU            | Known Issues                                                                           |
| ------------------------------- | ------------------- | -------------- | -------------------------------------------------------------------------------------- |
| Ace Combat 6                    | heel                | 4070           | Cutscene audio desync                                              |
| ~~Battlefield 2 Modern Combat~~ | ~~Echo~~            | ~~5070Ti~~     | ~~Flickering ground geometry.~~                                          |
| ~~Brink~~                       | ~~DanielCornflake~~ | ~~AMD~~        | ~~Rendering issues at bottom of the screen unless using FSI~~             |
| Castleminer Z                   | heel                | 4070           | Needs ```allow_avatar_initialization```, also takes ages to read files when loading    |
| Dark Souls                      | heel                | 4070           | Visible seams on start up logo screens when upscaling                                  |
| de Blob 2                       | DanielCornflake     | AMD            | Line through the screen                                                                |
| ~~Dead Rising~~                 | ~~Bobble~~          | ~~AMD Z1/Z2E~~ | ~~Sometimes appears black when first loading, unless using FSI~~                       |
| ~~Deadly Premonition~~          | ~~henayer~~         | ~~5070Ti~~     | ~~Broken shadows~~                                                                     |
| Destroy All Humans              | DanielCornflake     | AMD            | ATM doesn't show unless you set ```use_fast_dot_product```                             |
| ~~Dragon Age II~~               | ~~Echo~~            | ~~5070Ti~~     | ~~Flickering hair textures~~                                                           |
| Dragon's Dogma                  | heel                | 4070           | Needs ```texture_point_snap``` to upscale 3x or higher                                 |
| Dust: An Elysian Tale           | heel                | 4070           | Extremely slow disk reads on loading, poor perf in gameplay                            |
| Elder Scrolls V Skyrim          | Echo                | 5070Ti         | Game hangs occasionally during gameplay.                                               |
| F1 2013                         | DanielCornflake     | AMD            | Rendering issues on car body unless using FSI                                          |
| ~~Garou MoW~~                   | ~~DanielCornflake~~ | ~~AMD~~        | ~~Needs ```half_pixel_offset = false``` or renders seams everywhere~~ |
| Infinite Undiscovery            | heel                | 4070           | Needs ```use_fast_dot_product``` to get past the soft lock orb placing issue           |
| Madden (most of them)           | Echo                | 5070Ti         | Jersey number corrupted on single digit player numbers                                 |
| ~~Medal of Honor~~              | ~~Echo~~            | ~~5070Ti~~     | ~~Particle effects are corrupted. Fixed with FSI.~~                                    |
| ~~MGS Phantom Pain~~            | ~~Echo~~            | ~~5070Ti~~     | ~~Content install disc crashes on boot~~                                                   |
| Murder Miners                   | DamareonC           | 4050           | Game takes a long time to get to main menu, and maps take a very long time to load     |
| MX vs ATV Alive                 | DanielCornflake     | AMD            | Lines through the screen                                                               |
| ~~NBA 2K11 (and others?)~~      | ~~heel~~            | ~~4070~~       | ~~Upscaling causes weirdness on the court~~                                            |
| NHL 2K6                         | Echo                | 5070Ti         | Referee textures are broken on replay and close-ups                                    |
| NHL 14                          | Echo                | 5070Ti         | Softlock when creating player for live the life mode. Also happens in other NHL games. |
| Otomedius X                     | heel                | 4070           | Needs ```use_fast_dot_product``` to avoid level background shaking                     |
| ~~Rogue Warrior~~               | ~~Bobble~~          | ~~AMD Z1/Z2E~~ | ~~Vertical lines going through the screen.~~                                           |
| ~~Samurai Shodown II~~          | ~~DanielCornflake~~ | ~~AMD~~        | ~~Funny vertical tearing while panning in character select~~                                            |
| ~~Spelunky~~                    | ~~Echo~~            | ~~5070Ti~~     | ~~Text doesn't render properly~~                                                       |
| TDU2                    | heel            | 4070     | Character select cutscene vertex madness                                              |
| The Path of Go                  | heel                | 4070           | Needs ```allow_avatar_initialization```                                                |
| Total Miner: Forge              | DamareonC           | 4050           | Worlds take a long time to load, and in-game framerate is extremely low                |
| ~~Virtua Tennis 4~~             | ~~DanielCornflake~~ | ~~AMD~~        | ~~Severe rendering issues in menu and gameplay unless ```alu_round_toward_zero = false```~~            |