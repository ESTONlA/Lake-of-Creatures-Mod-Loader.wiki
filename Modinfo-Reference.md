# modinfo.json Reference

Every LOCLM mod should include:

```text
modinfo.json
```

It belongs in the root of the mod folder:

```text
loclm/mods/MyCoolMod/modinfo.json
```

## Example

```json
{
  "modName": "Example Mod",
  "authors": ["Example Author"],
  "description": "Example LOCLM mod.",
  "priority": 100,
  "enabled": true,
  "minLoaderVersion": "0.6.0-beta",
  "maxLoaderVersion": "",
  "supportedGameVersions": ["*"],
  "dependencies": [],
  "optionalDependencies": [],
  "incompatibleWith": [],
  "loadAfter": [],
  "loadBefore": []
}
```

## Required Fields

`modName`

Display name used by LOCLM. Must not be empty.

`authors`

List of mod authors. Must contain at least one name.

`description`

Short description of the mod.

`priority`

Base load order value. Lower values load earlier unless dependency/load rules change the order.

## Optional Fields

`enabled`

Set to `false` to disable the mod without deleting it.

`minLoaderVersion`

Minimum LOCLM version required by the mod.

`maxLoaderVersion`

Maximum LOCLM version supported by the mod.

`supportedGameVersions`

Allowed game versions. LOCLM currently accepts:

- `*`
- `any`
- A prefix of the current `data.win` SHA256 hash.
- A prefix of the current game executable SHA256 hash.

`dependencies`

Mods that must be loaded for this mod to work.

`optionalDependencies`

Mods this mod can use if installed, but does not require.

`incompatibleWith`

Mods that should not be loaded together with this mod.

`loadAfter`

Mods this mod should load after.

`loadBefore`

Mods this mod should load before.

## Validation Rules

LOCLM validates:

- `modName` is present.
- `authors` contains at least one author.
- `modName` is not too long.
- Author names are not too long.
- `description` is not too long.
- `priority` is inside the allowed range.
- The expected DLL exists.

Expected DLL:

```text
MyCoolMod/MyCoolMod.dll
```

If the mod folder is named `MyCoolMod`, the main DLL should be named `MyCoolMod.dll`.

## Generated Reports

Mod loading reports are written to:

```text
loclm/Logs/mod_status.json
loclm/Logs/loaded_mods.json
loclm/Logs/failed_mods.json
loclm/Logs/blocked_mods.json
```

Security status is written to:

```text
loclm/Logs/security_report.json
```
