# Building LOCLM

This page is for contributors who want to build LOCLM from source.

Players do not need this page.

## Requirements

You need:

- Windows.
- .NET SDK 10.0.
- CMake.
- Visual Studio Build Tools with C++ support.
- Git.

## Build Managed Loader

```powershell
dotnet build .\loclm-csharp\loclm-csharp.csproj -c Release
```

Output:

```text
loclm-csharp/bin/Release/net10.0/
```

## Build Proxy DLL

```powershell
cmake -S . -B build/x64
cmake --build build/x64 --config Release --target loclm-cxx
```

Output:

```text
build/x64/loclm-cxx/Release/version.dll
```

## Build Release Folder

Use:

```powershell
.\scripts\build-release.ps1
```

Release layout:

```text
out/bin/
+-- version.dll
\-- loclm/
    +-- loclm-csharp.exe
    +-- mods/
    +-- Logs/
    +-- disabled_mods/
    \-- quarantine/
```

## Formatting Check

```powershell
dotnet format .\loclm-csharp\loclm-csharp.csproj --verify-no-changes --no-restore --include loclm-csharp
```

## Notes

- Do not commit `out/`, `build/`, `dist/`, or generated release zips.
- Build Release for public downloads.
- Debug builds may include extra `.pdb` files and should not be used for normal player releases.
