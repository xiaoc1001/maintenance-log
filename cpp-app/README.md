# Maintenance Log (Qt Windows App)

## Build (Windows)

### Requirements
- Qt 6 (Widgets + Network)
- CMake 3.16+
- Visual Studio Build Tools (MSVC)

### Build steps
Run the build, deployment, and installer commands below from the repository root.
These steps assume a Visual Studio (MSVC) multi-configuration generator.

```bash
cmake -S cpp-app -B build
cmake --build build --config Release
```

Executable output:
```
build/Release/MaintenanceLog.exe
```

## Prepare Windows redistributables
After building, collect Qt runtime files next to the executable:

```bash
<Qt6_Install_Path>/bin/windeployqt.exe build/Release/MaintenanceLog.exe
```

This will copy the required Qt DLLs and plugins beside the executable.

## Create installer (Inno Setup)
This repo ships an Inno Setup script at `cpp-app/installer/maintenance-log.iss`.

1. Install Inno Setup.
2. Update `MyAppVersion` if needed.
3. Run the script to produce a Windows installer.

The script expects the following layout under the repository root:
```
build/Release/
  MaintenanceLog.exe
  Qt6*.dll
  platforms/
  styles/
```

The four `Source` paths are relative to `cpp-app/installer/`, so
`..\..\build\Release` selects the build output above. If your Qt deployment
folder is different, update those `Source` entries in the script.

### Build the installer from CLI (optional)
If Inno Setup is installed, you can generate the installer from the command line:

```powershell
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" cpp-app\installer\maintenance-log.iss
```

With the default `OutputDir`, the installer is created at
`cpp-app/installer/Output/MaintenanceLogSetup.exe`.
