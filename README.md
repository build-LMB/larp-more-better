# larp-more-better v0.5.0

**Audio Crackling Fixed.** Bounded audio decoder and DSP worker pools and higher mix thread priority keep audio playing under heavy CPU load. Windows execution-speed throttling no longer slows audio work when the game loses focus.

This release also fixes DLSS Ray Reconstruction above Balanced and adds opt-in Reflex 2 Frame Warp and 3x/4x DLSS Multi Frame Generation on supported GPUs. Wave 5 updates the shader compiler and tuning table and improves memory and descriptor handling.

> [!IMPORTANT]
> **Up-to-Date NVIDIA Drivers Required.** If you use an NVIDIA GPU, install an up-to-date driver before running this build. Outdated drivers can cause crashes, DLSS or Frame Generation errors or visual artifacts.

The release requires your own copy of the game (`game_scarlett_master.exe`).

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [larp-more-better.7z](../../releases) | Run installer → launch larp-more-better |

## Getting started

1. Open `launcher.cmd` and choose the folder containing `game_scarlett_master.exe` on the Setup tab.
2. Choose High End PC, XSX or Series S in the launcher, then click Play. Use **Import saves** to bring over saved games.
3. After setup, `high-end-pc.cmd`, `series-x.cmd` and `series-s.cmd` can start the game directly. A shortcut applies its preset on the first launch, when you switch presets or when the preset file changes. It keeps your saved resolution and borderless choices. Changes you make in F10 carry over to repeat launches of the same preset.

The launcher selects `bin\larp-znver5.exe` on AMD Zen 5 and `bin\larp.exe` on other supported x86-64-v3 CPUs. Set `LARP_CPU_VARIANT = x86-64-v3` or `LARP_CPU_VARIANT = znver5` in `env.ini` to select a build manually. VISE 0.3.1 opens with F4 or Insert. Set `vise = off` in `options.ini` to disable it.

## Graphics and frame generation

- **Reflex 2 Frame Warp** is off by default. Choose **DLSS** as the frame generator and select **3x** or **4x** on supported hardware. Turn on **Reflex 2 Frame Warp** on the NVIDIA tab and restart. You can also use `frame_warp = on` in `options.ini`.
- **Skodar** stays on real frames when the game provides no valid camera. Its frame generation history restarts when the camera returns or the render or output size changes. Setup checks for the Streamline files Skodar needs.
- **DLSS Ray Reconstruction** works in Quality, Ultra Quality and DLAA. It uses NVIDIA's default model selection, checks the size of all three G-buffer guides and filters invalid samples before decoding them. The engine waits for the GPU to finish using old features when you switch modes in F10. If feature creation, guide decoding or evaluation fails while the device is healthy, the current frame retries with DLSS Super Resolution.
- The default frame cap is 60 FPS and the desired frame rate is 30 FPS. You can change both in F10. **High End PC** uses Medium sun shadows, turns off variable rate shading and keeps `sync_interval = 2`.
- **Game > Effects** includes switches for **Depth of field** and **Screen vignette**. The vignette switch works in SDR and HDR.

## Launcher settings

- On an in-place upgrade, the launcher backs up existing settings and keeps your game choices, options, Diagnostics variables, mods and HDR calibration. **Reset all** applies defaults after confirmation.
- Starting the game from the launcher keeps explicit `default` values saved in your presets. The launcher fills in the frame cap, desired frame rate and upscaler mode when those settings are missing.
- **Display > Output resolution from > This monitor** uses the monitor size for the current session. The saved F10 resolution remains available when you switch back. Choose **Borderless fullscreen** on the Display tab to launch borderless.
- **Diagnostics > Driver & XMP/EXPO check** is on by default. The launcher can flag an old driver or memory running below its rated speed. Set `system_checks = off` in `options.ini` to turn off the checks.
- The Windows game process requests that the display and system stay awake while playing. The request ends when the game exits.
- The NVIDIA profile setup recognizes shader heap settings in both application profiles and the base profile. You can write the selected driver options from the NVIDIA tab.
- This build uses `cache-w5-experimental` for its shader cache. The first launch populates this folder. `env.ini` can override the runtime defaults in BUILD.txt.

## Integrity and license

The package includes the source-compiled shader replacements and the 92-entry tuning table. File hashes are in SHA256SUMS.txt.

See THIRD-PARTY.md and THIRD-PARTY.txt for runtime license notices. The engine source is GPL-3.0-or-later. See LICENSE.
