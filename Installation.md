 # Installation

  This page explains how to install **LOCLM**, the Lake of Creatures Mod Loader.

  ## Requirements
  Before installing LOCLM, make sure you have:
  - A working Steam install of **Lake of Creatures**
  - The latest LOCLM release from GitHub

  ## Download LOCLM
  Download the latest LOCLM release.
  
  GitHub:
  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader/releases

  ## Find Your Game Folder
  Open your Lake of Creatures install folder.
  For Steam, the default location is usually:
  ```text
  C:\Program Files (x86)\Steam\steamapps\common\Lake of Creatures
  ```

  The folder should contain:
  LakeOfCreatures.exe
  data.win
  Other files

  ## Install The Loader
  Copy these into the Lake of Creatures game folder:
  version.dll
  loclm

  After installing, your game folder should look similar to this:
  Lake of Creatures/
  ├─ LakeOfCreatures.exe
  ├─ data.win
  ├─ Other files
  ├─ version.dll
  └─ loclm

  Do not replace or delete your original data.win.

  ## Launch The Game
  Start the game normally through Steam or by running:
  LakeOfCreatures.exe

  If LOCLM is installed correctly, the loader console will open first. LOCLM will then generate:
  LOCLM_CACHE_data.win
  After that, the game will launch using the generated cache file.

  ## Updating LOCLM
  To update LOCLM:
  1. Delete the old version.dll.
  2. Delete the old loclm folder.
  3. Copy in the new version.dll.
  4. Copy in the new loclm folder.
  5. Delete LOCLM_CACHE_data.win if it exists.
  6. Launch the game again.

  ## Uninstalling LOCLM
  To uninstall LOCLM, remove these from the game folder:
  version.dll
  loclm
  LOCLM_CACHE_data.win

  Your original data.win should remain untouched.

  ## Important Notes
  - LOCLM uses version.dll as a proxy loader.
  - The original data.win is not modified.
  - LOCLM_CACHE_data.win is safe to delete.
  - If something breaks after updating, delete LOCLM_CACHE_data.win and relaunch the game.# 