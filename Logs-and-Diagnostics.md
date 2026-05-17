# Logs and Diagnostics

LOCLM writes support files to one folder:

```text
Lake of Creatures/loclm/Logs/
```

If you need help, zip the whole `Logs` folder and send it to the loader/mod developer.

## Main Files

`LOCLM.log`

Main loader log. Includes loader startup, mod scanning, mod loading, warnings, and errors.

`LOCLM_proxy.log`

Native `version.dll` proxy log. If this file does not exist, the proxy probably did not load.

`LOCLM_runtime.log`

In-game runtime log written by LOCLM's GameMaker hooks.

`LOCLM_summary.txt`

Human-readable troubleshooting summary. Includes loader version, OS version, .NET version, install path, game path/hash, `data.win` hash, warning count, error count, and common next steps.

## Mod Reports

```text
mod_status.json
loaded_mods.json
failed_mods.json
blocked_mods.json
security_report.json
mod_conflicts.json
```

These files help explain which mods loaded, failed, were blocked, or touched the same resources.

## Cache And Game Baseline

`LOCLM_CACHE_manifest.json`

Tracks the current cache fingerprint. LOCLM uses this to decide if the cache is still valid.

`game_baseline.json`

Tracks the game executable and `data.win` hash. LOCLM uses this to warn when the game appears to have updated.

## What To Send For Help

Send this:

```text
loclm/Logs/
```

Do not send your whole game folder.

Do not send `data.win` unless a developer specifically asks and you are allowed to share it.

## If The Game Does Not Open At All

Check:

```text
loclm/Logs/LOCLM_proxy.log
```

If `LOCLM_proxy.log` does not exist, the proxy DLL probably did not load. Common causes:

- `version.dll` is missing.
- `version.dll` is not beside `LakeOfCreatures.exe`.
- The wrong executable was launched.
- Antivirus blocked the DLL.
- The release was extracted into the wrong folder.

## If Mods Fail

Check:

```text
loclm/Logs/failed_mods.json
loclm/Logs/mod_status.json
loclm/Logs/LOCLM.log
```

If a mod is blocked by the security scan, check:

```text
loclm/Logs/security_report.json
```

If mods conflict, check:

```text
loclm/Logs/mod_conflicts.json
```
