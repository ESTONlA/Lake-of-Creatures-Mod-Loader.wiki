# Creating Mods

This page explains how to create mods for LOCLM using the official mod template.

LOCLM mods are C# DLL mods. When the game starts, LOCLM loads each mod DLL, gives it access to the game `data.win`, and lets the mod patch GameMaker code/resources before the game launches.

## Requirements

To create mods, you need:

- Windows.
- .NET SDK 10.0.
- Basic C# knowledge.
- Basic GameMaker/GML knowledge.
- LOCLM installed.
- The `mod_template/` folder from the GitHub repository.

Players only need the .NET Desktop Runtime. Mod developers need the SDK.

## Official Template

Template folder:

```text
mod_template/
```

Included sample mod:

```text
CreatureProbe
```

The sample adds a working main menu button called:

```text
Test Mod - Estonia
```

It opens a custom menu tab and demonstrates simple GML patching.

## How LOCLM Loads Mods

When the game starts, LOCLM:

1. Reads the original `data.win`.
2. Scans `loclm/mods/`.
3. Reads each `modinfo.json`.
4. Validates metadata and dependencies.
5. Runs security checks.
6. Calls the mod's `Load` method.
7. Tracks changed resources.
8. Writes reports to `loclm/Logs/`.
9. Writes `LOCLM_CACHE_data.win`.
10. Launches the game with the cache file.

The original `data.win` is not modified.

## Required Mod Structure

Each mod must be inside its own folder:

```text
loclm/mods/CreatureProbe/
```

The main DLL name should match the folder name:

```text
loclm/mods/CreatureProbe/CreatureProbe.dll
```

Example built template output:

```text
CreatureProbe/
+-- CreatureProbe.dll
+-- CreatureProbe.deps.json
+-- modinfo.json
+-- assets/
+-- GameSpecificData/
+-- UndertaleModLib.dll
\-- Underanalyzer.dll
```

Debug builds may also include `.pdb` files. Those are debug symbols and are usually optional for release.

## Entry Point

The template entry point is:

```text
loclmMod.cs
```

LOCLM searches for a public method named `Load`.

Example:

```csharp
using UndertaleModLib;

namespace CreatureProbe;

public class CreatureProbe
{
    public void Load(int audiogroup, UndertaleData data)
    {
        if (audiogroup != 0)
        {
            return;
        }

        ModContext context = ModContext.Create(data);

        // Your mod code goes here.
    }
}
```

## Build The Template

From the repository root:

```powershell
dotnet build .\mod_template\CreatureProbe.csproj -c Release
```

The output is written to:

```text
mod_template/CreatureProbe/
```

Copy the whole built folder into:

```text
Lake of Creatures/loclm/mods/
```

Do not copy only `CreatureProbe.dll`. The template also needs its assets/config files and dependencies.

## Useful Template Files

```text
mod_template/
+-- CreatureProbe.csproj
+-- loclmMod.cs
+-- ModConfig.cs
+-- ModContext.cs
+-- IncludedFiles/
|   \-- modinfo.json
\-- assets/
    +-- code/
    \-- data/
        \-- mod-config.json
```

## Recommended Workflow

1. Copy `mod_template/`.
2. Rename the project for your mod.
3. Update `IncludedFiles/modinfo.json`.
4. Update `assets/data/mod-config.json`.
5. Edit `loclmMod.cs`.
6. Add or edit GML files in `assets/code/`.
7. Run `dotnet build`.
8. Copy the full output folder into `loclm/mods/`.
9. Launch the game and test the mod by itself first.

## Important Notes

- Mods can conflict if they edit the same resources.
- Keep button indexes unique.
- Keep menu IDs unique.
- Prefer small targeted patches.
- Avoid replacing huge scripts unless necessary.
- Test your mod alone before testing it with other mods.
- Do not edit the original `data.win` directly.
