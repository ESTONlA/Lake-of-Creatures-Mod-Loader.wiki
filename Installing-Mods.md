# Installing Mods

LOCLM loads mods from:

```text
Lake of Creatures/loclm/mods/
```

Each mod should usually be installed as its own folder.

## Correct Mod Layout

Example:

```text
Lake of Creatures/
\-- loclm/
    \-- mods/
        \-- MyCoolMod/
            +-- MyCoolMod.dll
            +-- modinfo.json
            +-- assets/
            \-- other dependency files...
```

The folder name and main DLL name should match:

```text
MyCoolMod/MyCoolMod.dll
```

Do not copy only the DLL unless the mod author specifically says that is enough.

## Installing A Mod

1. Download the mod.
2. Extract the mod if it is a `.zip`.
3. Put the full mod folder inside `loclm/mods/`.
4. Launch the game normally through Steam.

## Disabling A Mod

You can disable a mod in several ways.

Move it to:

```text
Lake of Creatures/loclm/disabled_mods/
```

Or add this to its `modinfo.json`:

```json
{
  "enabled": false
}
```

Or create a marker file inside the mod folder:

```text
.disabled
```

## Mod Load Order

LOCLM uses mod metadata to decide load order.

Important fields:

- `priority`
- `dependencies`
- `optionalDependencies`
- `loadAfter`
- `loadBefore`

Lower priority values load earlier unless dependency rules change the order.

## Mod Conflicts

Mods can conflict if they edit the same code, sprite, sound, object, room, button index, menu ID, or global variable.

LOCLM writes conflict information to:

```text
Lake of Creatures/loclm/Logs/mod_conflicts.json
```

Possible conflicts also appear in the in-game LOCLM menu.

Soft conflicts may be harmless if the mods are designed to work together.

## Blocked Mods

LOCLM may block a mod if the security scan finds suspicious behavior.

Blocked mod reports are written to:

```text
Lake of Creatures/loclm/Logs/security_report.json
Lake of Creatures/loclm/Logs/blocked_mods.json
```

Blocked mod marker files are written to:

```text
Lake of Creatures/loclm/quarantine/
```

Security warnings can be false positives, but they are not always false. Only allowlist a mod hash if you trust the mod author and understand the risk.
