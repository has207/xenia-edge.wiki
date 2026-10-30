### Tracking

Always check the XeFu compatibility status on Xbox 360 [here](https://consolemods.org/wiki/Xbox_360:Original_Xbox_Games_Compatibility_List).

To edit the list below, I recommend using [this](https://www.markdowntableeditor.com/).

When adding new information:
- Add your name to the User column
- Add your specs below the table if needed
- Mention any relevant settings changes used when testing

### Table

| Game                     | Status | Build   | XeFu Ver | State    | User            | SystemLink | Notes                                                       |
| ------------------------ | ------ | ------- | -------- | -------- | --------------- | ---------- | ----------------------------------------------------------- |
| 007 Nightfire            | 🆗     | 1574493 | 7        | Gameplay | Echo            |            | Some audio crackling. No issues, 60fps.                     |
| Arx Fatalis              | ⚠️     | c0618cb | 7        | Gameplay | Larry Scruff    |            | Low FPS. Text missing on menus and character creator.       |
| Battlefield 2 MC         | ⚠️     | 969ebd7 | 7/21c    | Gameplay | Echo            |            | Rendering issue when using scope. Crackling audio.          |
| Baldur's Gate DA         | ✅      | 39aea99 | 7        | Gameplay | Echo            |            | 60fps with MemExport off, no issues.                        |
| Black                    | ✅      | c0618cb | 3        | Gameplay | Larry Scruff    |            | No issues.                                                  |
| Beyond Good and Evil     | 🆗     | 969ebd7 | cfg7     | Gameplay | Echo            |            | Needs MemExport off. 60fps, some vertex explosions.         |
| Buffy The Vampire Slayer | ❌      | c0618cb | 3        | Menus    | Larry Scruff    |            | Videos lag before main menu. Crashes before 1st level.      |
| Burnout                  | ✅      | 969ebd7 | 7        | Gameplay | Echo            |            | Stable 60fps, no issues.                                    |
| Burnout 3                | ✅      | c0618cb | 6        | Gameplay | Larry Scruff    |            | No issues.                                                  |
| Call of Cthulhu DCotE    | ⚠️     | c0618cb | 5        | Gameplay | Larry Scruff    |            | Unstable FPS (15-30).                                       |
| Castlevania CoD          | 🆗     | 969ebd7 | cfg7     | Gameplay | Echo            |            | Needs MemExport off. 60fps with some flickering.            |
| CoD Finest Hour          | 🆗     | 969ebd7 | 1        | Gameplay | Echo            |            | Needs MemExport off. 60fps with some vertex explosions.     |
| CoD 2 Big Red One        | ✅      | 1574493 | 7        | Gameplay | Echo            |            | 30fps, no issues.                                           |
| Crash Bandicoot WoC      | ❌      | fb96381 | 7        | Nothing  | DanielCornflake |            | Black Screen. Only audio plays.                             |
| Doom 3                   | ✅      | 969ebd7 | 3        | Gameplay | Echo            |            | 30fps, no issues.                                           |
| ES3 Morrowind            | 🆗     | 1574493 | 7        | Gameplay | Echo            |            | Occasional corruption in inventory screen. 20-30fps mostly. |
| Halo 2                   | 🆗     | 969ebd7 | 1_1      | Gameplay | Echo            |            | Needs MemExport off. 30fps with some vertex explosions.     |
| MoH European Assault     | ⚠️     | fb96381 | 7        | Gameplay | Larry Scruff    |            | Missing textures and low FPS (10-15).                       |
| Ninja Gaiden Black       | ✅      | 095d0d5 | 3        | Playable | qtfun           |            | Full playthrough completed, no issues.                      |
| Obscure                  | ❌      | fb96381 | 7        | Menus    | Larry Scruff    |            | Game freezes after new game video.                          |
| OutRun 2                 | ⚠️     |         | 6        | Gameplay | Marmatica       |            | Skybox flickers when looking at the sun.                    |
| OutRun 2006 C2C             | ⚠️      |         | 7        | Gameplay | Marmatica       |            | Skybox flickers when looking at the sun.                                                  |
| RalliSport Challenge     | ✅      |         | 3        | Gameplay | heeltrick       |            | Needs occlusion_query="fake" to fix invisible car.          |
| Rayman 3                 | ✅      | 1574493 | cfg7     | Gameplay | Echo            |            | No issues, 30fps.                                           |
| Shenmue II               | ✅      | 1574493 | 6        | Gameplay | Echo            |            | No issues, 20-30fps in open world.                          |
| Star Wars Jedi Academy   | ✅      | 969ebd7 | 1        | Gameplay | DanielCornflake |            | Needs occlusion_query="fake" and MemExport on.              |
| TOCA 3                   | 🆗     | c0618cb | 3        | Gameplay | DanielCornflake |            | Corrupted FMVs and some menus.                              |

- Not playable titles with known XeFu issues: Brothers in Arms RtH30, Mafia

### Legend
✅ - Works, same as XeFu on Xbox 360.

🆗 - Works, small issues compared to Xbox 360.

⚠️ - Serious issues, see comments.

❌ - Doesn't reach gameplay.

cfg7: Use `xefu_launcher="config_loader_xefu7.xex"`

### Specs:
- Echo: 9800X3D / 5070Ti / Win11