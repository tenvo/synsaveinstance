# synsaveinstance
 
A maintained copy of UniversalSynSaveInstance with terrain saving. It saves a Roblox place or model to a file you can open in Roblox Studio.
 
Several of the downloads the original script relied on are gone. This version replaces them and keeps backups of the rest, so it doesn't break when someone else's repo disappears.
 
## Usage
 
Run this in your executor:
 
```lua
local synsaveinstance = loadstring(game:HttpGet("https://raw.githubusercontent.com/tenvo/synsaveinstance/main/saveinstance.luau", true), "saveinstance")()
 
synsaveinstance({})
```
 
The finished file goes in your executor's `workspace` folder. Places are saved as `.rbxlx` and models as `.rbxmx`.
 
Your executor needs `readfile` and `writefile`. Saving terrain also needs `gethiddenproperty`, and saving script source needs `decompile`.
 
## Examples
 
Save one object as a model:
 
```lua
synsaveinstance({
	Object = workspace.Map,
	FilePath = "MyMap",
})
```
 
Save quickly, without decompiling scripts:
 
```lua
synsaveinstance({
	noscripts = true,
})
```
 
## Common settings
 
| Setting | Default | What it does |
|---|---|---|
| `mode` | `"optimized"` | `"optimized"` saves the main services, `"full"` saves everything, `"scripts"` saves only top-level items containing scripts |
| `Object` | `false` | Saves only this instance, as a model |
| `FilePath` | `false` | File name without the extension. `false` names it after the game |
| `noscripts` | `false` | Skips decompiling scripts |
| `timeout` | `10` | Maximum seconds to spend on each script. `-1` means no limit |
| `NilInstances` | `false` | Also saves instances parented to nil |
| `RemovePlayerCharacters` | `true` | Leaves out player characters |
| `IgnoreList` | `{ "CoreGui", "CorePackages" }` | Skips these and everything inside them |
| `ShowStatus` | `true` | Shows progress in the top right |
| `__DEBUG_MODE` | `false` | Prints extra information to the console |
 
Every setting is listed at the top of [`saveinstance.luau`](saveinstance.luau), and [`loader.luau`](loader.luau) is a ready-to-edit version.
 
Setting a list, such as `IgnoreList`, replaces its default. Include the default entries you still want.
 
## Limitations
 
- Server scripts, `ServerStorage` and `ServerScriptService` can't be saved, because Roblox never sends their contents to the client.
- Decompiled scripts won't match the original source exactly, and some may fail.
- With StreamingEnabled, only the parts of the map that have loaded are saved.
- `IgnoreSpecialProperties` currently has no effect. The script always acts as if it is on, so some hidden properties may be missing.
 
## Backups
 
| File | Tries first | Then | Last |
|---|---|---|---|
| API dump | [Roblox-Client-Tracker](https://github.com/MaximumADHD/Roblox-Client-Tracker) | This repo | `Mini-API-Dump.json` in your `workspace` folder |
| Base64 encoder | This repo | [Reselim/Base64](https://github.com/Reselim/Base64) | `Base64.lua` in your `workspace` folder |
 
A [GitHub Action](.github/workflows/mirror.yml) checks for a new API dump every day and updates `Mini-API-Dump.json` and `version.txt`.
 
### Running it offline from GitHub
 
1. Put `saveinstance.luau`, `Base64.lua`, `Mini-API-Dump.json` and `version.txt` in your executor's `workspace` folder.
2. Run:
 
```lua
local synsaveinstance = loadstring(readfile("saveinstance.luau"), "saveinstance")()
synsaveinstance({})
```
 
## Troubleshooting
 
- **`Failed! Check F9 console for more info`**: press F9 and look for the text after `Error found while saving:`.
- **Nothing happens when you run it**: an earlier run may have crashed and left its lock on. Rejoin the game and try again.
- **`API Dump might not match client version`**: Roblox probably just updated. The save still works, but very new properties may be missing.
- **`Unable to create default Instance`**: this is a normal debug message. Turn off `__DEBUG_MODE` to hide it.
 
## Changes from the version this is based on
 
- Replaced the deleted `UniversalMethodFinder` download with direct function lookups.
- Removed the deleted hash library download. Script caching still works without it.
- Fixed the API dump lookup, which broke when Roblox hid build IDs in its deploy log.
- Added backup sources for the API dump and Base64 encoder.
- Documented every setting at the top of the script.
 
## Credits
 
- UniversalSynSaveInstance https://discord.gg/wx4ThpAsmw, the original project. Its files at `luau/UniversalSynSaveInstance` on GitHub are no longer available.
- [verysigmapro](https://github.com/verysigmapro/UniversalSynSaveInstance-With-Save-Terrain), the version with terrain saving that this is based on
- [Reselim](https://github.com/Reselim/Base64), Base64 encoder
- [MaximumADHD](https://github.com/MaximumADHD/Roblox-Client-Tracker), Roblox API dumps
 
## License
 
The script is under [AGPL-3.0](LICENSE), the same as the version it's based on. `Base64.lua` is by Reselim and has [its own license](https://github.com/Reselim/Base64/blob/master/LICENSE).
 
Only save games you own or have permission to copy.
 
