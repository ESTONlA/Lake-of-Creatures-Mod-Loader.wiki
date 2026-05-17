# LOCLM Wiki

Welcome to the official wiki for **LOCLM**, the Lake of Creatures Mod Loader.

LOCLM is a community-made mod loader for **Lake of Creatures**. It lets players load mods from a dedicated folder without manually editing the original game files.

## Quick Links

- [[Installation]]
- [[Installing Mods|Installing-Mods]]
- [[Creating Mods|Creating-Mods]]
- [[Mod Template|Mod-Template]]
- [[Security Scan|Security-Scan]]
- [[Logs and Diagnostics|Logs-and-Diagnostics]]
- [[How LOCLM Works|How-LOCLM-Works]]
- [[Troubleshooting]]
- [[FAQ]]

## Requirements

To use LOCLM, you need:

- Windows 10 or Windows 11.
- A Steam copy of **Lake of Creatures**.
- The game installed locally through Steam.
- The latest LOCLM release.
- Permission to copy files into the game folder.
- Microsoft **.NET Desktop Runtime 10.0 x64** if Windows asks for a runtime.
- Microsoft Visual C++ Redistributable if Windows reports missing native runtime files.

LOCLM is built for the Windows version of Lake of Creatures. Linux, Steam Deck, macOS, and native Proton setups are not officially supported right now.

## .NET Runtime

Players usually only need the runtime if Windows asks for it.

Install:

```text
.NET Desktop Runtime 10.0
Windows x64
```

Official Microsoft download page:

```text
https://dotnet.microsoft.com/en-us/download/dotnet/10.0
```

Do not install the .NET SDK unless you are developing or building LOCLM yourself.

## What LOCLM Does

LOCLM works by launching the game with a generated cache version of `data.win`.

The original file stays untouched:

```text
Lake of Creatures/data.win
```

LOCLM creates and uses:

```text
Lake of Creatures/LOCLM_CACHE_data.win
```

Mods are loaded from:

```text
Lake of Creatures/loclm/mods/
```

Each mod can patch or extend the game before the cache file is written.

For a more technical explanation, read [[How LOCLM Works|How-LOCLM-Works]].

## Important Folders

```text
Lake of Creatures/
+-- LakeOfCreatures.exe
+-- data.win
+-- version.dll
+-- LOCLM_CACHE_data.win
\-- loclm/
    +-- loclm-csharp.exe
    +-- mods/
    +-- disabled_mods/
    +-- quarantine/
    \-- Logs/
```

## Support Logs

All support files are written to:

```text
Lake of Creatures/loclm/Logs/
```

If you need help, zip the whole `Logs` folder and send it to the mod or loader developer.

Useful files include:

- `LOCLM.log`
- `LOCLM_proxy.log`
- `LOCLM_runtime.log`
- `LOCLM_summary.txt`
- `mod_status.json`
- `security_report.json`
- `mod_conflicts.json`

Read more:

- [[Logs and Diagnostics|Logs-and-Diagnostics]]
- [[Troubleshooting]]

## For Players

Start here:

- [[Installation]]
- [[Installing Mods|Installing-Mods]]
- [[Troubleshooting]]

## For Mod Developers

Start here:

- [[Creating Mods|Creating-Mods]]
- [[Mod Template|Mod-Template]]
- [[Modinfo Reference|Modinfo-Reference]]

The official mod template is included in the GitHub repository:

```text
https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader
```

## Credits
Created and maintained by Estonia.
Made by the community, for the community.

LOCLM is based on / inspired by GS2ML by OmegaMetor
