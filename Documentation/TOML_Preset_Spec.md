# KG_Grade TOML Preset Specification

## Overview
KG_Grade utilizes a human-readable TOML (`.toml`) format for color grading presets. This allows developers, technical artists, and end-users to create, share, and modify grading pipelines without requiring programming knowledge or engine recompilation.

## Directory Structure
Presets are detected dynamically when placed in the designated presets folder. The application reads these files and populates the in-engine configuration panel. 
Typical paths include:
* `.../EchoKitsuneStack/modules/KG_Grade/presets/`
* `Documents > My Games > [Game Directory] > EchoKitsuneStack > presets`

## File Structure

A standard KG_Grade preset contains two primary sections: `[preset]` for metadata and `[look]` for render pipeline parameters.

### 1. `[preset]` Section
Defines the metadata for the preset surface.
* `name` (String): The display name of the preset.
* `author` (String): The creator of the preset.
* `description` (String): A brief summary of the visual output.
* `format_version` (Integer): The current specification version (e.g., `1`).

### 2. `[look]` Section
Defines the technical hooks and mathematical values for the render pipeline.

#### Pipeline Configuration
* `pipeline_mode` (String): Determines the override level. Accepted values: `"bypass"`, `"authoritative"`, `"layered"`.
* `layered_alpha` (Float): Controls the blend weight when `pipeline_mode` is set to `"layered"`.
* `tonemap_op` (Integer): Defines the tonal mapping operator.
  * `0`: Bypass
  * `1`: ACES Per-Channel
  * `2`: AgX
  * `3`: ACES Per-Luminance

#### Single / Base LUT Implementation
* `creator_lut_path` (String): The filename of the base `.cube` LUT file (e.g., `"crimson_dusk.cube"`).
* `creator_lut_intensity` (Float): Blend intensity of the single LUT (0.0 to 1.0+).

#### Multi-LUT System (Full Edition Only)
* `creator_lut_mode` (Integer): Toggles between single and multiple LUT pipelines.
  * `0`: Off
  * `1`: Single LUT
  * `2`: Multi LUT
* `multi_lut_pack` (String): The designated folder/pack name containing environment-specific LUTs.
* `multi_lut_morph` (Float): Manual morph state index.
* `multi_lut_intensity` (Float): Overall intensity constraint for the multi-LUT pass.
* `multi_lut_auto` (Integer): Automation toggle.
  * `0`: Manual
  * `1`: Auto (Environment detection)
* `multi_lut_env_crossfade` (Float): The duration/speed of the crossfade transition between environment states.

#### Color Grading (8 Colorist Primaries)
Standard localized adjustments supporting negative and positive float values.
* `color_exposure` (Float)
* `color_contrast` (Float)
* `color_saturation` (Float)
* `color_temperature` (Float)
* `color_tint` (Float)
* `color_lift` (Float)
* `color_gamma` (Float)
* `color_gain` (Float)

#### Grade Basics (Post-Process Overlays)
* `vignette_enabled` (Boolean): `true` or `false`.
* `vignette_intensity` (Float): Optical vignette density.
* `sharpen_enabled` (Boolean): `true` or `false`.
* `sharpen_amount` (Float): Luma sharpening value.
* `film_grain_enabled` (Boolean): `true` or `false`.
* `film_grain_intensity` (Float): Grain opacity.
* `dither_enabled` (Boolean): `true` or `false`. Enables spatial dithering to prevent color banding in RGBA32F to 8-bit downsampling.

---

## Example Implementation

```toml
[preset]
name = "Echo Kitsune"
author = "Echo Kitsune"
description = "Multi-LUT capable cinematic grade."
format_version = 1

[look]
# pipeline
pipeline_mode = "authoritative"
layered_alpha = 0.3500
tonemap_op = 1

# single Creator LUT
creator_lut_path = "crimson_dusk.cube"
creator_lut_intensity = 0.8500

# Multi LUT
creator_lut_mode = 2
multi_lut_pack = "test_tri"
multi_lut_morph = 0.0000
multi_lut_intensity = 1.0000
multi_lut_auto = 1
multi_lut_env_crossfade = 2.0000

# Color Grading
color_exposure = -0.6900
color_contrast = 1.1400
color_saturation = 1.2100
color_temperature = 0.3000
color_tint = 0.0000
color_lift = 0.0400
color_gamma = 1.0000
color_gain = 0.9700

# grade basics
vignette_enabled = true
vignette_intensity = 0.3200
sharpen_enabled = true
sharpen_amount = 0.2800
film_grain_enabled = true
film_grain_intensity = 0.4500
dither_enabled = true