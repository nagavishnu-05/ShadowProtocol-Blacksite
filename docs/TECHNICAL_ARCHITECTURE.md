# Technical Architecture — Shadow Protocol: Blacksite

**Engine:** Unity `6000.6.12f1` (URP `17.6.0`, Forward+) | **Language:** C# | **Target:** Windows x64 (`v1.0.0`)

## 1. High-Level System Architecture

```mermaid
flowchart TD
    Menu["MainMenuController\n(SampleScene)"] --> Session["GameSessionService\n(Singleton Lifecycle & Persistence v3)"]
    Session --> Settings["GameSettingsService\n(Display, URP, Controls, Accessibility)"]
    Session --> Audio["AudioService + MusicDirector\n(Mixer, Pooling, 7 Adaptive Tracks)"]
    Session --> Prog["MissionProgressionService\n(Objectives, Clearance, Credentials)"]
    Session --> Inv["MissionInventoryService\n(Equipment & Consumed Items)"]
    Session --> Intel["IntelligenceService\n(19 Dossiers & Clues)"]
    Session --> Puzzles["PuzzleStateService\n(Keypads, Circuits, Power, Uploads)"]
    Session --> Pickups["CombatPickupRegistry\n(Persistent Weapons & Ammo)"]
    Session --> Death["EnemyDeathPersistence\n(Corpses & Runtime Loot Drops)"]

    Prog --> UI["HolographicPanelController (TAB)\n+ HolographicDocumentReader\n+ TacticalHudController"]
    Puzzles --> Access["AccessRequirementEvaluator\n(Doors, Panels, Elevators)"]
    Death --> WorldPickups["WorldAmmoPickup / WorldWeaponPickup\n(URP Lit + MaterialPropertyBlock)"]
    AI["Enemy AI Stack\n(Perception, Comms, Tiering, Combat)"] --> Session
```

## 2. Core Assembly & Runtime Organization
- **`ShadowProtocol.Core`:** Platform-independent domain models, checkpoint schema v3 (`CheckpointData`), `CircuitConnectivitySolver`, `BlacksiteMissionCatalog`, and `GameplayInputLockService`. Tested independently via `Tools/run_core_tests.ps1` (`12/12` standalone unit tests).
- **`ShadowProtocol.Player`:** `FirstPersonController`, `FirstPersonCameraLook`, `PlayerHealth`, `PlayerWeaponController`, `PlayerWeaponInventoryController`, `PlayerWeaponEquipController`, `PlayerMeleeController`, `PlayerSilentTakedownController`.
- **`ShadowProtocol.AI`:** Modular stealth/combat AI across 91 permanent enemies (`52` Standard, `21` Heavy, `18` Elite) with `EnemyPerceptionController`, `EnemyCommunicationCoordinator`, `SectorAlertManager`, and `AIPerformanceDiagnostics` (`ProfilerMarker` instrumentation).
- **`ShadowProtocol.Animation`:** `PlayerCharacterVisualBinder`, `FirstPersonViewmodelController`, `FirstPersonArmsIK`, `HumanoidWeaponRigIK`, and `CustomTakedownRuntimeCoordinator`.
- **`ShadowProtocol.Scenes`:** `GameSessionService`, `CampaignSequence`, `MissionNarrative`, `DialoguePresenter`, `AudioService`, `FacilityPolish`, `FacilityLighting`, `FacilityEffects`, `AccessRequirementEvaluator`, `EnemyDeathPersistence`, `WorldAmmoPickup`, `WorldWeaponPickup`, and `Menu/*`.
- **`ShadowProtocol.UI`:** `HolographicUITheme`, `HolographicPanelController`, `HolographicObjectiveRow`, `HolographicDocumentReader`, `HolographicGlassArtFactory`.
- **Editor-only & Test Assemblies:** Excluded cleanly from production builds (`#if UNITY_EDITOR`, Editor assemblies, and `EditorBuildSettings.asset` containing only the 6 production scenes).

## 3. Persistence & Test Isolation
- **Schema v3 (`CheckpointData`):** Supports migration from v1/v2, tracks player health/armour/position, weapon inventory, partial ammo pickups, defeated enemies, security/alarm state, objectives, credentials, intel, and dialogue progression.
- **Settings Separation:** `GameSettingsPreferences` (`PlayerPrefs`), `AudioPreferences`, and `DialoguePreferences` persist independently of campaign checkpoints.
- **Automated Test Isolation:** `GameSessionService.GetEffectivePersistenceDirectory()` routes all `-runTests` and `TestPersistenceIsolationSetup` writes to `Temp/TestCheckpoints`, keeping owner saves untouched.

## 4. Production Graphics & Audio Pipeline
- **URP `PC_RPAsset` / `PC_Renderer`:** Forward+, native render scale `1.0` (`Mobile` preset `0.70`), `2× MSAA`, HDR enabled, `30 m` shadow distance (`2` cascades), **half-resolution SSAO (`Downsample: 1`)**, SRP Batcher enabled.
- **Audio:** Centralized `AudioMixer`, pooled sources (`AudioSourcePool`), streaming Vorbis music (`loadType: 2`, `preloadAudioData: 0`), 190 offline-synthesized voice clips (`Kokoro-82M`), and radio transmission processing.
