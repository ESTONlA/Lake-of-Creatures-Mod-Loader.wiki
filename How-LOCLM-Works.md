# How LOCLM Works

This page explains the basic LOCLM launch flow.

## Launch Flow

1. Steam starts `LakeOfCreatures.exe`.
2. Windows loads `version.dll` from the game folder.
3. LOCLM's proxy DLL starts `loclm/loclm-csharp.exe`.
4. The original game process closes.
5. The C# loader reads the original `data.win`.
6. The loader scans `loclm/mods/`.
7. The loader validates mod metadata.
8. The loader checks dependency/load-order rules.
9. The loader runs the security scan.
10. The loader applies mod patches to the in-memory game data.
11. The loader writes `LOCLM_CACHE_data.win`.
12. The loader relaunches `LakeOfCreatures.exe` with the generated cache file.

## Files LOCLM Uses

Original game data:

```text
Lake of Creatures/data.win
```

Generated cache:

```text
Lake of Creatures/LOCLM_CACHE_data.win
```

Loader folder:

```text
Lake of Creatures/loclm/
```

Mods folder:

```text
Lake of Creatures/loclm/mods/
```

Logs folder:

```text
Lake of Creatures/loclm/Logs/
```

## Cache Invalidation

LOCLM automatically regenerates the cache when important inputs change.

Examples:

- Loader version changes.
- Loader files change.
- GML injection assets change.
- `security_allowlist.json` changes.
- Mods are added, removed, or edited.
- Mod config/assets change.
- Original `data.win` changes.
- Game executable hash changes.

Because of this, users should not normally need to manually delete the cache.

## Game Updates

LOCLM tracks the current game baseline in:

```text
loclm/Logs/game_baseline.json
```

If `data.win` or `LakeOfCreatures.exe` changes, LOCLM warns that the game appears to have updated.

LOCLM can regenerate the cache automatically, but mods may still break if the game code changed.

## Mod Loading

For each mod, LOCLM checks:

- Folder structure.
- `modinfo.json`.
- Main DLL name.
- Enabled/disabled state.
- Loader version compatibility.
- Game version compatibility.
- Dependencies.
- Incompatible mods.
- Load-order rules.
- DLL architecture.
- Target .NET framework.
- Security scan result.

## Reports

LOCLM writes reports to:

```text
loclm/Logs/
```

Useful files:

- `LOCLM_summary.txt`
- `LOCLM.log`
- `mod_status.json`
- `security_report.json`
- `mod_conflicts.json`

If something breaks, zip the whole `Logs` folder.
