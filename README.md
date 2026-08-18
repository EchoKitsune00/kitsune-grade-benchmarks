# Kitsune Stack™ — KG_Grade Benchmarks & Documentation

[![Epic MegaGrants Application](https://img.shields.io/badge/Epic_MegaGrants-2026_Application-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

> 🚀 **[MILESTONE UPDATE — EPIC MEGAGRANTS REVIEWERS]**[cite: 3]  
> We have officially transitioned from standalone rendering tool R&D directly into **In-Engine Vertical Slice Assembly on Unreal Engine 5.8**![cite: 3]  
> * **Milestone Showcase Video:** [Watch on YouTube (~2-Min Demo)](https://youtu.be/viMXUt2qxfw)
> * **Live Sprint Board & Roadmap:** [Trello Board](https://trello.com/b/M8By0uES/surreals)
> * **System Design Documents (Obsidian Vault):** [GitHub SDD Repository](https://github.com/EchoKitsune00/SURREALS-SYSTEM-DOCUMENT-DESIGN) (Private)

---

> **License Note:** The MIT license applies strictly to the benchmark data and specifications provided in this repository[cite: 2, 3]. Kitsune Stack™ itself is proprietary[cite: 2, 3].

## Overview
This repository serves as the open-source technical appendix for the **SURREALS + Kitsune Stack™** Epic MegaGrants application (Submission Window: June 29 – September 4, 2026)[cite: 2, 3]. 

It contains the performance benchmarks, runtime telemetry logs, architectural specifications for **KG_Grade** (the core HDR rendering pipeline module)[cite: 2, 3], and live production updates as we assemble the playable Vertical Slice for our upcoming ARPG title, **SURREALS**[cite: 1, 2, 3].

---

## 🎮 Vertical Slice Production Milestones (In-Engine UE 5.8)

We have integrated our proprietary rendering modules cleanly into stock binary **UE 5.8** and advanced the full game production pipeline[cite: 1, 3]:

* **Character Asset Pipeline (Yuna):**[cite: 3]
  * Realistic Substrate PBR skin shading (**KM_Skin**) featuring Burley subsurface scattering (SSS) and dual-lobe specular[cite: 1, 3].
  * Parallax eye shading, high-fidelity hair groom, and optimized retopology[cite: 3].
  * Complete full-body rigging, weighting, secondary physics (jiggle/cloth), and skeleton asset setup ready for combat animation blending[cite: 3].
* **Environment & Sky Lighting (Anteka City):**[cite: 3]
  * Level blockout, architecture set dressing, and materials integrated into Unreal Engine 5.8[cite: 3].
  * Real-time 0–24h celestial day/night cycle driven dynamically by **Kitsune Aether (KA)** across Sky Atmosphere and Volumetric Clouds[cite: 1, 3].
* **Combat & VFX Integration:**[cite: 3]
  * Signature Niagara combat visual effects (*Checkmate* slash pool) running in-engine[cite: 1, 3].
* **System Design & Production Architecture:**[cite: 3]
  * 100% structured Obsidian System Design Vault (GDD, TDD, CDD, NDD, UX-UI specs, ERD backend contracts)[cite: 3].
  * Active milestone tracking on Trello[cite: 3].
* **Next Production Step:**[cite: 3]
  * The production assets, map, and rendering pipeline are 90%+ complete; grant funding is strictly mapped to deploy dedicated **Animation Contractors**[cite: 1, 3] to assemble the final playable combat loop and deliver the polished Vertical Slice[cite: 1, 3].

---

## Repository Structure

* 📂 **`Benchmarks/`**[cite: 2, 3]
  * `Performance_Data_June2026.md` — Creation Engine baseline (attributed)[cite: 2, 3]. `UE5.8_Performance_Data_July2026.md` — native UE 5.8 measurements[cite: 2, 3]. `UE5.8_Evidence/` — ProfileGPU / injection capture screenshots[cite: 2, 3].
* 📂 **`Documentation/`**[cite: 2, 3]
  * `Architecture_Overview.md`: Details the custom 5-stage DirectX Present pipeline, hook behavior, and the 6-module ecosystem data flow[cite: 2, 3]. *(Note: This describes the Creation Engine implementation; the UE 5.8 port integrates via SceneViewExtension)*[cite: 2, 3].
  * `TOML_Preset_Spec.md`: The technical specification for the human-readable color grading preset format, allowing artists to share pipeline configurations without programming knowledge[cite: 2, 3].
* 📂 **`Logs/`**[cite: 2, 3]
  * `EK_Manager_Runtime_Sample.log`: Raw runtime telemetry demonstrating the pipeline operating live, confirming microsecond-level dispatch times and engine state preservation *(scrubbed of personal identifiable information)*[cite: 2, 3].
* 📂 **`Presets/`**[cite: 2, 3]
  * Shipped `.toml` generic examples demonstrating authoritative and layered pipeline modes[cite: 2, 3]. *(Proprietary signature calibrations, such as `Echo_Kitsune.toml`, are intentionally excluded)*[cite: 2, 3].

---

## Key Performance Metrics

### Creation Engine baseline (proven origin — measured)
Kitsune Stack was engineered and stress-tested in the Creation Engine under an extreme load environment (2,000+ active engine modifications)[cite: 1, 2, 3].
* Rig: Ryzen 9 9950X3D · RTX 5080 · 3440×1440[cite: 1, 2, 3].
* Total pipeline GPU cost: **1.37 ms** (8.26% of a 16.6 ms frame budget)[cite: 1, 2, 3]
* Composite blit GPU mean: **21.18 μs** · CPU detour mean: **60.95 μs**[cite: 2, 3]
* Sustained: **74 FPS** under full mod load[cite: 1, 2, 3]
* Source telemetry: `Logs/EK_Manager_Runtime_Sample.log`[cite: 2, 3]

### Unreal Engine 5.8 (native port — measured)
KG_Grade, KA_Atmosphere, and the KM material base run natively in UE 5.8 (a plugin on a stock binary Launcher engine — no engine-source modification, via SceneViewExtension; `Installed Engine Build: 1`)[cite: 1, 2, 3].
* Rig: Ryzen 9 9950X3D · RTX 5080 · UE 5.8.0, standalone `ProfileGPU`[cite: 1, 2, 3]. Full data: `Benchmarks/UE5.8_Performance_Data_July2026.md`[cite: 2, 3].
* **KG_Grade full compositor pass** (multi-LUT + eye-adaptation + bloom + subject integration): **0.505 ms @ 1920×1080** (64-bit default) / 0.708 ms (128-bit), ≈ **0.22–0.32 ms/MP** (scales linearly with resolution)[cite: 1, 2, 3].
* **EKM public-RHI injection door:** **~0.37 μs CPU mean** (RAW, n = 4,479) vs ~3.5–4.4 μs (RDG) — RAW ~10× cheaper, independent of the precision tier[cite: 1, 2, 3].

---

## About the Author & Studio

**SURREALS™** and **Kitsune Stack™** are developed by **Neko Punch Studio**, directed by **Dinh Van Binh (Echo Kitsune)**[cite: 1, 3] — CTO / Technical Artist & Architecture Generalist[cite: 1, 3].

* **X (Twitter):** [@SSkwaii00](https://x.com/SSkwaii00)
* **NexusMods (Verified Mod Author):** [EchoKitsune Profile](https://www.nexusmods.com/profile/EchoKitsune) *(21,000+ Unique Downloads · Character Assets, Shaders, Navmesh & Mod Architecture)*
* **Direct Contact:** shuu0597@gmail.com

---
*© 2026 Đinh Văn Bình (Echo Kitsune). SURREALS™ & Kitsune Stack™ are personal IP[cite: 1, 3]. Epic Games takes no equity, IP, or revenue share[cite: 1, 3].*