# Security Scan

LOCLM includes a basic security scan for mod DLLs.

The goal is not to replace antivirus software. The goal is to catch obviously risky mod behavior before LOCLM loads the mod.

## What Happens

When LOCLM loads mods, it:

1. Finds the mod DLL.
2. Calculates the mod hash.
3. Scans the DLL for suspicious behavior.
4. Blocks the mod if the scan finds risky behavior.
5. Writes a report to `loclm/Logs/security_report.json`.
6. Shows a warning in the loader and in-game menu.

## Important Warning

A security warning can be a false positive.

But it is not always false.

Do not allowlist a mod just because you want it to load. Only allowlist a hash if you trust the mod author, understand what the mod is doing, and accept the risk.

## Reports

Security reports are written to:

```text
Lake of Creatures/loclm/Logs/security_report.json
Lake of Creatures/loclm/Logs/blocked_mods.json
```

Blocked mod marker files are written to:

```text
Lake of Creatures/loclm/quarantine/
```

## Allowlist

The allowlist file is:

```text
Lake of Creatures/loclm/security_allowlist.json
```

Example:

```json
{
  "allowedModHashes": [
    "PUT_TRUSTED_MOD_SHA256_HASH_HERE"
  ]
}
```

Only add hashes for mods you trust.

## Finding A Mod Hash

LOCLM prints the hash while loading:

```text
[INFO] "Example Mod" Hash "ABC123..."
```

The hash also appears in:

```text
loclm/Logs/security_report.json
loclm/Logs/mod_status.json
```

## Best Practice For Players

- Download mods from trusted sources.
- Do not run random DLLs from unknown people.
- Keep mods in their own folder.
- If LOCLM blocks a mod, remove it unless you know exactly why it was blocked.
- If unsure, send `loclm/Logs/security_report.json` to the mod author.

## Best Practice For Mod Developers

- Avoid suspicious APIs unless absolutely necessary.
- Do not download or execute external programs.
- Do not modify files outside the mod/game folder without clear user consent.
- Keep your source code public if possible.
- Explain why your mod needs any risky behavior.
