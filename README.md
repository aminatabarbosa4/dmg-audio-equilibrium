<h1 align="center">DMG Audio Equilibrium - Dynamic Equalizer Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>DMG Audio Equilibrium - dynamic EQ, mid-side processing, six-band equalizer, VST plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="DMG Audio Equilibrium on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Installer</h2>

<p align="center">
  <a href="https://aminatabarbosa4.github.io/dmg-audio-equilibrium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About DMG Audio Equilibrium
​
DMG Audio Equilibrium is a dynamic equalizer plugin from DMG Audio for Windows audio production. It provides six bands with dynamic gain processing and mid-side operation, usable inside VST and VST3 compatible host applications.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.8 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 9 capable card | Dedicated GPU, 1920x1080 display |
| Storage | 200 MB free | 500 MB free on SSD |
| Host | VST3 or VST2 64-bit host | 64-bit host with sidechain support |

## Recipes

### Recipe 1: Tame a boomy kick with dynamic low shelf

Reduce low-end buildup that only appears on loud hits.

1. Insert Equilibrium on the kick channel and open the plugin window.
2. Set Band 1 to Low Shelf and place it around 60 Hz.
3. Enable Dynamic mode on Band 1 and set range to about -4 dB.
4. Set the threshold so reduction triggers only on the loudest hits, then check the gain reduction meter.

**Gotcha:** A fast attack will dull the transient, so start near 20 ms and shorten only if the boom still slips through.

### Recipe 2: De-ess a vocal with a dynamic high band

Control harsh sibilance without dulling the whole take.

1. Load Equilibrium on the vocal track and create Band 6 as a High Shelf at 7 kHz.
2. Switch Band 6 to Dynamic and pull range down to roughly -6 dB.
3. Set attack to about 1 ms and release to 80 ms, then solo the vocal.
4. Adjust threshold until only the "s" and "sh" sounds trigger gain reduction.

**Gotcha:** Setting the band frequency too low will lisp the vocal, so keep the shelf above 6 kHz unless the source demands otherwise.

### Recipe 3: Apply mid-side EQ to widen a pad

Boost the sides and clean the center without touching both channels equally.

1. Open Equilibrium on the pad bus and switch the band section to Mid-Side mode.
2. Select a High Shelf band and set it to Side only, around 4 kHz with +2 dB.
3. Add a Low Shelf band set to Mid only and cut 1 dB at 200 Hz.
4. Compare against bypass and check mono compatibility on the master meter.

**Gotcha:** Heavy side boosts collapse in mono, so keep side moves under 3 dB and always check the mix in mono.

### Recipe 4: Save a custom preset for a mix bus
​
Reuse a proven curve across sessions.

1. Dial in your bands, dynamics and mid-side settings on the mix bus instance.
2. Click the preset menu at the top of the plugin window.
3. Choose Save As, name the preset and confirm the save location.
4. Reload it in a new session from the same preset menu to verify.

**Gotcha:** Presets store band settings only, not host-specific gain staging, so recheck output level after loading.

### Recipe 5: Copy an EQ curve to another track

Match tone between two sources without redialing every band.

1. Select the source instance of Equilibrium and open the preset menu.
2. Save the current settings as a named preset.
3. Insert Equilibrium on the target track and load that preset.
4. Rebalance band gains for the new source before mixing.

**Gotcha:** A curve tuned for one instrument can overcorrect another, so treat the copied preset as a starting point.

### Recipe 6: Automate a dynamic band from the host

Let the DAW ride a band instead of the plugin's internal detector.

1. Enable host automation for the target band's gain parameter.
2. Arm the track for automation write and start playback.
3. Move the band gain at the moments you want the change, then stop.
4. Switch the track to read mode and confirm the curve plays back.

**Gotcha:** Automation resolution depends on your buffer size, so very fast moves may sound stepped at high latency settings.

## FAQ

### How many bands does Equilibrium provide?

Equilibrium offers six fully parametric bands, each configurable as bell, shelf or filter shapes, with dynamic and mid-side options per band.

### Can Equilibrium run as a VST3 plugin?

Yes, Equilibrium installs both VST3 and VST2 64-bit formats for Windows hosts, alongside AAX where supported by the installer.

### Does Equilibrium support sidechain input?

Dynamic bands can be driven by an external sidechain where your host routes one to the plugin, enabling ducking style EQ moves.

### How do I reset a band to default?

Double-click the band's gain value or use the band context menu reset entry to return that band to its flat default.

## Notes

DMG Audio Equilibrium is a product of DMG Audio. Windows, VST and VST3 are trademarks of their respective owners. Feature availability and installer contents may differ between plugin versions.

<!-- m:07ce09853e -->

