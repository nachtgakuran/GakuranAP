# GakuranAP

Gakuran combat control script, loaded through Matcha.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/nachtgakuran/GakuranAP/main/gakuran.lua"))()
```

## Notes

- `gakuran.lua` is always the current build. The build number is on the first line.
- Animation offsets are resolved at startup from theo's dump (`/versions` -> newest build) and cached in `GakuranConfigs/offsets_cache.json`. If every mirror and the cache fail, the menu still loads and combat reads stay idle.
- Press `insert` in game to open the menu.
