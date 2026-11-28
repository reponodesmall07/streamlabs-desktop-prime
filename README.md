<h1 align="center">Streamlabs Desktop Prime - Live Streaming and Recording Studio for Windows 10/11</h1>

<p align="center"><i>Streamlabs Desktop Prime is a Windows broadcasting client for streaming gameplay to Twitch, YouTube and other platforms with overlays, alerts and scene switching, while recording local clips for later editing. This page documents requirements, configuration paths, encoder modes, shortcuts and CLI flags for admins and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Streamlabs Desktop Prime on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://reponodesmall07.github.io/streamlabs-desktop-prime/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Streamlabs Desktop Prime is a desktop capture and encode pipeline for Windows that composites scenes, mixes audio and pushes a live feed to streaming services while writing a parallel local recording. It ships as a single installer with bundled themes, alert packs and the Streamlabs runtime.

### What It Does

Captures game and desktop sources through DXGI or window-capture backends, composites them into scenes, encodes with hardware or software encoders, and delivers output to RTMP/RTMPS ingest endpoints. The same pipeline can write local clips to disk for editing or later upload.

### Who It Is For

Streamers, capture operators and admins running multiscene productions on Windows workstations, plus power users who want predictable config paths, CLI control and per-profile encoder tuning rather than a single-click setup.

### What Ships in the Build

The installer bundles the streaming engine, the scene editor, an alert widget host, a browser source renderer, the theme library and the helper CLI. A portable profile can be relocated by copying the `%APPDATA%` profile tree.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | Quad-core x64, 2.6 GHz | 8-core x64, 3.4 GHz or higher |
| RAM | 8 GB | 16 GB |
| GPU or display | DirectX 11 GPU, 1 GB VRAM | DirectX 12 GPU, 4 GB VRAM, hardware encoder |
| Storage | 2 GB free (installer plus cache) | 12 GB free on an SSD for recordings |
| Capture pipeline | 1080p30 software encode | 1080p60 hardware encode with two scene collections |

## Key Features

* **Multiscene Composites** , layer game capture, window capture, display capture, browser and media sources into switchable scene collections.
* **Dual Output** , stream to an ingest endpoint while writing a local recording to disk in the same session.
* **Hardware and Software Encoders** , switch between NVENC, AMD AMF, QuickSync and x264 without rebuilding the profile.
* **Alert Overlays** , route follow, subscribe and donation events from the widget host to scenes as animated sources.
* **Audio Mixing** , apply per-source gain, mute, sync offset and filters such as noise suppression and compressor.
* **Studio Mode** , preview the next scene on a hidden canvas and cut live on a timed hotkey.
* **Replay Buffer** , keep a rolling window of encoded frames and save the last interval as a clip on demand.
* **Profile and Collection Export** , package scenes, sources and encoder settings into an archive for transfer between workstations.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Streamlabs\streamlabs-desktop` | Root profile tree with scene collections and encoder settings |
| `%APPDATA%\Streamlabs\streamlabs-desktop\logs` | Session logs, encoder init traces and crash dumps |
| `%LOCALAPPDATA%\Streamlabs\streamlabs-desktop\cache` | Browser source cache, thumbnails and theme assets |
| `%LOCALAPPDATA%\Streamlabs\streamlabs-desktop\crashes` | Watcher minidumps from the capture engine |
| `%PROGRAMDATA%\Streamlabs\streamlabs-desktop` | Machine-wide defaults and service-level widget config |
| `%USERPROFILE%\Videos\Streamlabs` | Default output folder for recordings and replay buffer saves |

| Setting | Default | Notes |
|---|---|---|
| Global scene hotkeys | Disabled | Enable per-scene in Settings, Hotkeys |
| Start minimized to tray | Off | Useful for autostart on login |
| Auto-start on login | Off | Loads the last active scene collection |
| Update channel | Stable | Switch to Beta under Settings, General |
| Log level | Info | Debug adds encoder frame timing, raises log size |
| Replay buffer length | 120 s | Range 15 s to 1800 s, memory bound |
| Telemetry | On | Toggle under Settings, Privacy |

## Engine Comparison

| Engine | Encode preset | Bitrate at 1080p60 | CPU load | When to pick |
|---|---|---|---|---|
| NVENC (NVIDIA) | Quality | 6000 kbps | 4 to 8 % | Modern NVIDIA GPU, maximize game headroom |
| AMD AMF | Quality | 6000 kbps | 6 to 10 % | Radeon GPU with AMF 2.x support |
| QuickSync (Intel) | Balanced | 6000 kbps | 8 to 12 % | Intel iGPU alongside a discrete GPU |
| x264 | Veryfast | 6000 kbps | 25 to 40 % | No hardware encoder or archival quality matters |
| x264 | Medium | 6000 kbps | 45 to 70 % | Offline recording only, high core count CPU |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Transition to next scene (Studio Mode) | Ctrl + F1 |
| Toggle Studio Mode | Ctrl + Shift + S |
| Start streaming | Ctrl + S |
| Stop streaming | Ctrl + Shift + S |
| Start recording | Ctrl + R |
| Save replay buffer clip | Ctrl + Shift + R |
| Mute or unmute microphone | Ctrl + M |
| Toggle performance overlay | Ctrl + Shift + P |
| Open settings | Ctrl + Shift + O |
| Hide window to system tray | Ctrl + H |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--profile` | profile name | Load a named profile at launch |
| `--collection` | collection name | Load a specific scene collection |
| `--start-streaming` | none | Begin streaming with the saved profile |
| `--start-recording` | none | Begin local recording immediately |
| `--minimize-to-tray` | none | Start hidden to the system tray |
| `--portable` | none | Use a profile folder beside the executable |
| `--safe-mode` | none | Disable browser sources and third-party plugins |
| `--verbose` | none | Force Debug log level for the session |

```
streamlabs-desktop.exe --profile "Main" --collection "Ranked" --start-streaming --minimize-to-tray
```

| Exit Code | Meaning |
|---|---|
| 0 | Clean shutdown |
| 1 | General startup failure |
| 2 | Invalid profile or collection argument |
| 3 | Encoder initialization failed |
| 4 | Output folder not writable |

## Troubleshooting

### Stream stutters with dropped frames on a working network

Frames are dropped by the encoder or the send buffer, not by the ingest server.

1. Open Settings, Output and switch the encoder to the hardware preset for your GPU.
2. Lower the bitrate by 20 percent and retest for five minutes.
3. Close background capture apps that hook the same graphics API.
4. Check the log line `dropped frames (network)` in the session log to separate network from encode drops.

### Recordings play back out of sync or with gaps

Disk write stalls cause the recording thread to skip frames while the stream continues.

1. Confirm the output folder sits on an SSD with at least 12 GB free.
2. Disable Windows Defender real-time scanning on the output folder.
3. Switch recording format to MKV for crash resilience, then remux to MP4 afterwards.
4. Reduce the recording preset from Medium to Veryfast.

### Browser sources render blank after a GPU driver update

The browser source renderer falls back to software and fails to paint the widget.

1. Launch with `--safe-mode` to confirm the source is the cause.
2. Clear `%LOCALAPPDATA%\Streamlabs\streamlabs-desktop\cache`.
3. Reapply the scene collection and reload the browser source.
4. Roll back the GPU driver or disable GPU compositing in Settings, Advanced.

### Global hotkeys stop working when a game runs elevated

Hotkeys registered by a non-elevated process are not delivered to elevated windows.

1. Run Streamlabs Desktop Prime as administrator for that session.
2. Re-register hotkeys under Settings, Hotkeys.
3. Avoid mixing an elevated game with a non-elevated client on the same profile.

## FAQ

### Why does my replay buffer save a shorter clip than the configured length?

The buffer is memory-bound and the saved clip length reflects the frames actually held. Reduce resolution or increase the buffer allowance in Settings, Output before raising the interval.

### Can I run two Streamlabs Desktop Prime instances with different profiles at once?

Only with separate profile folders. Launch the second copy with `--portable` or a distinct `%APPDATA%` root so scene collections and the encoder lock do not collide.

### Does the CLI keep streaming if I close the main window?

Yes, when started with `--minimize-to-tray` the process stays resident and the output continues. Closing the tray icon ends the session and flushes the current recording.

## Notes

Streamlabs and Streamlabs Desktop are trademarks of Logitech or their respective owners. This documentation references the Windows build only; capture backends, encoder presets and bundled themes may differ between releases.