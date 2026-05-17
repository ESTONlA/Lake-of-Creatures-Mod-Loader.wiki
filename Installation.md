# Installation

This page explains how to install LOCLM into Lake of Creatures.

## Before You Start

You need:

- Windows 10 or Windows 11.
- Steam version of Lake of Creatures.
- Latest LOCLM release.
- Permission to copy files into the game folder.
- .NET Desktop Runtime 10.0 x64 if Windows asks for it.

## Find The Game Folder

In Steam:

1. Right-click **Lake of Creatures**.
2. Open **Manage**.
3. Click **Browse local files**.

The folder should contain:

```text
LakeOfCreatures.exe
data.win
```

## Install LOCLM

Copy these into the same folder as `LakeOfCreatures.exe`:

```text
version.dll
loclm/
```

Expected layout:

```text
Lake of Creatures/
+-- LakeOfCreatures.exe
+-- data.win
+-- version.dll
\-- loclm/
    +-- loclm-csharp.exe
    +-- loclm-csharp.dll
    +-- mods/
    +-- Logs/
    +-- disabled_mods/
    \-- quarantine/
```

Do not put `version.dll` inside `loclm/`.

Do not put `loclm/` somewhere outside the game folder.

## First Launch

Launch the game normally through Steam.

On first launch, LOCLM should:

1. Open its loader console.
2. Read the original `data.win`.
3. Create `LOCLM_CACHE_data.win`.
4. Relaunch the game using the cache file.

The original `data.win` is not edited.

## After Installing

Mods go here:

```text
Lake of Creatures/loclm/mods/
```

Support logs go here:

```text
Lake of Creatures/loclm/Logs/
```

If something breaks, zip the whole `Logs` folder when asking for help.

## Updating LOCLM

To update LOCLM:

1. Close the game.
2. Replace `version.dll`.
3. Replace the `loclm/` loader files from the new release.
4. Keep your `loclm/mods/` folder if you want to keep installed mods.
5. Launch the game again.

LOCLM will automatically regenerate the cache when the loader version, mods, config files, or original game files change.

## Uninstalling LOCLM

To uninstall:

1. Close the game.
2. Delete `version.dll`.
3. Delete the `loclm/` folder.
4. Delete `LOCLM_CACHE_data.win` if it exists.

Do not delete `data.win`.
