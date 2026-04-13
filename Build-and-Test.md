# Build and Test

## Prerequisites

- Windows 10 or later
- Visual Studio 2022 Build Tools (Desktop C++)
- CMake

## Configure

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
```

## Build

```powershell
cmake --build build --config Debug
cmake --build build --config Release
```

## Run

```powershell
.\build\bin\Debug\Spaces.exe
```

## Test

```powershell
.\build\Debug\HostCoreTests.exe
```

## VS Code Task Path

In this workspace, the default build task is `Build Spaces Debug` and should be used for fast iteration.

## Build Troubleshooting

- If CMake path mapping gets stale after path moves, clear `build/CMakeCache.txt`, `build/CMakeFiles`, and `build/_deps`, then reconfigure.
- If binary output is missing for installer packaging, confirm Release build succeeded and verify `build/bin/Release/Spaces.exe` exists.

## Manual Validation

- Runtime smoke: [../MANUAL_RUNTIME_SMOKE_TEST.md](../MANUAL_RUNTIME_SMOKE_TEST.md)
- Settings persistence: [../MANUAL_SETTINGS_PERSISTENCE_CHECKLIST.md](../MANUAL_SETTINGS_PERSISTENCE_CHECKLIST.md)
- Theme verification: [../MANUAL_THEME_VERIFICATION.md](../MANUAL_THEME_VERIFICATION.md)
