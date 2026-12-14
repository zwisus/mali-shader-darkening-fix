# Android Game Rendering: Diagnosing a GPU-Vendor-Specific Darkening Bug

A case study of a mobile game whose 3D scene rendered correctly on Adreno (Snapdragon)
devices but was uniformly darkened on Mali (Dimensity) devices. The fix was applied at
the shader level in a split-APK asset package, without root access and without touching
the game's own settings menu.

> Scope: technical methodology only. No device identifiers, network addresses, local
> paths, credentials, or account details are included.

---

## 1. Symptom

- Same game build, same in-game settings.
- Adreno device: normal image.
- Mali device: the entire 3D scene is dark, roughly 0.42x the reference brightness,
  while 2D UI elements render normally.
- In-game settings had been exhaustively tested and had no effect, so the cause had to
  be below the settings layer.

## 2. Establish a quantitative baseline

Never tune by eye alone — capture both images and compute histograms.

- Reference (working device) and broken device screenshots of the **same scene**
  (same location, camera, time of day).
- Compare per-channel percentiles (p25 / p50 / p75 / p90 / p95), not just the mean.

Key measurement on the broken device:

| Quantile | Reference | Broken | Ratio |
|---|---|---|---|
| p25 | 100.2 | 42.0 | 0.42 |
| p50 | 130.2 | 55.5 | 0.43 |
| p95 | 206.8 | 86.8 | 0.42 |

The ratio is constant across the whole range → a **linear multiplicative** loss,
not a gamma curve. Per-channel ratios differed (R 0.393, G 0.437, B 0.479), so the
bug also introduced a cold color cast.

## 3. Elimination strategy

Work from the top of the render pipeline down. Each hypothesis was tested by a binary
patch to `libtq.so` and a screenshot comparison — never by guessing repeatedly.

| Hypothesis | How it was disabled | Result |
|---|---|---|
| Alpha blending multiplying RGB | force `RGBX` / `blend=NONE` | no change |
| Color grading LUT | force grading off, null texture | 0.984x, not the cause |
| Ambient occlusion / HBAO | set AO level to 0 | 0.978x, not the cause |
| Gamma LUT | inspect `ApplyGamma` (empty stub) | dead end |
| Ambient light uniforms | patch several offsets | only made it darker |
| Updatable GPU driver | inspect driver APK / logcat | app opts out; empty stub |
| GPU vendor branch in code | search binary for vendor strings | none present |
| SurfaceFlinger / UI compositor | compare UI pixels and transforms | innocent |

**Conclusion**: the defect is inside the game's own shader math for lit materials.

## 4. Extracting the shaders

Crucial distinction:

- `.ssh` files are compiled binary containers (HLSL bytecode) — not useful for editing.
- `opengl/**/*.glsl` files are the plaintext GLSL actually executed on the device.

The game ships its shaders in an ARC archive. A general-purpose ARC tool from the PC
edition of the same game can read the Android archive because both are the same format
(`ARC\0`, version 1, followed by uint32 header fields). Extract and list with the
archive tool from the PC installation, then re-pack only the modified files.

## 5. Root cause and fix

The lit-material pixel shaders multiply their final output by an incorrect factor on
this GPU. The fix is to compensate in the fragment shader's last output line.

Ten pixel shaders needed patching across five material families:

- `standard` (5 files)
- `terrainlowquality` (1)
- `foliage` (1)
- `grass` (1)
- `vertexcolorlayers` (2)

### 5.1 Uniform compensation

First attempt used a single uniform gain:

```glsl
fragColor = vec4(finalColor.rgb * 2.38, finalColor.a);
```

This restored brightness (p50 55.5 → 132.3, matching reference 130.2), but the image
was washed out and cold because the loss was channel-dependent.

### 5.2 Per-channel compensation

Re-measure after the uniform gain: with the reference, p75 ratios were
R 0.939 / G 1.030 / B 1.163. Therefore use a per-channel vector:

```glsl
fragColor = vec4(finalColor.rgb * vec3(2.54, 2.30, 2.06), finalColor.a);
```

The luminance-weighted average of this vector is about 2.35, so overall brightness
is preserved while the warm color balance is restored.

### 5.3 Additive glow must be excluded from the gain

A subtle but important detail: the selection highlight is added inside the shader:

```glsl
#ifdef GLOW
    finalColor.rgb += glowMap.rgb * glowMap.a;
#endif
```

If the gain is applied to the final output, it amplifies the highlight too, blowing
selected characters out to pure white. Correct approach: apply the gain to the base
lighting **before** the glow is added, or pre-scale the glow by the reciprocal gain.

## 6. Incremental update workflow

Repacking and reflashing the full multi-gigabyte split package for every experiment
is slow and wasteful. Instead:

1. Only the shader split (about 1.2 MB) changes between iterations.
2. Sign the rebuilt split with the same key as the original installation.
3. Use the Android package installer session API to replace only that split:
   `pm install-create` → `pm install-write` → `pm install-commit`.
4. Relaunch and capture a screenshot.

This reduces each iteration from gigabytes to ~1 MB.

Important packaging detail: the target APK bundle uses PlayCore asset packs and has
integrity protection that checks the **declared CRC in the ZIP local file header**,
not the actual data. When patching bytes in place, do **not** update the CRC field —
otherwise integrity verification fails.

## 7. Validation

Use identical scenes for before/after comparison. Note that scene composition
(percentage of bright sky vs. dark ground) can shift p50 by tens of units, so
histogram values alone can mislead — the final brightness was chosen by visual
inspection of the actual device, with histograms used only as a sanity check.

Result after the per-channel fix:

| Metric | Reference | Before fix | After fix |
|---|---|---|---|
| mean | 129.9 | 56.7 | 135.0 |
| p50 | 130.2 | 55.5 | 132.3 |
| p95 | 206.8 | 86.8 | 206.6 |

## 8. Known remaining issue: missing shadows

Diagnostics showed the shadow test itself never takes effect on the affected device:

- `NdotL = 1.0`, `lightColor[0] = 1.0`, `lightPosition[0].a = 1.0` (shadowed direction
  light enabled).
- Shadow sample returns `1.0` everywhere (fully lit).
- Shadow coordinates are inside `[0,1]`, so it is not a clamp/out-of-range problem.
- Changing the depth comparison from `z + 0.5` to `z*0.5 + 0.5` made the **entire**
  scene fall into shadow, which indicates the shadow map content itself is wrong.

Likely culprits: the shadow-filter vertex shader leaves `texCoord.z` untransformed,
another passes `texCoord.z += 0.495`, and the shadow FBO depth format may differ.
This remains unfixed and is documented as a follow-up.

## 9. Takeaways

1. Establish a numeric baseline before changing anything.
2. A constant ratio across percentiles means linear scaling; a varying ratio means
   gamma / tone mapping.
3. Eliminate upper pipeline layers (blend, LUT, AO, compositor) before editing shaders.
4. Use the plaintext GLSL, not compiled shader containers.
5. Per-channel gains are needed when the defect is channel-dependent.
6. Additive effects (glow) must be excluded from brightness compensation.
7. Iterate with incremental split updates, not full-package reflashes.
