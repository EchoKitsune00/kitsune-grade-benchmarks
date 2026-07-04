# Kitsune Stack (KG_Grade + EKM) — UE 5.8 Native Performance Benchmarks

**Test Environment & Hardware:**
* **Engine:** Unreal Engine 5.8.0 — stock binary Epic Games Launcher build, no engine-source modification (`Installed Engine Build: 1`)
* **RHI:** Direct3D 12 (Shader Model 6, Feature Level 12_2)
* **CPU:** AMD Ryzen 9 9950X3D
* **GPU:** NVIDIA RTX 5080 (16 GB), driver 596.49
* **Capture:** Standalone game (editor-free), `ProfileGPU`

## 1. KG_Grade Full Compositor — GPU Cost
The single replacing-tonemapper pass (multi-LUT compositor + eye-adaptation + bloom + subject integration), measured at output resolution via `SceneViewExtension` on the native engine.

| Resolution | 64-bit (RGBA16F) | 128-bit (RGBA32F) | Frame Budget % (60 fps / 16.6 ms, 64-bit @1080p) |
| :--- | :--- | :--- | :--- |
| **1920×1080** (2.07 MP) | **0.505 ms** | 0.708 ms | **~3.0 %** |
| 3440×1440 (4.95 MP) | ~1.02 ms | ~1.49 ms | — |
| **Per megapixel** | **≈ 0.22 ms/MP** | ≈ 0.32 ms/MP | (scales ~linearly) |

* **Default tier = 64-bit** — the entire premium colour compositor costs **≈ 0.5 ms at 1080p**; visually indistinguishable from 128-bit in normal scenes.
* **128-bit (RGBA32F)** is an optional maximum-grading-headroom tier at **≈ +40 %** (physically expected — 2× scene-color bandwidth).

## 2. EKM Injection Door — CPU Cost (RAW vs RDG)
The CPU overhead of submitting pipeline work through Unreal's **public** Direct3D 12 RHI (`GetID3D12DynamicRHI`) from a plugin, on a binary engine.

| Path | CPU Cost | Note |
| :--- | :--- | :--- |
| **RAW** (safe-min, no GPU cmd) | **~0.37 μs mean** (n = 4,479) | ~10× cheaper than RDG |
| RDG (via render graph) | ~3.5 – 4.4 μs | both figures tier-independent |

Injection cost is independent of the colour-precision tier (RAW ≈ 0.37 μs at both 64-bit and 128-bit). Epic's public extension surface enabled the full pipeline port **without an engine-source build**.

## 3. Cross-Engine Context
The Creation-Engine origin figures (full pipeline **1.37 ms** GPU / **74 FPS** under 2000+ mods) are documented separately in `Performance_Data_June2026.md` and are **attributed to the Creation Engine** — they are not UE 5.8 results. The values above are the native UE 5.8 measurements.

## Reproduce
In a standalone session, console:
```
r.setres 1920x1080f          ; fixed output resolution
r.ScreenPercentage 100       ; no TSR upscale-from-lower
<select 64-bit / 128-bit tier>   ; sets r.SceneColorFormat 4 / 5 (re-allocs scene textures)
ProfileGPU                   ; read the KitsuneGrade.KG_Pass row (GPU column)
```

## Methodology notes
* Standalone (editor-free) captures — the docked editor viewport ignores `r.setres`, so in-editor numbers are not used here.
* The 64 vs 128-bit pair is captured at matched resolution but is not frame-locked, so the +40 % precision delta is approximate; direction (128 > 64) is stable and physically expected.
* Raw telemetry excerpts are provided in `Logs/`.
