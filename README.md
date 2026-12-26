# Shadow Protocol: Blacksite

![Shadow Protocol: Blacksite â€” Main Menu](docs/media/screenshots/01_main_menu_720p.png)

> A first-person tactical stealth-action campaign set inside **Blacksite-07**, a classified underground research facility. Built with **Unity 6.6 (URP)** and **C#** for **Windows x64**.

**Version:** `v1.0.0` | **Platform:** Windows x64 | **Engine:** Unity `6000.6.12f1` (URP) | **Price:** Free, non-commercial

> **Repository Note:** This is the **public game distribution and portfolio showcase repository**. The full Unity development source repository is **private** (containing proprietary project code and gitignored third-party raw art dependencies). Downloadable builds are published via [GitHub Releases](https://github.com/nagavishnu-05/ShadowProtocol-Blacksite/releases).

---

## Project Overview

In *Shadow Protocol: Blacksite*, you play as operative **Raven**, guided remotely by handler **Echo**, tasked with infiltrating the subterranean **Blacksite-07** complex and uncovering the truth behind **Project Lazarus**. Choose between stealth, direct combat, or hybrid tactics across five interconnected sectors featuring surveillance cameras, keycard clearances, circuit routing puzzles, voiced radio dialogue, and adaptive music.

*(Intended campaign duration: ~25â€“40 minutes.)*

---

## Key Features

- **Five-Level Narrative Campaign:** *Ground Infiltration* â†’ *B1 Security Sector* â†’ *B2 Research Laboratories* â†’ *B3 Blacksite Core* â†’ *B4 Emergency Extraction*.
- **Tactical Stealth & Combat:** Crouch/stealth traversal, ADS, recoil, reload, suppressor toggle, fire modes, silent takedowns, distraction throws, and **6 custom weapon models**.
- **Enemy AI & Security Systems:** **91 permanent enemies** across three archetypes (`52` Standard, `21` Heavy, `18` Elite), **28 security cameras**, sector alert propagation, alarm/lockdown states, and hacking interactions.
- **Interactive Security Puzzles:** Keypads, circuit routing matrices, power restoration, decryption terminals, and credential-gated elevators.
- **Checkpoint Persistence (Schema v3):** Automatic save/restore preserving player health, armour, inventory, enemy states, security states, objectives, and dialogue progression.
- **Audio & Voice Acting:** **190 voiced dialogue lines** across **8 speakers** with radio processing and subtitles, plus **7 adaptive Kevin MacLeod music tracks** (`CC BY 4.0`).
- **Holographic Interface:** Responsive Tactical HUD, Mission Status (`TAB`) journal with 4 tabs, scrollable Intelligence Document Reader, Main Menu, Settings, and Pause Menu.
- **Configurable Graphics & Accessibility:** `PC` (native `1.0` render scale) and `Mobile` (`0.70`) presets, resolution scaling (`720p` / `900p` / `1080p`), MSAA, shadow distance, HUD scale, and subtitle customization.

---

## Screenshots

| Main Menu (`1280Ã—720`) | Ground Infiltration (`1280Ã—720`, Native `RS=1.00`) |
|---|---|
| ![Main Menu](docs/media/screenshots/01_main_menu_720p.png) | ![Ground Infiltration 720p](docs/media/screenshots/02_ground_infiltration_720p.png) |

| Ground Infiltration (`1920Ã—1080`, Native `RS=1.00`) | B3 Blacksite Core Combat (`1280Ã—720`) |
|---|---|
| ![Ground Infiltration 1080p](docs/media/screenshots/03_ground_infiltration_1080p.png) | ![Blacksite Core Combat](docs/media/screenshots/04_blacksite_core_combat.png) |

---

## Installation (Windows x64)

1. Download **`ShadowProtocol-Blacksite-v1.0.0-Windows-x64.zip`** (`~269.87 MiB`) from [GitHub Releases](https://github.com/nagavishnu-05/ShadowProtocol-Blacksite/releases).
2. *(Optional)* Verify integrity against **`ShadowProtocol-Blacksite-v1.0.0-Windows-x64.zip.sha256`**.
3. **Extract the entire ZIP archive** into a folder before running (do **not** launch from inside the ZIP).
4. Run **`ShadowProtocol.exe`**. No Unity Editor or external installer is required.

> **SmartScreen Note:** `ShadowProtocol.exe` is an unsigned independent personal release. Verify the SHA-256 checksum before launching.

---

## Controls

| Action | Binding | Action | Binding |
|---|---|---|---|
| Move | `W / A / S / D` | Fire | `Left Mouse Button` |
| Look | `Mouse` | Aim Down Sights (ADS) | `Right Mouse Button` |
| Sprint | `Left Shift` | Reload | `R` |
| Crouch | `C` / `Left Ctrl` | Fire Mode / Suppressor | `B` / `V` |
| Jump | `Space` | Weapon Slots | `1` / `2` / `3` |
| Interact / Hold | `E` | Silent Takedown | `F` |
| Distraction Throw | `Q` | Mission Status / Pause | `Tab` / `Escape` |

---

## Tested Hardware & Performance

Verified on **Windows 11**, **ASUS VivoBook 16** (`Intel Core i5-12500H`, `Intel Iris Xe Graphics`, `16 GB RAM`, Direct3D 11, AC power, Best Performance mode, native `PC` preset `RS=1.00`, half-resolution SSAO):

| Level / Resolution | Average FPS | 1% Low FPS |
|---|---:|---:|
| Ground Infiltration (`1280Ã—720`) | `127.9` | `78.8` |
| B1 Security Sector (`1280Ã—720`) | `119.5` | `79.4` |
| B2 Research Laboratories (`1280Ã—720`) | `111.4` | `62.5` |
| B3 Blacksite Core (`1280Ã—720`) | `107.3` | `46.3` |
| B4 Emergency Extraction (`1280Ã—720`) | `108.7` | `60.5` |
| Ground Infiltration (`1920Ã—1080`) | `64.7` | `53.2` |

*Measurements are from the Windows x64 standalone Development profiling build (`~512â€“972 MiB` working set). Untested hardware is not guaranteed.*

---

## Engineering Documentation

- **[Technical Architecture](docs/TECHNICAL_ARCHITECTURE.md):** System design, assembly boundaries, persistence schema v3, audio, AI, and rendering pipeline.
- **[Engineering Case Study](docs/ENGINEERING_CASE_STUDY.md):** Key engineering challenges, profiling discoveries, and evidence-backed fixes.
- **Verified Automated Baseline:** `620/620` executed functional tests passed (`12/12` Standalone Core, `354/354` EditMode, `254/254` Default GPU PlayMode; `24` `[Explicit]` tests excluded from default run).
- **Release Package:** `0` build errors, `0` warnings, `6` production scenes, `269.87 MiB` portable ZIP, verified SHA-256.

---

## Credits & Licensing

- **[CREDITS.md](CREDITS.md)** â€” Complete developer, music, voice, 3D model, and SFX credits.
- **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** â€” Compiled-game distribution and third-party asset licence summary.
- **[CHANGELOG.md](CHANGELOG.md)** & **[RELEASE_NOTES.md](RELEASE_NOTES.md)** â€” Version history and player notes.
- *Distribution note:* **AR-47** (`CC BY-NC 4.0`) restricts distribution to **free, non-commercial personal use only**. All proprietary project materials remain copyright of the developer; third-party assets remain subject to their respective licences.

---

## Developer

**Nagavishnu Karthik B S** â€” *Independent Game Developer*
- Email: [nagavishnukarthikbs@gmail.com](mailto:nagavishnukarthikbs@gmail.com)
- LinkedIn: [linkedin.com/in/naga-vishnu-karthik-b-s](https://www.linkedin.com/in/naga-vishnu-karthik-b-s)
- GitHub: [github.com/nagavishnu-05](https://github.com/nagavishnu-05)
- Portfolio: [vish-portfolio-xi.vercel.app](https://vish-portfolio-xi.vercel.app/)
