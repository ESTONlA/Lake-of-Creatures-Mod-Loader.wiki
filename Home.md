 # LOCLM Wiki

  Welcome to the official wiki for **LOCLM**, the Lake of Creatures Mod Loader.

  LOCLM is a community made mod loader for **Lake of Creatures**. It lets players load mods from a dedicated folder
  without manually editing the original game files.

  ## What LOCLM Does

  LOCLM works by launching the game with a generated cache version of `data.win`. Your original `data.win` is left
  untouched.

  Mods are loaded from:

  ```text
  Lake of Creatures/loclm/mods/
  ```
  Each mod can patch or extend the game using the LOCLM modding system.


 ## Requirements

  To use LOCLM, you need:

  - Windows 10 or Windows 11
  - A Steam copy of **Lake of Creatures**
  - The game installed locally through Steam
  - The latest LOCLM release
  - Permission to copy files into the game folder

  LOCLM is built for the Windows version of Lake of Creatures. Linux, Steam Deck, macOS, and native Proton setups are
  not officially supported right now.

  ## .NET Runtime

  If Windows says the loader needs a .NET runtime, install:

  ```text
  .NET Desktop Runtime 10.0
  Windows x64
 ```

  Official Microsoft download page:

  https://dotnet.microsoft.com/en-us/download/dotnet/10.0

  Do not install the .NET SDK unless you are developing or building LOCLM yourself. Players only need the Desktop
  Runtime if Windows asks for it.

  ## Quick Links

  - [Installation](Installation)
  - [Security Scan](Security-Scan)
  - [Installing Mods](Installing-Mods)
  - [Creating Mods](Creating-Mods)
  - [Troubleshooting](Troubleshooting)
  - [FAQ](FAQ)
-
  ## For Players

  If you only want to use mods, start here:
   [Installation](Installation)

  Then read:
  [Installing Mods](Installing-Mods)

  ## For Mod Developers

  If you want to create your own mods, start here:

  - [Creating Mods](Creating-Mods)

  The mod template is available in the GitHub repository:

  https://github.com/ESTONlA/Lake-of-Creatures-Mod-Loader

  ## Important Notes

  - LOCLM is an unofficial community project.
  - Always keep your original data.win unchanged.
  - If something breaks after updating mods or the loader, delete LOCLM_CACHE_data.win and launch again.
  - Mods can conflict if they edit the same game code or resources.

  ## Credits
  Created and maintained by Estonia.
  Made by the community, for the community.