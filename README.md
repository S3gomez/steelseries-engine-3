<h1 align="center">Steelseries Engine 3 - Peripheral Control Suite for Windows 10/11</h1>

<p align="center"><i>Steelseries Engine 3 is the official configuration hub for SteelSeries mice, keyboards, and headsets on Windows. This page documents device topology, config file locations, the GG helper CLI, shortcuts, and known Windows fault modes for admins and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Steelseries Engine 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://s3gomez.github.io/steelseries-engine-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Steelseries Engine 3 registers a local service plus a per-user dashboard process that talks to peripherals over USB HID. It persists device profiles to JSON, exposes a helper executable for automation, and syncs RGB presets across linked devices on the same machine.

### What It Does

Maps buttons and macro keys, sets CPI/DPI steps and polling rate per profile, applies lighting presets (or per-zone scenes), manages headset EQ and sidetone, and pushes all of that to onboard memory where the device supports it.

### Who It Is For

Admins imaging shared workstations, competitive players who need per-title profiles, and power users who script peripheral switching through `SSEngine.exe` or the GG helper rather than the GUI.

### What Ships in the Build

The Engine dashboard, the SteelSeries GG launcher layer, a 64-bit local service, the `GG.exe` helper with limited CLI verbs, USB HID drivers for supported devices, and a device database updated independently of the app build.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 (x64) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or better |
| RAM | 2 GB | 4 GB or more |
| GPU or display | 1024x768, integrated GPU | 1920x1080, discrete GPU |
| Storage | 500 MB free | 1 GB free for logs and profiles |
| USB | One free USB-A port, HID-compliant | Powered USB hub for 3+ devices |

## Key Features

* **Button Remapping** , assigns keystrokes, macros, or media keys to any remappable button and stores them per profile.
* **CPI and DPI Tuning** , sets up to five discrete CPI steps per mouse profile with independent X/Y sensitivity.
* **Polling Rate Control** , switches between 125 Hz, 250 Hz, 500 Hz, and 1000 Hz where the device supports it.
* **RGB Sync** , links lighting scenes across Engine-registered devices so color changes propagate in one action.
* **Onboard Memory Push** , writes the active profile to device flash so settings survive a machine swap.
* **Headset EQ and Sidetone** , adjusts equalizer presets, microphone gain, and sidetone level through the Audio tab.
* **Profile Export** , serializes device settings to JSON for backup or deployment across workstations.
* **Engine Service Logging** , writes rotating diagnostic logs with a configurable verbosity level for support escalation.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%PROGRAMDATA%\SteelSeries\SteelSeries Engine 3\` | Shared device database, driver staging, service logs |
| `%LOCALAPPDATA%\SteelSeries\SteelSeries Engine 3\` | Per-user dashboard cache and UI state |
| `%APPDATA%\SteelSeries\SteelSeries Engine 3\profiles\` | Exported user profile JSON files |
| `%PROGRAMDATA%\SteelSeries\SteelSeries Engine 3\logs\` | Rotating service and helper logs |
| `%LOCALAPPDATA%\SteelSeries\GG\` | GG launcher layer state and update metadata |
| `%PROGRAMDATA%\SteelSeries\SteelSeries Engine 3\devices\` | Cached device descriptors and firmware manifests |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| Launch on startup | Enabled | Toggled from Settings, General; also controlled by `SSEngineService` |
| Update channel | Stable | Switchable to Beta; pulls from the SteelSeries CDN |
| Telemetry | Enabled | Anonymous usage reporting; can be disabled per user |
| Log level | Info | Set to Debug for support captures; increases log size |
| Active profile | Default | Per-device; may be overridden by onboard profile |
| RGB brightness | 100% | Applies globally unless a per-device scene overrides |
| Notification popups | Enabled | Trayside device-connect toasts |

## Engine Comparison

| Component | Managed by | Storage | Persistence | Best for |
|-----------|-----------|---------|-------------|----------|
| Engine 3 dashboard | Per-user process | `%LOCALAPPDATA%` cache plus JSON profiles | Requires dashboard running | Full per-title profiles and RGB scenes |
| SteelSeries GG | Launcher layer | `%LOCALAPPDATA%\SteelSeries\GG` | Requires GG running | Unified access to Engine, Sonar, Moments |
| Onboard memory | Device firmware | Device flash | No host software needed | Shared or imaged workstations |
| GG helper CLI | `GG.exe` binary | Invokes running service | Requires service running | Scripted profile and DPI switches |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open Engine dashboard | `Ctrl` + `Shift` + `S` (when Engine is focused) |
| Cycle active profile | `Ctrl` + `Shift` + `P` |
| Toggle RGB on or off | `Ctrl` + `Shift` + `L` |
| Open GG main window | Tray icon, double-click |
| Open Engine from tray | Tray icon, right-click, Engine 3 |
| Reload current profile | `F5` in dashboard |
| Export active profile | `Ctrl` + `E` |
| Import profile | `Ctrl` + `I` |
| Open Settings | `Ctrl` + `,` |
| Reset zoom to 100% | `Ctrl` + `0` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--dpi` | `<cpi>` | Sets active mouse CPI for the current profile |
| `--profile` | `<name>` | Loads a named profile from the profiles directory |
| `--rgb` | `<preset>` | Applies a lighting preset (Static, Breathe, Spectrum) |
| `--device` | `<index>` | Targets a specific device when multiple are connected |
| `--export` | `<path>` | Writes the active profile JSON to the given path |
| `--import` | `<path>` | Loads a profile JSON from disk |
| `--list-devices` | none | Prints connected SteelSeries devices and indexes |
| `--nogui` | none | Runs the command without raising the dashboard window |

```bash
GG.exe --device 0 --profile "FPS" --dpi 800 --rgb Static --nogui
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | Device not found or offline |
| 2 | Invalid flag or argument |
| 3 | Profile load or parse failure |
| 4 | Service not running |

## Troubleshooting

### Device not detected after plug-in

The device appears in Device Manager but Engine does not list it, or the tile stays grayed out.

1. Open Device Manager and confirm the device is enumerated under Human Interface Devices.
2. Stop the `SteelSeries Engine 3` service, then restart it from `services.msc`.
3. Reconnect the device to a directly attached USB-A port, bypassing unpowered hubs.
4. In Engine Settings, General, click Refresh Devices.
5. If still missing, delete the cached descriptor under `%PROGRAMDATA%\SteelSeries\SteelSeries Engine 3\devices\` and relaunch Engine.

### RGB sync drifts between devices

Lighting scenes update on one device but not another on the same machine.

1. Confirm all devices are registered under the same Engine account or local session.
2. In the Engine dashboard, click Sync Lighting to re-push the active scene.
3. Check that no per-device override is pinned on the drifting device.
4. Update Engine to the current build; older builds had a known sync race.
5. If it persists, restart the Engine service and reapply the scene.

### Profile does not survive reboot

Settings revert to defaults after logging in.

1. Confirm Launch on startup is enabled in Engine Settings.
2. Verify that `SSEngineService` is set to Automatic in `services.msc`.
3. Push the profile to onboard memory for devices that support it.
4. Confirm the profile JSON exists under `%APPDATA%\SteelSeries\SteelSeries Engine 3\profiles\`.
5. Re-export the profile and re-import to rebuild the cache.

### Dashboard fails to launch or hangs

Engine shows a splash screen that does not resolve, or the tray icon disappears.

1. End the `SteelSeries Engine 3` and `GG` processes from Task Manager.
2. Clear the per-user cache under `%LOCALAPPDATA%\SteelSeries\SteelSeries Engine 3\`.
3. Run the Engine installer's Repair option.
4. If the hang persists, set log level to Debug and capture `%PROGRAMDATA%\SteelSeries\SteelSeries Engine 3\logs\` for escalation.

## FAQ

### Does Engine 3 need to stay running for remapped buttons to work on a shared workstation?

No, if the device supports onboard memory. Push the profile to the device from the Engine dashboard, then the remaps apply from device flash on any host without the software installed.

### Can I deploy profiles across multiple workstations without a SteelSeries account?

Yes. Export the profile JSON from `%APPDATA%\SteelSeries\SteelSeries Engine 3\profiles\` and import it on each target machine through `GG.exe --import` or the dashboard's Import action. Account sync is optional.

### Why does Engine 3 sometimes show two entries for the same headset?

The device can enumerate both as an HID control surface and as an audio endpoint. Engine lists both; only the HID entry carries lighting, EQ, and sidetone controls. Removing the audio duplicate from the dashboard leaves audio routing intact.

## Notes

Steelseries Engine 3, SteelSeries GG, Sonar, and Moments are trademarks of SteelSeries ApS. This page documents configuration behavior observed on Windows 10 and Windows 11 and is not affiliated with or endorsed by SteelSeries.