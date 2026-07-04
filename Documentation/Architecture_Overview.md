# Kitsune Stack™ Architecture Overview

## 1. System Philosophy
Kitsune Stack is a modular, zero-byte diff (ABI-locked) rendering ecosystem. Instead of relying on destructive engine modifications or standard injector frameworks, it intervenes surgically at the graphics API level. The architecture relies on a central orchestrator dispatching independent, highly optimized rendering modules to deliver a cinema-grade pipeline at a fractional GPU cost.

## 2. Pipeline Orchestration: EK_Manager
`EK_Manager` acts as the root orchestrator. It hooks directly into the DirectX `Present` call and establishes a custom 5-stage rendering pipeline, ensuring that all child modules execute in strict synchronization with the engine's frame budget.

### The 5-Stage Intercept Pipeline
According to runtime telemetry, `EK_Manager` routes the frame data through the following sequence:
* **Stage 1 (Frame Start):** Resolves the upstream engine state. Evaluates `g_scene_depth_srv` and canonical render targets.
* **Stage 2 (Scene Render Hook):** Captures the primary HDR frame data. Routes the working state through custom technique detours (e.g., `SetupTechnique detour fire`) to prepare for pre-grading modifications.
* **Stage 3 (Custom Tonemap / Grading):** Injects the RGBA32F (128-bit) grading and atmospheric math before the engine collapses the dynamic range. 
* **Stage 4 (UI / Overlay Pass):** Escalate to filter and composite diegetic UI elements safely over the finalized graded output without double-applying tonemapping to the interface.
* **Stage 5 (Present Intercept):** Final composite blit to the backbuffer RTV and dispatch to the monitor.

## 3. The 6-Module Ecosystem
Each module functions independently but communicates via the `EK_Manager` payload structure.

### 3.1. KR_Render (Pre-Grade Geometry & Shadows)
* **Role:** Scene modification pass.
* **Mechanism:** Hooks early in the render context to intercept normal and Z-depth data (`resolves normal + z`). It recalculates and injects contact shadows directly into the scene before lighting is finalized, preserving sub-surface scattering and ambient occlusion fidelity.

### 3.2. KA_Atmosphere (Statistical Lighting Automation)
* **Role:** Environment-aware atmospheric driver.
* **Mechanism:** Reads persistent game state variables (`day_of_year`, `time_of_day`, `precip_density`). It constructs a statistical luminance model (utilizing p99 outlier suppression) to calculate volumetric scattering and cloud luminance (`Cloudy_transition`) dynamically, feeding the results downstream to the grading module.

### 3.3. KG_Grade (128-bit HDR Tonemapping & LUT)
* **Role:** The core color pipeline.
* **Mechanism:** Receives the raw high-dynamic-range render target from Stage 2. It applies ACES Per-Channel tonal mapping and executes the Multi-LUT crossfade logic. It captures source RT samples (`capture source RT samples=300`), applies the designated 8-colorist primary mathematical offsets, and outputs to the `g_grade_output` target in under ~15.7 μs.

### 3.4. KC_Cinematic (Post-Process Overlay)
* **Role:** Dedicated cinematic rendering.
* **Mechanism:** Operates on the resolved frame post-grade, applying custom shader routines for optical emulation (film grain, custom lensing, and spatial dithering to prevent 8-bit color banding).

### 3.5. KI_Interface (Diegetic Configuration)
* **Role:** Real-time state management and UI.
* **Mechanism:** Operates via a per-element UI-layer injection (`ImGui render context`). It allows live manipulation of the underlying `.toml` preset configurations. It operates strictly in Stage 4 to guarantee that UI elements remain unaffected by the `KG_Grade` color shifts.

## 4. Performance & Telemetry Validation
Since direct benchmarking of closed-source third-party injectors (e.g., ENB) cannot be verified via raw API hooks, Kitsune Stack provides transparent, microsecond-level telemetry of its own footprint. 

As logged by `EK_Manager`:
* **Dispatch Accountability:** Every module tracks its own execution time per frame. The typical composite blit GPU mean is ~21.18 μs, with a CPU detour mean of ~60.95 μs.
* **Frame Budget Efficiency:** The cumulative pipeline consumes roughly ~1.37ms per frame. On a 16.6ms target (60 FPS), the Stack leaves massive headroom for standard engine overhead, allowing stable high-framerate outputs (e.g., `canonical_fps_avg=75.62`) even in highly congested rendering scenes. 
* **Telemetry Record:** All raw execution timing, hook verifications, and resource routing validations are logged comprehensively in `EK_Manager.log` for developer profiling.