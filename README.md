# Kitsune Stack™ — KG_Grade Benchmarks & Documentation

[![Epic MegaGrants Application](https://img.shields.io/badge/Epic_MegaGrants-2026_Application-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

> **License Note:** The MIT license applies strictly to the benchmark data and specifications provided in this repository. Kitsune Stack™ itself is proprietary.

## Overview
This repository serves as the open-source technical appendix for the **Surreals + Kitsune Stack™** Epic MegaGrants application (Submission Window: June 29 – September 4, 2026). 

It contains the performance benchmarks, runtime telemetry logs, and architectural specifications for **KG_Grade** — the core 128-bit HDR rendering pipeline module of the Kitsune Stack. Our commitment is to provide transparent performance data and structural formatting (TOML) to the wider Unreal Engine 5 developer community.

## Repository Structure

* 📂 **`Benchmarks/`**
  * `Performance_Data_June2026.md` — Creation Engine baseline (attributed). `UE5.8_Performance_Data_July2026.md` — native UE 5.8 measurements. `UE5.8_Evidence/` — ProfileGPU / injection capture screenshots.
* 📂 **`Documentation/`**
  * `Architecture_Overview.md`: Details the custom 5-stage DirectX Present pipeline, hook behavior, and the 6-module ecosystem data flow. *(Note: This describes the Creation Engine implementation; the UE 5.8 port integrates via SceneViewExtension).*
  * `TOML_Preset_Spec.md`: The technical specification for the human-readable color grading preset format, allowing artists to share pipeline configurations without programming knowledge.
* 📂 **`Logs/`**
  * `EK_Manager_Runtime_Sample.log`: Raw runtime telemetry demonstrating the pipeline operating live, confirming microsecond-level dispatch times and engine state preservation. *(Note: Fully scrubbed of local user paths and personal identifiable information).*
* 📂 **`Presets/`**
  * Shipped `.toml` generic examples demonstrating authoritative and layered pipeline modes. *(Note: Proprietary signature calibrations, such as `Echo_Kitsune.toml`, are intentionally excluded).*

## Key Performance Metrics

### Creation Engine baseline (proven origin — measured)
Kitsune Stack was engineered and stress-tested in the Creation Engine (Skyrim SE) under an extreme load environment (2000+ active engine modifications).
Rig: Ryzen 9 9950X3D · RTX 5080 · 3440×1440.
- Total pipeline GPU cost: **1.37 ms** (8.26% of a 16.6 ms frame budget)
- Composite blit GPU mean: **21.18 μs** · CPU detour mean: **60.95 μs**
- Sustained: **74 FPS** under full mod load
- Source telemetry: `Logs/EK_Manager_Runtime_Sample.log`

### Unreal Engine 5.8 (native port — measured)
KG_Grade, KA_Atmosphere and the KM material base run natively in UE 5.8 (a plugin on a stock binary Launcher engine — no engine-source modification, via SceneViewExtension; the engine reports `Installed Engine Build: 1`). Rig: Ryzen 9 9950X3D · RTX 5080 · UE 5.8.0, standalone `ProfileGPU`. Full data: `Benchmarks/UE5.8_Performance_Data_July2026.md`.
- KG_Grade full compositor pass (multi-LUT + eye-adaptation + bloom + subject integration): **0.505 ms @ 1920×1080** (64-bit default) / 0.708 ms (128-bit), ≈ **0.22–0.32 ms/MP** (scales linearly with resolution).
- EKM public-RHI injection door: **~0.37 μs CPU mean** (RAW, n = 4,479) vs ~3.5–4.4 μs (RDG) — RAW ~10× cheaper, and independent of the precision tier.

## About the Author
**Kitsune Stack™** is the proprietary architecture developed by Dinh Van Binh (Echo Kitsune). It is currently undergoing clean-room re-architecture for native Unreal Engine 5.8 implementation as the visual foundation for the upcoming ARPG title, *Surreals*.

*   **Surreals Project Details:** [echokitsune.art/surreals](https://echokitsune.art/)
*   **Contact & Portfolio:** [echokitsune.art](https://echokitsune.art/architect)

---
*© 2026 Dinh Van Binh. Kitsune Stack™ is personal IP.*
