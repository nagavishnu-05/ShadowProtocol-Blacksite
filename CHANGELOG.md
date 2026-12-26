# Changelog — Shadow Protocol: Blacksite

## [1.0.0] — Release Preparation (Phase 9.4 — Pre-Packaging)

### Added & Completed (Phases 0–9.4)
- Complete 5-level tactical stealth-action campaign (*Ground Infiltration*, *B1 Security Sector*, *B2 Research Laboratories*, *B3 Blacksite Core*, *B4 Emergency Extraction*).
- 91 permanent enemies (52 Standard, 21 Heavy, 18 Elite), 28 security cameras, 103 campaign markers, 6 weapon models, opening cinematic, and 42-second ending cinematic (*Project Lazarus*).
- Centralized audio architecture with 7 adaptive Kevin MacLeod music tracks (`CC BY 4.0`), 190 voiced dialogue lines across 8 speakers, and radio processing.
- Holographic Tactical HUD, Main Menu, Settings, Pause Menu, Mission Status (`TAB`) interface, and Checkpoint Schema v3 persistence.
- Release configuration: `bundleVersion = 1.0.0`, default window `1280×720`, 6 production scenes only (prototype scenes excluded from build), `CREDITS.md`, `THIRD_PARTY_NOTICES.md`, `RELEASE_NOTES.md`.

### Fixed & Optimized (Phases 9.1–9.3)
- Half-resolution SSAO (`Downsample: 1`) and native `1.0` default `PC` render scale (`107.3–127.9 FPS` avg at `720p`, `64.7 FPS` at `1080p` on Intel Iris Xe, AC power).
- Raised 720p metadata typography sizes in Main Menu & Holographic UI Theme.
- Fixed runtime dropped ammo & weapon pickup magenta shader defect (`DEF-9.3-001`) by assigning explicit URP `Lit` material.
- Fixed runtime ammo crate category band colours defaulting to Amber (`DEF-9.3-001`) by refreshing tint after `Configure()`.
- Fixed Mission Status (`TAB`) card border clipping and replaced exposed internal IDs (`CAMP_CRED_01_ENTRY`, `CAMP_PWR_L01_TRANSIT`) with human-readable descriptions (`DEF-9.3-002`).
