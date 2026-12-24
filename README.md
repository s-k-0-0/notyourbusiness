# Cardboard AI — Production Android System Design & Architecture

> [!NOTE]
> **Prototype vs. Production**: The current app is an **interactive client-side simulation** — it uses procedural `Canvas` artwork ([CinematicArt.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/ui/components/CinematicArt.kt)), a deterministic rule-based parser ([AiDirectorEngine.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/engine/AiDirectorEngine.kt)), a coroutine clock instead of video decoding, and in-memory state ([CardboardStore.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/state/CardboardStore.kt)). Below is how you would engineer the **real** Android app for production.

---

## 1. Core Architectural Principle: Edit Decision List (EDL)

Never ask an LLM to generate or edit video bytes. Instead, make a versioned, immutable **Edit Decision List (EDL)** the single source of truth:

- **AI outputs structured JSON patches / tool calls** targeting the EDL (trim, reorder, color LUT, caption track, audio Ducking, aspect crop).
- **Preview plays the EDL live** via `Media3` GPU shaders/overlays without re-encoding.
- **Export compiles the EDL once** via `Media3 Transformer` hardware encoders (`MediaCodec`).
- **Undo/Redo, branching, and cloud sync** become trivial O(1) snapshots or diffs of a tiny JSON graph (~5–30 KB).

---

## 2. High-Level System Architecture

```mermaid
flowchart TB
    subgraph UI["Presentation Layer (Jetpack Compose)"]
        Home["Home Screen & Prompt Composer"]
        Editor["AI Studio Editor"]
        Picker["Android Photo Picker / CameraX"]
        Sheets["Options, Brand Kits, Export Sheets"]
    end

    subgraph VM["State & Orchestration (UDF / MVI)"]
        Store["ProjectViewModel (StateFlow)"]
        History["Command / Revision Stack (Undo/Redo)"]
        Validator["EDL Schema Validator & Reducer"]
    end

    subgraph Media["On-Device Media Engine (Media3 + GPU)"]
        Player["ExoPlayer + PreviewSurface"]
        Effects["GlEffects / LUT Shaders / OverlayEffect"]
        Proxy["Proxy & Thumbnail Extractor (MediaMetadataRetriever)"]
        Exporter["Media3 Transformer (Hardware Encode)"]
    end

    subgraph AI["Hybrid AI Director Pipeline"]
        Router["AI Router (Latency / Capability)"]
        LocalAI["On-Device (Gemini Nano / AICore / ML Kit)"]
        CloudAPI["Backend Orchestrator (gRPC/HTTPS + SSE)"]
        ASR["Transcription & Beat Detection"]
    end

    subgraph Data["Offline-First Data & Background"]
        Room["Room DB (Projects, EDL Revisions, Assets)"]
        Cache["Local Media Cache / FileProvider"]
        WM["WorkManager (Upload, Transcribe, Export)"]
        StoreAPI["MediaStore API (Final MP4 Save)"]
    end

    UI --> Store
    Store --> History
    Store --> Validator
    Validator --> Player
    Effects --> Player
    Picker --> Proxy
    Proxy --> Cache
    Proxy --> ASR
    Store --> Router
    Router --> LocalAI
    Router --> CloudAPI
    ASR --> CloudAPI
    CloudAPI --> Validator
    LocalAI --> Validator
    Store --> Room
    WM --> Exporter
    Exporter --> StoreAPI
    WM --> CloudAPI
```

---

## 3. Recommended Android Module Structure

Multi-module Gradle setup keeps incremental builds fast and enforces clear dependency boundaries:

```text
app/                         # DI wiring (Hilt), Navigation 3, MainActivity, Application
core/
  designsystem/              # CardboardTheme, typography, custom vector icons, shared sheets
  model/                     # Pure Kotlin EDL, Asset, BrandKit, Recipe, Patch models
  database/                  # Room entities, DAOs, migrations, DataStore preferences
  network/                   # Ktor/Retrofit + SSE streaming client, Auth interceptor
  media-engine/              # Media3 ExoPlayer preview, GL shaders, Transformer export, proxies
  ai-director/               # Prompt compiler, tool schemas, local/cloud router, EDL patch reducer
feature/
  home/                      # Home collage, prompt composer, recipes, projects list
  media-picker/              # System Photo Picker + CameraX quick capture + indexing status
  editor/                    # Live preview surface, scene strip, AI Director chat, Style panel
  brand-kits/                # Palette/font kit CRUD + cloud sync
  export/                    # Quality selection, WorkManager foreground export, ShareSheet
```

---

## 4. Key Subsystem Deep Dives

### A. Media Ingest & Smart Indexing Pipeline
1. **Zero-permission pick**: Use Android **Photo Picker (`PickMultipleVisualMedia`)** and persist temporary URI access (`takePersistableUriPermission` when needed) or copy small working clips into app-private storage.
2. **Fast Proxy Generation**: In a background `WorkManager` job, generate:
   - **540p / 30fps I-frame-friendly proxy** for silky scrubbing and low-memory thumbnailing
   - **Sprite sheet / keyframe thumbnails** every 1s via `MediaMetadataRetriever` (or `Media3` frame extraction)
   - **Audio track WAV extract (16kHz mono)** for speech-to-text (word-level timestamps) and **beat/onset energy map**
3. **Scene Metadata Index**: Each clip gets a compact semantic summary stored in Room + uploaded (optional) to the backend:
   - Duration, orientation, FPS, HDR/SDR color space
   - Word-timestamped transcript + silence ranges (for jump-cut removal)
   - Shot boundaries + energy peaks + face/subject bounding boxes (for **smart 9:16 auto-reframe**)

### B. Real-Time Preview Engine (No Re-Encoding!)
- **`Media3` `ExoPlayer`** plays the EDL dynamically by converting `List<TimelineScene>` into an `EditedMediaItem` / `ConcatenatingMediaSource` (or `CompositionPlayer` from `media3-transformer` for multi-track audio + transitions + overlays).
- **Color Grading**: Custom OpenGL ES fragment shader (`GlEffect` / `ColorMatrix` / **3D LUT** texture) applied in real time on the GPU.
- **Kinetic Captions & Brand Overlays**: `OverlayEffect` (`BitmapOverlay` / `CanvasOverlay`) synced to the exact presentation timestamp (`presentationTimeUs`) with word-by-word highlight from the ASR transcript.
- **Audio Mixing**: Separate `AudioTrack` / `AudioProcessor` graph for original clip audio, background music track, **auto-ducking** when speech is detected, and beat-aligned cut snapping.
- **Smart Auto-Reframe (`16:9` → `9:16`)**: `Crop` / `ScaleAndRotateTransformation` driven by cached ML Kit subject/face tracks so the speaker stays centered.

### C. Hybrid AI Director Pipeline (The Core Differentiator)
```mermaid
sequenceDiagram
    participant U as User (Editor Chat)
    participant VM as ProjectViewModel
    participant R as AI Router
    participant AI as Cloud LLM / Gemini Nano
    participant V as EDL Validator & Reducer
    participant P as Media3 Preview

    U->>VM: "Make it faster, Noir, 9:16, drop awkward pauses"
    VM->>R: Current EDL JSON + Clip Summaries + User Prompt
    alt Simple single-intent edit (grade, aspect, captions, trim)
        R->>AI: On-device Gemini Nano / AICore (zero network latency)
    else Complex narrative / multi-clip assembly / transcript cut
        R->>AI: Cloud LLM (streaming SSE tool-calls)
    end
    AI-->>V: Typed JSON Operations (e.g. SetGrade, TrimSilence, SetAspect)
    V->>V: Validate constraints (min clip dur, valid IDs, asset bounds)
    V-->>VM: Atomic New EDL + Diff Chips + Undo Snapshot
    VM->>P: Hot-swap Composition / GlEffects
    VM-->>U: Live preview updated + "Undo" chip
```

**Why Tool-Calling / Typed Patches > Freeform JSON:**
Define a strict sealed set of operations (`TrimClip`, `RemoveSilence`, `ReorderScenes`, `SetColorGrade`, `SetCaptionStyle`, `SetAspectRatio`, `SwapMusicTrack`, `ApplyBrandKit`, `RewriteHookCaption`, `InsertCTAScene`). If the model hallucinates an invalid timestamp or missing clip ID, the **Reducer rejects or clamps it safely** instead of crashing playback.

### D. Hardware-Accelerated Export Pipeline
- Runs inside a **`WorkManager` Foreground Service** (`dataSync` / `mediaProcessing` service type for Android 14+/15+ compliance) so exporting continues cleanly if the user backgrounds the app or locks the screen.
- Compiles the exact same EDL graph using **`Media3 Transformer`**:
  - Video: H.264 / HEVC (`MediaCodec` hardware encoder), configurable `720p` / `1080p` / `4K`, SDR tone-mapping if input clips are HDR.
  - Audio: AAC-LC 48kHz stereo, loudness normalized (`-14 LUFS` for social).
  - Progress emitted via `WorkInfo` -> Notification progress bar + Export Sheet.
  - Writes final MP4 directly into **`MediaStore.Video.Media`** (scoped storage safe, no legacy storage permission).
- **Fallback**: If a device throws a `MediaCodec` capability error at 4K, automatically retry at 1080p with software fallback logging.

### E. Data Model & Offline-First Persistence
- **Room Database**:
  - `ProjectEntity` (metadata, active EDL revision ID, cover thumbnail path, dirty sync flag)
  - `EdlRevisionEntity` (immutable serialized JSON snapshot, parent revision ID, author `USER|AI`, summary chips -> enables **instant persistent Undo/Redo & version history**)
  - `AssetEntity` (URI, proxy path, hash, duration, transcript JSON, beat map JSON, upload state)
  - `BrandKitEntity` (colors, font family, logo asset URI, caption defaults)
  - `ChatMessageEntity` (prompt, assistant reply, linked `revisionId` so tapping **"Revert to here"** jumps straight to any past edit!)
- **Server Backend (when moving past local-only)**:
  - **Auth & API Gateway** -> **Project Sync Service** (Postgres JSONB for EDLs)
  - **Object Storage (S3/GCS)** with pre-signed URLs for raw/proxy clips & rendered masters
  - **AI Orchestrator** (LLM + Whisper/ASR + beat/shot detection workers on GPU queues)
  - Optional server-side FFmpeg fallback for ultra-heavy cloud renders

---

## 5. Non-Functional Engineering Requirements (Interview Gold)

| Concern | Production Strategy |
| :--- | :--- |
| **Memory / OOM** | Pool decoded bitmaps (`LruCache`), cap preview proxy to 720p/1080p, never keep >1 active `ExoPlayer` / `MediaCodec` decoder instance across configuration changes, release immediately on `ON_STOP`. |
| **Thermal & Battery** | Prefer hardware decode/encode (`MediaCodec`), throttle background indexing when battery saver is on, pause GL shader loop when playback is paused. |
| **Latency** | Optimistic UI feedback during AI streaming, on-device Gemini Nano for instant style/aspect tweaks (~200–500ms), cached proxy audio for instant re-cuts without re-uploading. |
| **Resilience** | `WorkManager` exponential backoff for uploads/transcribes; atomic EDL reducer so failed/partial AI outputs never corrupt the timeline; auto-save every revision to Room. |
| **Privacy & Security** | Strip unnecessary EXIF/GPS before upload, short-lived signed URLs, encrypted tokens (`EncryptedSharedPreferences` / Tink Keystore), zero `READ_EXTERNAL_STORAGE` (use System Photo Picker). |
| **Observability** | Track *Time-to-First-Cut*, *AI Patch Rejection Rate*, *Export Success Rate by SoC/Codec*, *Frame Drop (Jank) via Perfetto / `FrameMetrics`*, and Crashlytics non-fatals for codec failures. |

---

## 6. How Our Current Prototype Maps to Production

| Prototype File | Current Simulation | Real Android Implementation |
| :--- | :--- | :--- |
| [CardboardModels.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/model/CardboardModels.kt) | Immutable Kotlin models | `@Serializable` EDL schema + Protobuf/JSONB contract |
| [CinematicArt.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/ui/components/CinematicArt.kt) | Procedural Compose `Canvas` | `Media3` `PlayerView`/`AndroidExternalSurface` + GL LUT shaders + `OverlayEffect` |
| [AiDirectorEngine.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/engine/AiDirectorEngine.kt) | Local keyword/rule engine | Hybrid **Gemini Nano (on-device)** + **Cloud LLM tool-calling** + EDL schema validator |
| [CardboardStore.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/state/CardboardStore.kt) | In-memory `StateFlow` + `delay()` ticker | `@HiltViewModel` + **Room** revisions + `ExoPlayer` clock + `WorkManager` jobs |
| [CardboardSheets.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/ui/sheets/CardboardSheets.kt) | Demo clip grid + simulated progress bar | **Android Photo Picker** + **CameraX** + **Media3 Transformer** -> `MediaStore` |
| [HomeScreen.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/ui/screens/HomeScreen.kt) & [EditorScreen.kt](file:///C:/Users/skheb/AndroidStudioProjects/cardboardAnko/shared/src/commonMain/kotlin/org/example/project/ui/screens/EditorScreen.kt) | Compose UI shell | **Already ~80% production-ready!** Swap preview & picker slots behind interfaces. |

---

## 7. Phased Rollout Roadmap

1. **MVP (Real Local Cut — 4 weeks)**: System Photo Picker + `Media3` `ExoPlayer` preview + basic Trim/Grade/Caption `GlEffect`s + `Media3 Transformer` export + Room persistence.
2. **AI V1 (Prompt-to-Cut — 4 weeks)**: Cloud ASR transcript + silence removal + LLM tool-calling returning EDL patches + Undo/Redo revision graph.
3. **AI V2 (Differentiators — 6+ weeks)**: Auto-reframe (`16:9` → `9:16` subject tracking), beat-synced cuts, on-device Gemini Nano fast-path edits, reusable Brand Kits & AI Recipes.
