# Installing Mods
  This page explains how to install mods for **LOCLM**.

  ## Mod Folder
  LOCLM loads mods from:
  ```text
  Lake of Creatures/loclm/mods/
  ```

  Each mod should usually have its own folder inside mods.
  Example:
  ```
  Lake of Creatures/
  ├─ LakeOfCreatures.exe
  ├─ data.win
  ├─ version.dll
  └─ loclm/
     └─ mods/
        └─ ExampleMod/
           ├─ ExampleMod.dll
           ├─ Other Files
           └─ modinfo.json
  ```


  ## Installing A Mod
  To install a mod:
  1. Download the mod.
  2. Extract it if it is inside a .zip, .rar, or .7z.
  3. Open your game folder.
  4. Open loclm/mods/.
  5. Place the mod folder inside mods.
  6. Launch the game normally.

  ## Correct Mod Structure
  A mod folder should usually contain:
  ```
  ModName/
  ├─ ModName.dll
  ├─ Other files
  └─ modinfo.json
  ```

  The .dll file should usually have the same name as the mod folder.
  Example:
  loclm/mods/TestMod/TestMod.dll
  loclm/mods/TestMod/modinfo.json

  ## Incorrect Structure
  This will usually not work:
  loclm/mods/TestMod.dll

  This may also not work if the actual mod files are nested too deep:
  loclm/mods/TestMod/TestMod/TestMod.dll

  If a mod does not load, check that the .dll is directly inside the mod’s folder.

  ## After Adding Or Removing Mods
  LOCLM generates a cache file:
  ```
 LOCLM_CACHE_data.win
  ```

  If a mod does not appear to load correctly, delete LOCLM_CACHE_data.win from the game folder and launch the game
  again.

  ## Mod Conflicts
  Mods can conflict with each other.
  This can happen when two mods edit the same game code, object, script, or resource.
  If the game crashes or behaves strangely:
  1. Remove all mods.
  2. Add one mod back.
  3. Launch the game.
  4. Repeat until you find the mod causing the issue.

  ## Removing A Mod
  To remove a mod, delete its folder from:
  ```text
  loclm/mods/
  ```

  Then delete:
  ```text
  LOCLM_CACHE_data.win
  ```
  Launch the game again.

  ## Notes

  - Do not put mods next to LakeOfCreatures.exe.
  - Do not replace data.win.
  - Keep each mod in its own folder.
  - If a mod includes install instructions, follow those first.