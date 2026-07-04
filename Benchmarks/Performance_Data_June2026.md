# Kitsune Stack (KG_Grade) — Native Performance Benchmarks

**Test Environment & Hardware:**
* **CPU:** AMD Ryzen 9 9950X3D
* **GPU:** NVIDIA RTX 5080
* **Resolution:** 3440×1440 (Ultra-Wide)
* **Game State:** Heavy load (2000+ active mods)

## 1. Full Pipeline GPU Cost Breakdown
Measured across a sustained interior/exterior transition window with all 6 modules running simultaneously.

| Metric | Measurement | Frame Budget % (at 60fps / 16.6ms) |
| :--- | :--- | :--- |
| **Total Pipeline GPU Mean** | **1.37 ms** | **8.26 %** |
| Composite Blit GPU Mean | 21.18 μs | ~0.12 % |
| CPU Detour Mean | 60.95 μs | N/A |
| Remaining Engine Headroom| 3.63 ms | N/A |

## 2. In-Game Sustained Performance
Live capture data demonstrating stability with the Pipeline Orchestrator (`EK_Manager`) active.

* **Sustained FPS:** 74 FPS
* **Total Frame Time:** 13.52 ms

*Raw API hook firing rates and frame-by-frame isolation data can be verified in the `EK_Manager_Runtime_Sample.log` located in the `/Logs` directory.*