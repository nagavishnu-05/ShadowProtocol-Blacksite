# Engineering Case Study — Shadow Protocol: Blacksite

Selected real-world engineering challenges encountered and solved during development (Phases 8.7–9.5), backed by verified project evidence.

---

### 1. Battery vs. AC Profiling & Native `1.0` Render Scale Recovery (Phases 9.1–9.2)
- **Problem:** Early profiling on battery (`51%`, Balanced) showed `36.6–53.9 FPS` in Editor DX12 (`mainThread = 26.09 ms`, `gpu = 13.08 ms`), making combat look CPU-bound and motivating a `0.85` standalone render scale default that softened 3D fencing and signage at `720p`.
- **Investigation:** Re-profiling on **AC power (Best Performance)** with `27` `ProfilerRecorder` counters + `FrameTimingManager` revealed `BehaviourUpdate` was only `0.62–1.12 ms` and the real bottleneck was GPU/sync (`11.8–15.7 ms`). Meanwhile, standalone D3D11 ran much leaner than Editor DX12.
- **Solution:** Switched `ScreenSpaceAmbientOcclusion` to half-resolution (`Downsample: 1`) in `PC_Renderer.asset`, aligned `PC` default `renderScale` to **`1.0`** across `GameSettingsPreferences`, `GameSettingsService`, and `SettingsModalView`, and bumped `720p` metadata typography.
- **Outcome:** All 5 campaign levels run at **`107.3–127.9 FPS` avg / `46.3–79.4 FPS` 1% low** at **true native `1280×720`** (and `64.7 FPS` avg at `1080p`) on Intel Iris Xe.

### 2. Runtime Pickup Magenta Shader & `Awake()`/`Configure()` Ordering Bug (`DEF-9.3-001`)
- **Problem:** In standalone builds, dropped ammo pickups appeared solid magenta; after fixing the shader, every dropped crate appeared **Amber** (Rifle).
- **Root Cause (Two-part):**
  1. `EnemyDeathPersistence` spawns pickups at runtime using `AddComponent` + `GameObject.CreatePrimitive(PrimitiveType.Cube)`, assigning Unity's Built-in `Default-Material` (magenta in non-dev URP standalone builds).
  2. Unity invokes `Awake()` synchronously during `AddComponent<WorldAmmoPickup>()` *before* `.Configure(...)`, locking `CategoryBand` to its default `Rifle` (Amber).
- **Solution:** Added `ResolveUrpPickupMaterial()` (`GraphicsSettings.currentRenderPipeline.defaultMaterial` with `Universal Render Pipeline/Lit` fallback) to both `WorldAmmoPickup` and `WorldWeaponPickup`, plus `RefreshCategoryBandTint()` called inside `Configure()`.
- **Validation:** `13/13` focused PlayMode tests passed; verified visually by owner in standalone build.

### 3. Responsive Mission Status Cards & Document Reader Viewport Clipping (`DEF-9.3-002` & Phase 9.4)
- **Problem:** Security Clearance cards clipped wrapped descriptions and showed raw IDs (`CAMP_CRED_01_ENTRY`, `CAMP_PWR_L01_TRANSIT`); `HolographicDocumentReader` clipped the left edge of scrollable dossiers.
- **Root Cause:** Fixed card heights (`76–92f`) left only `2–18 px` below a `68 px` header for `18f` wrapped text. In `HolographicDocumentReader`, `_scrollContent` set `anchorMin = (0,1)` / `anchorMax = (1,1)` without resetting `offsetMin`/`offsetMax` to `Vector2.zero`, leaving Unity's default `sizeDelta.x = 100` (50 px overflow past both mask edges).
- **Solution:** Dynamic card sizing via `detailText.GetPreferredValues(...)` + `AccessRequirementEvaluator.FormatReadableId(...)`, plus resetting `_scrollContent.offsetMin/offsetMax = Vector2.zero` and `Canvas.ForceUpdateCanvases()`.
- **Validation:** `25/25` and `20/20` focused PlayMode tests passed; verified in `Phase94Validation` standalone build.

### 4. Automated Test Persistence Isolation (Phase 8.7)
- **Problem:** GPU PlayMode tests (omitting `-batchmode`) previously overwrote owner checkpoints in `Application.persistentDataPath`.
- **Solution:** Added `GameSessionService.GetEffectivePersistenceDirectory()` redirecting all `-runTests` and `TestPersistenceIsolationSetup` reads/writes/deletes to `Temp/TestCheckpoints`, preserving SHA-256 byte-identity of owner saves across all subsequent QA suites.
