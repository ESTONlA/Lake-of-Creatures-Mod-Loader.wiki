 # Security Scan
  LOCLM includes a basic security scan system for mods.
  This is **not a real antivirus**. It is a safety scanner that looks for suspicious code patterns before a mod is
  loaded. It can help catch obviously risky behavior, but it cannot guarantee that every unsafe mod will be detected.

  ## What It Does
  Before LOCLM loads a mod, it scans the mod folder for suspicious patterns.
  If LOCLM finds something suspicious, the mod is blocked and will not be loaded.

  LOCLM may block mods that try to use things like:
  - External process launching
  - Shell commands
  - Native Windows API calls
  - Network clients or sockets
  - File deletion or file overwrite calls
  - Windows registry access
  - Runtime code loading

  ## Blocked Mods

  If a mod is blocked, LOCLM will:
  - Skip loading that mod
  - Continue loading the game
  - Show a warning in the loader console
  - Show an in game warning on the main menu

  The warning means LOCLM found something suspicious before the mod was loaded.

  ## False Positives
  Security scan warnings can be false positives.
  A false positive means the mod was blocked even though it may not actually be harmful.
  However, a warning is **not always false**. Do not ignore it blindly.
  Only trust mods from authors or sources you actually trust.

  ## Security Allowlist
  LOCLM supports a security allowlist for trusted false positives.

  The allowlist file is here:
  ```text
  Lake of Creatures/loclm/security_allowlist.json
```
  Default file:
```json
  {
    "allowedModHashes": []
  }
```
  If a mod is blocked, LOCLM prints an allowlist hash in the loader console.

  Example:
```
  [WARN] Allowlist hash for review only: 427C411A8286B26C5BF26FC2AD5E34DDCA8868C4784883391394FF85393DBF9F
```
  To allow that exact mod build, add the hash to security_allowlist.json:
```json
  {
    "allowedModHashes": [
      "427C411A8286B26C5BF26FC2AD5E34DDCA8868C4784883391394FF85393DBF9F"
    ]
  }
```
  Then launch the game again.

  ## Important Allowlist Notes
  Only add a hash if you understand and trust the mod.
  Do not allowlist random blocked mods just because you want them to load.

  The hash is based on the mod files. If the mod updates or changes, the hash may change too. That is intentional.
  If the hash changes after a mod update, review the mod again before allowlisting the new hash.

  ## For Players

  If LOCLM blocks a mod:
  1. Check where you downloaded the mod from.
  2. Check if the mod author explains why it triggers the security scan.
  3. Ask the mod author or the Lake of Creatures Discord if you are unsure.
  4. Only allowlist it if you trust the mod.

  If you do not trust the mod, delete it from:
```
  Lake of Creatures/loclm/mods/
```

  ## For Mod Developers
  If your mod gets blocked, check if your code uses suspicious APIs.

  Common causes include:

  - System.Diagnostics.Process
  - Process.Start
  - cmd.exe
  - powershell
  - DllImport
  - System.Net.Http
  - HttpClient
  - File.Delete
  - Directory.Delete
  - Assembly.Load
  - Convert.FromBase64String

  If your mod has a valid reason to use one of these, explain it clearly on your mod page.
  Players should not have to guess why your mod needs suspicious APIs.

  ## What LOCLM Does Not Do

  LOCLM does not guarantee that a mod is safe.
  LOCLM does not replace common sense.
  LOCLM does not upload mods anywhere.
  LOCLM does not scan your whole computer.
  LOCLM only scans installed mod files before loading them.

  ## Recommended Rule

  If you are unsure, do not allowlist the mod.

