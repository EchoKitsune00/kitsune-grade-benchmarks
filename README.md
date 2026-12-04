# Kitsune Stack™ — KG_Grade Benchmarks & Documentation

[![Epic MegaGrants Application](https://img.shields.io/badge/Epic_MegaGrants-2026_Application-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

> 🚀 **[MILESTONE UPDATE — EPIC MEGAGRANTS REVIEWERS]**  
> We have officially transitioned from standalone rendering tool R&D directly into **In-Engine Vertical Slice Assembly on Unreal Engine 5.8**!  
> * **Milestone Showcase Video 2 (Latest — Nov 2026):** [Watch on YouTube (3:49 Demo)](https://youtu.be/aXfkmy2wdWE)
> * **Milestone Showcase Video 1 (Aug 2026):** [Watch on YouTube (2:24 Demo)](https://youtu.be/viMXUt2qxfw)
> * **Production Roadmap:** [Trello Board](https://trello.com/b/M8By0uES/surreals) (Initial VS milestone board — read-only)
> * **System Design Documents (Obsidian Vault):** [GitHub SDD Repository](https://github.com/EchoKitsune00/SURREALS-SYSTEM-DOCUMENT-DESIGN) (Private — access available upon request)

---

> **License Note:** The MIT license applies strictly to the benchmark data and specifications provided in this repository. Kitsune Stack™ itself is proprietary.

## Overview
This repository serves as the open-source technical appendix for the **SURREALS + Kitsune Stack™** Epic MegaGrants application (Submission Window: June 29 – September 4, 2026). 

It contains the performance benchmarks, runtime telemetry logs, architectural specifications for **KG_Grade** (the core HDR rendering pipeline module), and live production updates as we assemble the playable Vertical Slice for our upcoming ARPG title, **SURREALS**.

---

## 🎮 Vertical Slice Production Milestones (In-Engine UE 5.8)

We have integrated our proprietary rendering modules cleanly into stock binary **UE 5.8** and advanced the full game production pipeline:

- **System Design & Production Architecture:**
  - 100% structured Obsidian System Design Vault (GDD, TDD, CDD, NDD, UX-UI specs, ERD backend contracts).
  - Initial milestone roadmap documented on Trello.
- **Latest Progress (Nov 2026 — Update 2):**
  - **Resin Light Character-Isolation (`KG_Grade`):** Proprietary character-separation lighting running in-engine while preserving environmental harmony and frame budgets.
  - **UX/UI & UMG Readiness:** Completed 123-screen UI/UX specification and interactive prototype, plus a functional in-engine Settings panel and combat HUD.
  - **Combat Logic & Crowd AI:** Group combat state transitions integrated alongside initial city NPC crowd testing using **Mass Entity** paired with **Constella Nexus**.
- **Next Production Step:**
  - The production assets, map, and rendering pipeline are 90%+ complete; grant funding is strictly mapped to deploy dedicated **Animation Contractors** to assemble the final playable combat loop and deliver the polished Vertical Slice.

---

* **Character Asset Pipeline (Yuna):**
  * Realistic Substrate PBR skin shading (**KM_Skin**) featuring Burley subsurface scattering (SSS) and dual-lobe specular.
  * Parallax eye shading, high-fidelity hair groom, and optimized retopology.
  * Complete full-body rigging, weighting, secondary physics (jiggle/cloth), and skeleton asset setup ready for combat animation blending.
* **Environment & Sky Lighting (Anteka City):**
  * Level blockout, architecture set dressing, and materials integrated into Unreal Engine 5.8.
  * Real-time 0–24h celestial day/night cycle driven dynamically by **Kitsune Aether (KA)** across Sky Atmosphere and Volumetric Clouds.
* **Combat & VFX Integration:**
  * Signature Niagara combat visual effects (*Checkmate* slash pool) running in-engine.
* **System Design & Production Architecture:**
  * 100% structured Obsidian System Design Vault (GDD, TDD, CDD, NDD, UX-UI specs, ERD backend contracts).
  * Active milestone tracking on Trello.
* **Next Production Step:**
  * The production assets, map, and rendering pipeline are 90%+ complete; grant funding is strictly mapped to deploy dedicated **Animation Contractors** to assemble the final playable combat loop and deliver the polished Vertical Slice.
  
## Repository Structure

* 📂 **`Benchmarks/`**
  * `Performance_Data_June2026.md` — Creation Engine baseline (attributed). `UE5.8_Performance_Data_July2026.md` — native UE 5.8 measurements. `UE5.8_Evidence/` — ProfileGPU / injection capture screenshots.
* 📂 **`Documentation/`**
  * `Architecture_Overview.md`: Details the custom 5-stage DirectX Present pipeline, hook behavior, and the 6-module ecosystem data flow. *(Note: This describes the Creation Engine implementation; the UE 5.8 port integrates via SceneViewExtension)*.
  * `TOML_Preset_Spec.md`: The technical specification for the human-readable color grading preset format, allowing artists to share pipeline configurations without programming knowledge.
* 📂 **`Logs/`**
  * `EK_Manager_Runtime_Sample.log`: Raw runtime telemetry demonstrating the pipeline operating live, confirming microsecond-level dispatch times and engine state preservation *(scrubbed of personal identifiable information)*.
* 📂 **`Presets/`**
  * Shipped `.toml` generic examples demonstrating authoritative and layered pipeline modes. *(Proprietary signature calibrations, such as `Echo_Kitsune.toml`, are intentionally excluded)*.

---

## Key Performance Metrics

### Creation Engine baseline (proven origin — measured)
Kitsune Stack was engineered and stress-tested in the Creation Engine under an extreme load environment (2,000+ active engine modifications).
* Rig: Ryzen 9 9950X3D · RTX 5080 · 3440×1440.
* Total pipeline GPU cost: **1.37 ms** (8.26% of a 16.6 ms frame budget)
* Composite blit GPU mean: **21.18 μs** · CPU detour mean: **60.95 μs**
* Sustained: **74 FPS** under full mod load
* Source telemetry: `Logs/EK_Manager_Runtime_Sample.log`

### Unreal Engine 5.8 (native port — measured)
KG_Grade, KA_Atmosphere, and the KM material base run natively in UE 5.8 (a plugin on a stock binary Launcher engine — no engine-source modification, via SceneViewExtension; `Installed Engine Build: 1`).
* Rig: Ryzen 9 9950X3D · RTX 5080 · UE 5.8.0, standalone `ProfileGPU`. Full data: `Benchmarks/UE5.8_Performance_Data_July2026.md`.
* **KG_Grade full compositor pass** (multi-LUT + eye-adaptation + bloom + subject integration): **0.505 ms @ 1920×1080** (64-bit default) / 0.708 ms (128-bit), ≈ **0.22–0.32 ms/MP** (scales linearly with resolution).
* **EKM public-RHI injection door:** **~0.37 μs CPU mean** (RAW, n = 4,479) vs ~3.5–4.4 μs (RDG) — RAW ~10× cheaper, independent of the precision tier.

---

## About the Author & Studio

**SURREALS™** and **Kitsune Stack™** are developed by **Constella Verse** *(formerly Neko Punch Studio)*, directed by **Dinh Van Binh (Echo Kitsune)** — CTO / Technical Artist & IP Architect.
- **EchoKitsune Website:** [EchoKitsune](https://echokitsune.art/) *(Atelier / Sketchbook)*
- **X (Twitter):** [@SSkwaii00](https://x.com/SSkwaii00)
- **NexusMods (Verified Mod Author):** [EchoKitsune Profile](https://www.nexusmods.com/profile/EchoKitsune) *(21,000+ Unique Downloads · Character Assets, Shaders, Navmesh & Mod Architecture)*
- **Direct Contact:** shuu0597@gmail.com

---
*© 2026 Dinh Van Binh (Echo Kitsune). SURREALS™ & Kitsune Stack™ are proprietary IP. Epic MegaGrants funding is non-dilutive and takes no equity or IP.*
