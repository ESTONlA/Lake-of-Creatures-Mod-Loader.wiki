# Mod Template

The official LOCLM mod template is included in the GitHub repository.

```text
https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader
```

Template folder:

```text
mod_template/
```

Sample mod:

```text
CreatureProbe
```

## What The Template Demonstrates

The current template demonstrates:

- C# DLL mod entry point.
- `modinfo.json` metadata.
- JSON config loading.
- GML asset loading.
- Main menu button patching.
- Custom main menu tab drawing.
- Back/menu handling.
- Helper methods through `ModContext`.

## Build Output

The template project writes its build output into:

```text
mod_template/CreatureProbe/
```

Expected release-style install folder:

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

Debug builds may include:

```text
CreatureProbe.pdb
Underanalyzer.pdb
UndertaleModLib.xml
```

These are usually optional for release installs.

## modinfo.json

Template source:

```text
mod_template/IncludedFiles/modinfo.json
```

Example:

```json
{
  "modName": "Test Mod - Estonia",
  "authors": ["Unknown Modder"],
  "description": "A LOCLM sample mod that adds a custom main menu tab.",
  "priority": 100
}
```

The built file is copied to:

```text
mod_template/CreatureProbe/modinfo.json
```

## mod-config.json

Template source:

```text
mod_template/assets/data/mod-config.json
```

Current example:

```json
{
  "verboseLogging": true,
  "enableMenuTab": true,
  "mainMenuButtonIndex": 68,
  "backButtonIndex": 69
}
```

Config defaults are defined in:

```text
mod_template/ModConfig.cs
```

## Asset Layout

The template uses:

```text
assets/
+-- code/
|   \-- hooks/
\-- data/
    \-- mod-config.json
```

GML files go inside:

```text
assets/code/
```

JSON/config/data files go inside:

```text
assets/data/
```

## ModContext

The template includes `ModContext.cs`, a helper class for common modding tasks.

Useful methods include:

```csharp
context.Log("Message");
context.Warn("Warning message");
context.LoadJson<T>("data/mod-config.json", required: false);
context.FindReplaceCode(codeName, search, replacement);
context.AppendCodeFromFile(relativePath, codeName);
context.HookCodeFromFile(relativePath, codeName);
context.HookFunctionFromFile(relativePath, functionName);
context.CreateFunctionFromFile(relativePath, functionName);
context.ReplaceObjectEventFromFile(relativePath, objectName, eventType);
context.CreateObject(objectName);
context.PlaceObjectInRoom(roomName, objectToAdd, layerName);
context.RequireObject(name);
context.RequireSprite(name);
context.RequireRoom(name);
context.RequireCodeEntry(name);
context.RequireFunction(name);
context.RequireScript(name);
context.RequireSound(name);
context.RequireVariable(name);
```

## Renaming The Template

If you make a real mod from the template, rename:

- `CreatureProbe.csproj`
- Output folder in the `.csproj`
- Namespace in `.cs` files
- Class name in `loclmMod.cs`
- DLL/folder name
- `IncludedFiles/modinfo.json`
- Text/config values in `assets/data/mod-config.json`

Remember: the mod folder name and DLL name should match.

Example:

```text
MyCoolMod/MyCoolMod.dll
```
