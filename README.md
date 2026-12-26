# Beam Auto Android

Experimental real-time Android smartphone mirroring for BeamNG.drive.

The project displays the Android screen as a vehicle-relative perspective
projection inside BeamNG.drive and provides one-pointer mouse input, Android
rotation handling and an experimental spatial audio path.

## Current architecture

```text
Android
  -> scrcpy Matroska over Windows named pipe
  -> H.264
  -> native C++ FFmpeg decoder
  -> JPEG
  -> ImDisk RAM-backed staging
  -> BeamNG VFS
  -> ImTextureHandler
  -> vehicle-relative ImGui AddImageQuad
```

The runtime does not require Python. The BeamNG Lua mod and the native runtime
are distributed separately.

## Requirements

- Windows x64;
- BeamNG.drive 0.40.1.0 or a compatible version;
- an Android phone connected over USB with USB debugging enabled and the RSA
  authorization prompt accepted;
- ImDisk / ImDisk Toolkit installed and `imdisk.exe` available in `PATH` (the
  installer archive is bundled in the runtime package);
- administrator rights for the runtime GUI (it embeds a `requireAdministrator`
  UAC manifest).

## Repository layout

- `prototype/android_probe_mod/` — Lua mod, native C/C++ sources and tools;
- `release/` — ready-to-use ZIP packages and documentation;
- `scrcpy-win64-v5.0.1/` — bundled ADB/scrcpy release files;
- `docs/` — project research, architecture notes and implementation memory
  (`PLAN.md`, `PROJECT_MEMORY.md`, `INSTALLED_GAME_RESEARCH.md`,
  `REFERENCE_AUDIT.md`, `TEAM.md`).

## Releases

- [BeamNG mod](release/beam_auto_android_probe_mod.zip)
- [Native media runtime](release/beam_auto_android_media_runtime.zip)
- [Русская инструкция](release/README_BEAM_AUTO_ANDROID_RU.md)
- [English instructions](release/README_BEAM_AUTO_ANDROID_EN.md)

The runtime package includes the native GUI, C++ producer, required runtime
DLLs (including `avformat` for Matroska demux), bundled ADB/scrcpy and the
ImDisk installer archive. ImDisk must be installed manually with administrator
privileges.

## Quick start

1. Install ImDisk from `dependencies\ImDisk\ImDiskTk64.zip` inside the runtime
   package.
2. Extract the BeamNG mod into the BeamNG user `mods` directory.
3. Extract the native runtime into a separate directory.
4. Enable Android USB debugging and accept the RSA authorization prompt.
5. Check the device from the extracted runtime directory (the repository root
   has the same bundled copy):

   ```powershell
   .\scrcpy-win64-v5.0.1\adb.exe devices
   ```

   The phone must report `device`, not `unauthorized`.
6. Start `beam_auto_android_media_gui.exe` (it requests administrator rights
   itself) and press `Start`.
7. If the screen does not appear in BeamNG, press `Ctrl+L` once.

See the Russian or English README for the complete installation, rotation,
touch, Hide/Show, Stop/Start and troubleshooting instructions.

## Status and scope

This is an experimental proof-of-concept. The current target is Windows x64
and BeamNG.drive 0.40.1.0 or a compatible version. Video projection and automatic
handshake recreation were checked on BeamNG 0.40.1.0 with Nothing A059P / Android
16. Real touch alignment after the coordinate-range fix is not yet confirmed;
compatibility with every vehicle and Android device has not been established.

The project is not tied to the stock Vivace multimedia screen and does not add
physical JBeam nodes, beams or flexbodies to the vehicle.

Known limitations:

- real touch alignment after the coordinate-range fix is not yet confirmed;
- video projection was verified only on BeamNG 0.40.1.0 with Nothing A059P /
  Android 16, other vehicles and Android devices are untested;
- Windows x64 only; rebuilding the native runtime requires MSYS2 UCRT64 with
  FFmpeg and libjpeg-turbo (see `prototype/android_probe_mod/native/README.md`);
- the legacy PowerShell window-capture scripts in `prototype/android_probe_mod/tools/`
  are diagnostics only and must not be used as the video transport.

## License

No license file is included in this repository yet.
