# FAQ
  Frequently asked questions for **LOCLM**, the Lake of Creatures Mod Loader.

  ## What Is LOCLM?
  LOCLM is an unofficial community mod loader for **Lake of Creatures**.
  It lets players load mods from a dedicated folder without manually editing the original game files.

  ## Is LOCLM Official?
  No.
  LOCLM is an unofficial community project and is not affiliated with the developers of Lake of Creatures.

  ## Where Can I Download LOCLM?
  GitHub releases:
  ```text
  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader/releases
```

  ## Where Is The Discord?
  Discord invite:
  [Lake of Creatures](https://discord.com/invite/kQdXU3r2Dn)

  ## Where Is The Steam Page?
  Steam page:
  [Lake Of Creatures](https://store.steampowered.com/app/1808320/Lake_of_Creatures/)

  ## Does LOCLM Replace data.win?
  No.
  LOCLM reads your original:
```
  data.win
```

  Then creates a generated cache file:
```
  LOCLM_CACHE_data.win
```
  The game is launched using the cache file.
  Your original data.win should stay untouched.

  ## Is LOCLM Safe To Uninstall?
  Yes.
  To uninstall LOCLM, delete:
```
  version.dll
  loclm
  LOCLM_CACHE_data.win
```
  Do not delete your original data.win.

  ## Why Is There A version.dll File?
  LOCLM uses version.dll as a proxy loader.
  When the game starts, Windows loads version.dll, which starts LOCLM before launching the game with the patched cache
  file.

  ## Where Do Mods Go?
  Mods go here:
```
  Lake of Creatures/loclm/mods/
```
  Each mod should be inside its own folder.

  ## Can I Put Only The DLL In The Mods Folder?
  Usually, no.
  Most LOCLM mods should be installed as a folder:
```
  loclm/mods/ModName/ModName.dll
```
  Some mods also need assets, config files, or dependency DLLs.
  Always copy the whole mod folder unless the mod author says otherwise.

  ## Do I Need To Delete LOCLM_CACHE_data.win?
  Sometimes.

  Delete it when:
  - You update LOCLM
  - You add or remove mods
  - You update a mod
  - Something looks broken or outdated
  LOCLM_CACHE_data.win is safe to delete.

  ## Can Mods Conflict?
  Yes.
  Mods can conflict if they edit the same game code, object, script, or resource.
  If the game crashes after adding mods, test with one mod at a time.

  ## How Do I Change Mod Load Order?
  Mod load order is controlled by priority in modinfo.json.
  Lower numbers load earlier.
  Example:
```Json
  {
    "modName": "Example Mod",
    "authors": ["Author"],
    "description": "Example description.",
    "priority": 100
  }
```

  ## Where Is The Mod Template?
  The mod template is included in the GitHub repository:
```
  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader
```

  Look for:
  mod_template/

  ## Can I Make My Own Mods?
  Yes.
  Start with the official mod template:
```
  mod_template/
```

  Read the wiki pages:
  - [Creating Mods](Creating-Mods)

  ## Does LOCLM Work On Linux Or Steam Deck?
  LOCLM is currently made for Windows.
  Linux/Steam Deck may work through Proton, but it is not officially supported yet.

  ## The Game Will Not Start. What Should I Do?
  Try this first:
  1. Delete LOCLM_CACHE_data.win.
  2. Remove all mods from loclm/mods/.
  3. Make sure version.dll is next to LakeOfCreatures.exe.
  4. Make sure the loclm folder is also next to LakeOfCreatures.exe.
  5. Launch the game again.
  If it still fails, check the Troubleshooting page.
  - [Troubleshooting](Troubleshooting)

  ## How Do I Report A Bug?
  When reporting a bug, include:
  - What happened
  - What you expected to happen
  - A screenshot of the LOCLM console
  - Your installed mods
  - Your mod folder structure
  - Any error message shown by the game or loader

  Discord:

  [Lake of Creatures](https://discord.com/invite/kQdXU3r2Dn)


  GitHub issues:

  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader/issues
