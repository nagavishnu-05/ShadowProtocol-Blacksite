# Release Notes — Shadow Protocol: Blacksite v1.0.0 (Preliminary)

> **Status:** Release Preparation (Phase 9.4) — **not yet publicly published**. Final packaging belongs to Phase 9.5; public release belongs to Phase 9.6.

## Overview
*Shadow Protocol: Blacksite* is a first-person tactical stealth-action game built in Unity 6.6 (URP) for **Windows x64**, featuring a 5-sector campaign (*Project Lazarus*, intended duration ~25–40 minutes).

## Campaign Sectors
1. **Ground Infiltration**
2. **B1 — Security Sector**
3. **B2 — Research Laboratories**
4. **B3 — Blacksite Core**
5. **B4 — Emergency Extraction**

## Key Features
- Stealth, combat, and hybrid progression across 91 enemies (Standard, Heavy, Elite) and 28 security cameras.
- 6 weapons with custom 3D models, ADS, reload, suppressor toggle, fire modes, silent takedowns, and colour-coded ammo pickups.
- Hacking, circuit routing, power restoration, keypad, and decryption security gates.
- Adaptive 7-track background music system and 190 voiced dialogue lines across 8 speakers with radio effects and subtitles.
- Checkpoint Schema v3 persistence with automatic save/restore and separate Display/Graphics/Controls/Audio/Accessibility preferences.

## Default Controls
- `WASD` Move | `Mouse` Look | `Shift` Sprint | `C` / `Ctrl` Crouch | `Space` Jump
- `E` Interact | `LMB` Fire | `RMB` ADS | `R` Reload | `B` Fire Mode | `V` Suppressor
- `1/2/3` Weapon Slots | `F` Silent Takedown | `Q` Distraction Throw | `Tab` Mission Status | `Esc` Pause

## Default Graphics Configuration (PC Preset)
- Output Resolution: `1280×720` (scalable to `1600×900`, `1920×1080`)
- Render Scale: `1.0` (native; `Mobile` preset uses `0.70`)
- Texture Quality: Full | Anti-Aliasing: `2× MSAA` | Shadow Distance: `30 m` | SSAO: Half-resolution

## Reference Hardware Performance (Windows x64 Standalone, D3D11, AC Power)
- Measured on ASUS VivoBook 16 (`i5-12500H`, `Intel Iris Xe`, `16 GB RAM`, Windows 11):
  - `1280×720` (native `RS=1.00`): `107.3–127.9 FPS` avg, `46.3–79.4 FPS` 1% low across all 5 levels.
  - `1920×1080` (native `RS=1.00`): `64.7 FPS` avg, `53.2 FPS` 1% low (`Ground Infiltration`).

## Known Limitations
- Runtime key rebinding is not implemented in `v1.0.0` (Controls tab provides sensitivity, Invert Y, and binding reference).
- Windows x64 only (no Android or macOS/Linux build).
- `AR-47` weapon model is licensed `CC BY-NC 4.0` (non-commercial personal distribution only).
- `DEF-9.3-003` (reported B1 first-person hand motion) was not reproduced in automated `Level02_Security` traces.

## Credits & Attribution
See [CREDITS.md](CREDITS.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
