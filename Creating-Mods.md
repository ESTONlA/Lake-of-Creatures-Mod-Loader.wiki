# Creating Mods

  This page explains how to create mods for **LOCLM** using the official mod template.

  LOCLM mods are C# DLL mods. When the game starts, LOCLM loads each mod DLL, gives it access to the game `data.win`,
  and lets the mod patch GameMaker code/resources before the game launches.

  ## Mod Template
  The official mod template is included in the GitHub repository:

  ```text
  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader/releases
  ```

  Template folder:
  mod_template/

  The included sample mod is called:
  CreatureProbe

  It adds a working main menu button called Test Mod - Estonia and opens a custom menu tab.
 
  ## Requirements
  To create mods, you need:
  - Windows
  - .NET SDK
  - Basic C# knowledge
  - Basic GameMaker/GML knowledge
  - LOCLM installed
  - The mod_template folder from the GitHub repository

  ## How LOCLM Loads Mods
  When the game starts, LOCLM:
  1. Reads the original data.win.
  2. Looks inside loclm/mods/.
  3. Loads each mod folder.
  4. Finds the mod DLL.
  5. Calls the mod’s Load method.
  6. Writes LOCLM_CACHE_data.win.
  7. Launches the game with the patched cache file.

  The original data.win is not modified.

  ## Required Mod Folder Structure
  Each mod must be inside its own folder:
```
  loclm/mods/CreatureProbe/
```
  The DLL name should match the folder name:
```
  loclm/mods/CreatureProbe/CreatureProbe.dll
```
  Example full structure:
```
  Lake of Creatures/
  └─ loclm/
     └─ mods/
        └─ CreatureProbe/
           ├─ CreatureProbe.dll
           ├─ modinfo.json
           ├─ assets/
           │  ├─ code/
           │  │  └─ hooks/
           │  └─ data/
           │     └─ mod-config.json
           ├─ UndertaleModLib.dll
           └─ Underanalyzer.dll
```
  Important: do not place the DLL directly inside mods/. It needs its own folder.

  ## Main Mod Entry Point

  The template entry point is in:
  loclmMod.cs
  The mod class has a Load method:
```C#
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
  LOCLM searches for a public method named Load and calls it.

  ## modinfo.json
  The mod manifest is copied from:
```
  IncludedFiles/modinfo.json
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

  Fields:
  - modName: display/name used by the loader
  - authors: mod author names
  - description: short mod description
  - priority: load order

  Lower priority values load earlier.

  ## mod-config.json
  The template also supports optional config data from:
```
  assets/data/mod-config.json
```
  Current template example:
```json
  {
    "verboseLogging": true,
    "enableMenuTab": true,
    "mainMenuButtonIndex": 68,
    "backButtonIndex": 69
  }
```

  The config model is in:
  ModConfig.cs

  It includes defaults for:
  VerboseLogging
  EnableMenuTab
  MainMenuButtonLabel
  MainMenuButtonIndex
  MenuTabTitle
  MenuTabBody
  BackButtonIndex
  BackButtonLabel

  If a value is missing from mod-config.json, the default from ModConfig.cs is used.

  ## Asset Folders

  The template uses this layout:
```
  assets/
  ├─ code/
  │  └─ hooks/
  └─ data/
     └─ mod-config.json
```

  GML files go inside:
  assets/code/
  JSON/config/data files go inside:
  assets/data/

  GML files are loaded recursively, so subfolders are allowed.
  Example:
```
  assets/code/hooks/obj_ctrl_main_menu_Draw_0.gml
```

  ## ModContext Helper
  The template includes a helper class:
  ModContext.cs
  It handles common tasks like loading assets, logging, finding game resources, and patching code.

  Useful methods include:
```C#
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

  ## Appending GML Code

  The sample appends GML from files.

  Example from the template:
```gml
  context.AppendCodeFromFile(
      "hooks/obj_ctrl_main_menu_Draw_0.gml",
      "gml_Object_obj_ctrl_main_menu_Draw_0",
      ("__MENU_TAB_TITLE__", QuoteGmlString(config.MenuTabTitle)),
      ("__MENU_TAB_BODY__", QuoteGmlString(config.MenuTabBody)));
```
  This loads:
```
  assets/code/hooks/obj_ctrl_main_menu_Draw_0.gml
```
  Then appends it to:
```
  gml_Object_obj_ctrl_main_menu_Draw_0
```

  The template also supports token replacement, such as:
```gml
  __MENU_TAB_TITLE__
  __MENU_TAB_BODY__
```

  ## Find And Replace Patches
  The template can patch existing game code with FindReplaceCode.

  Example:
```gml
  context.FindReplaceCode(
      "gml_GlobalScript_main_menu_spawn_buttons",
      "btn_yy = 4;",
      "btn_yy = 4;\n    global.button_unlock[68] = 1;");
```

  This searches an existing code entry and replaces matching GML text.
  Use this carefully. If the game updates and the searched text changes, the patch may stop working.

  ## Sample Main Menu Mod

  The included sample does these things:
  - Adds a new main menu button
  - Gives it button index 68
  - Adds text for the button
  - Makes the button open menu 7
  - Draws a custom menu tab
  - Lets the player press leave/back to return to the main menu

  Important sample files:
```
  loclmMod.cs
  assets/code/hooks/obj_ctrl_main_menu_Draw_0.gml
  assets/code/hooks/obj_ctrl_main_menu_Step_0.gml
  assets/code/hooks/obj_ctrl_main_menu_Alarm_2.gml
  assets/data/mod-config.json
  IncludedFiles/modinfo.json
```

  ## Building The Template
  From the mod_template folder, run:
```
  dotnet build
```

  The project outputs into:
```
  mod_template/CreatureProbe/
```
  That output folder is the built mod folder.

  ## Installing Your Built Mod
  Copy the built output folder into:
```
  Lake of Creatures/loclm/mods/
```

  Example:
```
  Lake of Creatures/loclm/mods/CreatureProbe/
```

  The final install should contain something like:

  ```text
  CreatureProbe/
  ├─ CreatureProbe.dll
  ├─ CreatureProbe.deps.json
  ├─ CreatureProbe.pdb
  ├─ modinfo.json
  ├─ assets/
  ├─ code/
  ├─ data/
  ├─ GameSpecificData/
  ├─ UndertaleModLib.dll
  ├─ UndertaleModLib.xml
  ├─ Underanalyzer.dll
  └─ Underanalyzer.pdb
 ```

  For release builds, .pdb files are debug symbols and are usually optional. The important files are the mod DLL,
  modinfo.json, the asset/config folders, and the dependency DLLs.

  Use this for the install section too:
  ```md
  Copy the entire built `CreatureProbe/` 
 ```
folder into:
  ```text
  Lake of Creatures/loclm/mods/
 ```
  Do not copy only CreatureProbe.dll. The template mod also needs its copied assets/config files and dependency DLLs.
  Launch the game again.

  ## Renaming The Template

  If you make a real mod from the template, rename these:
  - Project file: CreatureProbe.csproj
  - Output folder in the .csproj
  - Namespace in .cs files
  - Class name in loclmMod.cs
  - DLL/folder name
  - IncludedFiles/modinfo.json
  - Text/config values in assets/data/mod-config.json

  Remember: the mod folder name and DLL name should match.

  Example:
 ```
  MyCoolMod/MyCoolMod.dll
 ```
  ## Important Notes
  - Test your mod by itself before testing with other mods.
  - Mods can conflict if they edit the same code entries.
  - Avoid replacing huge scripts unless necessary.
  - Prefer small targeted patches.
  - Keep button indexes unique if adding menu buttons.
  - Do not edit the original data.win directly.

  ## Recommended Workflow
  1. Copy mod_template.
  2. Rename it for your mod.
  3. Update IncludedFiles/modinfo.json.
  4. Update assets/data/mod-config.json.
  5. Edit loclmMod.cs.
  6. Add or edit GML files in assets/code/.
  7. Run dotnet build.
  8. Copy the built output folder into loclm/mods/.
  9. Launch the game and test.