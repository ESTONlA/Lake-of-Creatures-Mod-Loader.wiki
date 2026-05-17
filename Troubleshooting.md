# Troubleshooting

This page covers common LOCLM problems.

## First Step

Open:

```text
Lake of Creatures/loclm/Logs/
```

If you need help, zip the whole `Logs` folder.

The most useful file is usually:

```text
LOCLM_summary.txt
```

## Game Does Not Start

Check that the game folder contains:

```text
LakeOfCreatures.exe
data.win
version.dll
loclm/
```

Then check:

```text
loclm/Logs/LOCLM_proxy.log
```

If `LOCLM_proxy.log` does not exist, `version.dll` probably did not load.

Common fixes:

- Put `version.dll` beside `LakeOfCreatures.exe`.
- Put the `loclm/` folder beside `LakeOfCreatures.exe`.
- Launch through Steam.
- Make sure antivirus did not block or delete `version.dll`.
- Install the Microsoft Visual C++ Redistributable if Windows reports missing native runtime files.

## Loader Opens But Game Does Not Relaunch

Check:

```text
loclm/Logs/LOCLM.log
loclm/Logs/LOCLM_summary.txt
```

Common fixes:

- Install .NET Desktop Runtime 10.0 x64.
- Remove broken mods from `loclm/mods/`.
- Delete `LOCLM_CACHE_data.win` and launch again.
- Make sure the game folder is writable.

## Missing .NET Runtime

Install:

```text
.NET Desktop Runtime 10.0
Windows x64
```

Official Microsoft download:

```text
https://dotnet.microsoft.com/en-us/download/dotnet/10.0
```

Players do not need the SDK.

## Bad Image Error

If Windows shows a bad image error for `version.dll`, the most common cause is the wrong DLL architecture or corrupted file.

Fixes:

- Use the latest LOCLM release.
- Make sure the release is for Windows x64.
- Re-extract the release.
- Replace `version.dll`.
- Verify the game files in Steam.

## Mods Do Not Load

Check:

```text
loclm/Logs/mod_status.json
loclm/Logs/failed_mods.json
```

Make sure each mod has its own folder:

```text
loclm/mods/MyCoolMod/MyCoolMod.dll
loclm/mods/MyCoolMod/modinfo.json
```

Do not put all mod DLLs directly inside `mods/`.

## Mod Is Blocked

Check:

```text
loclm/Logs/security_report.json
loclm/Logs/blocked_mods.json
loclm/quarantine/
```

Security warnings can be false positives, but they are not always false.

Only allowlist a hash if you trust the mod author and understand the risk.

## Mods Conflict

Check:

```text
loclm/Logs/mod_conflicts.json
```

Try:

- Test each mod alone.
- Remove one of the conflicting mods.
- Change load order using `priority`, `loadAfter`, or `loadBefore`.
- Ask the mod authors if the conflict is expected.

## Game Updated

LOCLM detects when the game executable or `data.win` hash changes.

If the game updated:

- LOCLM regenerates the cache automatically.
- Mods may still break if the game code changed.
- Test mods one at a time.
- Check for updated mod releases.

## Windows Blocked Mod Files

If a downloaded mod is blocked by Windows:

1. Right-click the file.
2. Open **Properties**.
3. Click **Unblock** if available.
4. Apply.

Only do this for mods you trust.
