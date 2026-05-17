# FAQ

## Is LOCLM official?

No. LOCLM is an unofficial community project.

## Does LOCLM edit my original data.win?

No.

LOCLM reads:

```text
data.win
```

Then writes:

```text
LOCLM_CACHE_data.win
```

The game is relaunched with the cache file.

## Do I need .NET?

If Windows asks for it, install:

```text
.NET Desktop Runtime 10.0 x64
```

Players do not need the .NET SDK.

## Does LOCLM support Linux or Steam Deck?

Not officially right now.

LOCLM is built for the Windows version of Lake of Creatures and uses a Windows `version.dll` proxy.

## Where do I install LOCLM?

Install it beside:

```text
LakeOfCreatures.exe
```

Correct layout:

```text
LakeOfCreatures.exe
version.dll
loclm/
```

## Where do mods go?

Mods go here:

```text
loclm/mods/
```

Each mod should have its own folder.

## Can I disable a mod without deleting it?

Yes.

Move it to:

```text
loclm/disabled_mods/
```

Or set this in `modinfo.json`:

```json
{
  "enabled": false
}
```

Or create:

```text
.disabled
```

inside the mod folder.

## What should I send when reporting a bug?

Zip this folder:

```text
loclm/Logs/
```

Do not send your whole game folder.

## What if there is no LOCLM_proxy.log?

That usually means the proxy DLL did not load.

Check:

- `version.dll` is beside `LakeOfCreatures.exe`.
- The game was launched from the correct folder.
- Antivirus did not block or delete `version.dll`.
- The correct x64 release is installed.

## Can mods conflict?

Yes.

Mods can conflict if they edit the same resources, scripts, button indexes, menu IDs, or global variables.

Check:

```text
loclm/Logs/mod_conflicts.json
```

## Where can I ask for help?

Use the community Discord or Steam page.
Discord: https://discord.gg/YCByDd5KkV

