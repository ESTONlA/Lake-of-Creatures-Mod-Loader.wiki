 # Troubleshooting
  This page covers common LOCLM problems and how to fix them.

  ## LOCLM Does Not Open When Starting The Game
  Make sure these are in the same folder as `LakeOfCreatures.exe`:
  ```text
  version.dll
  loclm
```
  Correct example:
```
  Lake of Creatures/
  ├─ LakeOfCreatures.exe
  ├─ data.win
  ├─ version.dll
  └─ loclm
```
  If version.dll or the loclm folder is somewhere else, the loader will not start.

  ## Game Does Not Start Or Shows Bad Image Error
  If Windows shows a Bad Image error for version.dll, you are probably using the wrong build.
  Use the x64 LOCLM build.
  The game is 64-bit, so version.dll must also be 64-bit.

  ## Game Launches But Mods Do Not Load
  Check that mods are inside:
```
  Lake of Creatures/loclm/mods/
```
  Each mod should have its own folder:
```
  loclm/mods/ExampleMod/ExampleMod.dll
  loclm/mods/ExampleMod2/Examplemod2.dll
```
  Do not put mod DLLs directly inside mods/.

  Wrong:
```
  loclm/mods/ExampleMod.dll
```
  Correct:
```
  loclm/mods/ExampleMod/ExampleMod.dll
```

  ## Mod Folder Name And DLL Name
  LOCLM expects the mod DLL to match the mod folder name.
  Example:
```
  loclm/mods/TestMod/TestMod.dll
```
  If your folder is named TestMod, the DLL should usually be named:
```
  TestMod.dll
```

  ## Delete The Cache File

  LOCLM creates:
  LOCLM_CACHE_data.win

  If anything acts weird after updating LOCLM or changing mods, delete this file and launch again.
  This file is safe to delete.

  Do not delete or replace your original:
  data.win

  ## Game Crashes After Adding A Mod
  A mod may be broken or conflicting with another mod.
  Try this:
  1. Remove all mods from loclm/mods/.
  2. Delete LOCLM_CACHE_data.win.
  3. Launch the game with only LOCLM installed.
  4. Add one mod back.
  5. Delete LOCLM_CACHE_data.win.
  6. Launch again.
  7. Repeat until you find the mod causing the issue.

  ## A Mod Conflicts With Another Mod
  Mods can conflict if they edit the same game code, object, script, or resource.
  If two mods conflict, try changing load order using priority in modinfo.json.

  Lower priority values load earlier.

  Example:
```json
  {
    "modName": "Example Mod",
    "authors": ["Author"],
    "description": "Example description.",
    "priority": 100
  }
```

  ## Loader Says A DLL File Does Not Exist
  Check the mod folder structure.
  LOCLM looks for:
```
  loclm/mods/ModName/ModName.dll
```
  Example:
```
  loclm/mods/CoolMod/CoolMod.dll
```
  If the DLL has a different name, rename either the folder or the DLL so they match.

  ## Loader Says modinfo.json Is Invalid
  Open the mod’s modinfo.json and check that it is valid JSON.
  Example:
```json
  {
    "modName": "Example Mod",
    "authors": ["YourName"],
    "description": "A simple mod.",
    "priority": 100
  }
```

  Common mistakes:
  - Missing commas
  - Using single quotes instead of double quotes
  - Missing closing brackets
  - Invalid trailing text after the JSON

  ## LOCLM Console Closes Too Fast
  Start the game from the game folder or through Steam and watch the loader console.
  If the console closes before you can read the error, try launching the game from a terminal so the output stays
  visible.

  ## Steam Launches The Game But LOCLM Does Not Start
  Check that version.dll is next to LakeOfCreatures.exe.
  Steam should still load LOCLM if the files are installed correctly.

  If it does not:
  1. Verify version.dll is in the game folder.
  2. Verify the loclm folder is in the game folder.
  3. Delete LOCLM_CACHE_data.win.
  4. Launch again.

  ## The Game Opens With A Generated Cache File
  This is normal.

  LOCLM launches the game using:
```
  LOCLM_CACHE_data.win
```
  This is the patched cache file. Your original data.win stays untouched.

  ## In Game LOCLM Button Is Missing

  Try these steps:
  1. Delete LOCLM_CACHE_data.win.
  2. Make sure you copied the newest loclm folder.
  3. Make sure you copied the newest version.dll.
  4. Launch the game again.
  If the button is still missing, LOCLM may not be installed correctly or the loader may not be running.

  ## Still Broken?
  When asking for help, include:

  - What you were trying to do
  - A screenshot of the LOCLM console
  - The mod folder structure
  - The full error message
  - Which mods you installed
  - Whether deleting LOCLM_CACHE_data.win helped