# Titan Quest on Mali GPUs — Rendering Fix Notes

Community notes on repairing rendering problems in the Android version of
**Titan Quest** (reported version 3.0.5339) on a MediaTek Dimensity 9400 with
ARM Mali-G925-Immortalis MC12 (Android 17). A Snapdragon/Adreno device was used
as the visual reference for the same village scene.

All fixes are shader-level. The game ships plaintext GLSL inside its shader
archive, so no root and no engine replacement was required. No game assets or
APKs are redistributed here; only the diagnosis and shader diffs are published.

| # | Symptom | Finding | Fix |
|---|---------|---------|-----|
| 1 | Whole 3D scene dark (~0.42x), UI fine | Lit-material output was too low, channel-dependent | Per-channel gain on 11 pixel shaders |
| 2 | Depth comparison unreliable | `precision highp float` does not cover samplers | Explicit `highp sampler2DShadow` / `sampler2D` and highp coordinates |
| 3 | No ground shadows | Terrain material receives no directional light -> it never samples the shadow map | Sample the valid shadow map directly in the terrain PS |
| 4 | White clothes / hovered NPC blown out to pure white | Global gain clips highlights; additive hover highlight on top | Soft highlight shoulder + weaker hover highlight |

The public patch for the final state is [`shader-fixes.patch`](shader-fixes.patch).

---

## 1. Dark scene compensation

The first symptom was a uniformly dark 3D image on the Mali device, while 2D UI
pixels were normal. Comparing the same scene against the Adreno reference:

| Quantile | Reference | Broken device | Ratio |
|---|---|---|---|
| p25 | 100.2 | 42.0–44.4 | 0.42–0.44 |
| p50 | 130.2 | 55.5 | 0.43 |
| p95 | 206.8 | 86.8 | 0.42 |

A constant ratio across the whole tonal range pointed to a multiplicative loss.
Per-channel ratios were slightly different (R ≈ 0.393, G ≈ 0.437, B ≈ 0.479),
which also gave the broken image a cold cast.

Things ruled out first by binary experiments: alpha blending / compositor
(`RGBX` and `blend=NONE` made no difference), the colour-grading LUT, ambient
occlusion, a gamma LUT (stubbed out in the binary), updatable GPU drivers, and
any vendor-specific branch in the game code.

### 1.1 Gains

A single gain of `2.38` restored the median but left the colours washed out.
The first per-channel value was:

```glsl
finalColor.rgb *= vec3(2.54, 2.30, 2.06);
```

It was applied to 11 lit-material pixel shaders across five families:
`standard` (5), `terrainlowquality` (1), `foliage` (1), `grass` (1),
`vertexcolorlayers` (3).

That value was later found to be too bright in some scenes (and in particular it
clipped white cloth). Several lower calibrations were tried on-device
(`2.24/2.02/1.81`, `1.95/1.76/1.57`, `2.10/1.89/1.69`). The current working build
uses:

```glsl
vec3(2.24, 2.02, 1.81)
```

with the highlight shoulder described in section 4. These gains are empirical
for this Mali device + game build; they are not universal constants.

### 1.2 Additive glow is not part of the base gain

Selection/glow is added in several shaders after the base colour:

```glsl
#ifdef GLOW
    lowp vec4 glowMap = texture(sampler3, vs_effectTexCoord);
    finalColor.rgb += glowMap.rgb * glowMap.a;
#endif
```

Blindly multiplying the final output by the gain also multiplies that additive
term. For the `standard_*` shaders the glow add was pre-scaled (0.42 in the
saved record) before the final gain. For the `vertexcolorlayers_*` shaders the
gain was moved before the glow add. The clean way to reason about it: scale the
lit base colour, then add the glow, and calibrate the glow weight separately.

---

## 2. Sampler precision (GLSL ES)

`precision highp float;` in `global.glsl` does **not** set the precision of
sampler types — they still default to `lowp` in a GLSL ES fragment shader.
On this Mali GPU the `lowp sampler2DShadow` depth comparison did not behave as
expected. The fix:

```glsl
#ifdef GL_ES
    precision highp float;
    precision highp sampler2DShadow;
    precision highp sampler2D;
#endif
```

All shadow sampler parameters were made `highp`, as were the related varyings
(e.g. `vs_shadowTexCoord` in the vertex shaders and pixel shaders). Evidence:
after the precision change, the same `z*0.5+0.5` diagnostic that previously made
the whole scene shadowed behaved normally.

---

## 3. Missing shadows — terrain never samples the shadow map

An earlier note in this repository hypothesised that the shadow-map contents or
depth format were broken. That turned out to be wrong. The diagnosis below was
done with short-lived diagnostic pixel shaders that wrote intermediate values
straight to the framebuffer.

### 3.1 What the probes showed

1. **Dumping the shadow comparison on terrain** — temporarily output
   `texture(sampler2, vs_shadowTexCoord)` from the terrain low-quality PS.
   Result: a clean binary shadow mask on the ground, including the silhouettes
   of trees, the fountain and characters. The shadow map has data, the terrain
   shadow coordinates are sane, and the hardware comparison works.
2. **Dumping the directional term** — temporarily output the result of
   `getLightFromWsPosition(vs_wsPosition, vs_wsNormal_fogValue.xyz, sampler2, shadowTexCoord)`.
   Result: black everywhere except a soft bluish circle around the fountain
   (a point light). Terrain was getting ambient + point light, but **no
   directional light**.
3. In the shared lighting helper the shadow sample is guarded by:

   ```glsl
   if (lightPosition[0].a > 0.5 && NdotL > 0.0)
       inLight = texture(shadowSampler, shadowTexCoord);
   ```

   With `lightPosition[0]` / `lightColor[0]` empty for the terrain material,
   `NdotL` is 0 and this branch is never reached. The engine's
   `FillLightUniforms` call is present on the terrain render path, but the
   terrain shader instance in the observed frame still had no directional
   light in slot 0. Why the engine loses that uniform for terrain was not
   pursued to a CPU-side root cause.
4. Mesh materials that do receive directional light and sample the shadow map
   (via `getLightFromOsPosition`) behave normally.

Practical warning from probing: reading `lightPosition[0]` / `lightColor[0]`
directly inside the terrain pixel shader made the terrain disappear (likely a
compiler failure / dropped shader). Probe through the helper function's return
value instead of reading those uniforms directly in this shader.

### 3.2 Shader-level workaround

`terrainlowquality_lightdiffuseps.ps.glsl` has already computed
`shadowTexCoord = vs_shadowTexCoord` and does `shadowTexCoord.z -= 0.001`.
After the normal shading result is computed:

```glsl
// terrain directional light is missing in the engine light uniforms;
// apply the shadow sample directly
lowp float tqShadow = texture(sampler2, shadowTexCoord);
fragColor.rgb *= mix(0.45, 1.0, tqShadow);
```

* Shadowed terrain is multiplied by `0.45`; lit terrain is unchanged.
* `mix(low, 1.0, tqShadow)` also keeps fractional values from the filtered
  compare, so shadow edges stay soft.
* The shadow map was already being rendered every frame before this fix. Only
  the lookup was missing for terrain.
* `0.45` is a tunable look parameter, not derived from engine data. Only the
  sunny outdoor village was verified; night / interior scenes were not.

Result: tree, fountain and character shadows appear on the terrain, as in the
reference. This is a rendering workaround, not a repair of the engine's
light-uniform filling.

---

## 4. Blown-out whites and the hovered/selected NPC

After the brightness gain was tuned, a hovered NPC (white robe) became pure
white and lost all folds, while the Adreno reference showed a normally shaded
robe with a red sash. This turned out to need two separate changes.

### 4.1 Soft highlight shoulder

Simply lowering the global gain was not sufficient. At `1.95` the whole frame
became dark while the white robe was still clipped, because bright texture ×
bright lighting goes far above 1.0 and then gets clamped. The final working
version keeps the calibrated gain and compresses only the bright end, in
`standard_lightdiffuseambientps.ps.glsl`:

```glsl
vec3 tqOut = finalColor.rgb * vec3(2.24, 2.02, 1.81);
const float tqT = 0.66;   // shoulder start
const float tqA = 0.85;   // soft asymptote
vec3 tqComp = vec3(tqA) - vec3(tqA - tqT) * exp(-(tqOut - vec3(tqT)) / (tqA - tqT));
tqOut = mix(tqOut, tqComp, step(vec3(tqT), tqOut));
fragColor = vec4(tqOut, finalColor.a);
```

The curve is continuous in value and slope at `tqT` and approaches `tqA`
instead of clipping. Mid-tones are untouched; folds in white cloth survive.

### 4.2 Hover highlight

`standard_highlightps.ps.glsl` is an additive pass drawn for highlighted
objects. Its alpha uses `pow(1 - abs(dot(viewDir, normal)), 2)`; with a top-down
camera many surfaces face the camera only weakly, so much of the model receives
highlight. On the reference device it is subtle; combined with the gain on this
device it was blinding.

The alpha of this pass was reduced to 40 %:

```glsl
fragColor = vec4(highlightColor.rgb,
                 finalHighlight * highlightColor.a * baseMap.a * 0.4);
```

Disabling this pass alone (alpha 0) did not make the robe normal — the base
colour was also clipping — and lowering the whole-frame gain alone did not
either. The combination of shoulder + softer highlight is what matched the
reference.

### 4.3 Numbers from the last calibration pass

Screen-wide luminance statistics from screenshots of the same village
(different frames, not pixel-identical; used only as a sanity check):

| | Reference | gain 2.54 (too bright) | gain 1.95 (too dark) | latest candidate |
|---|---|---|---|---|
| mean | 119.7 | ~135–140 | 107.1 | 125.0 |
| p50 | 125.3 | ~140–147 | 109 | 127 |
| p90 | 184.3 | ~195–202 | 163 | 188 |

Visual inspection on the device remains the final judge. Brightness values that
look right on one scene can be off in another; the numbers above are not a
portable profile.

---

## 5. Rendering cost

The fix adds work only inside existing pixel shaders:

* Terrain: one extra shadow-map compare sample per terrain fragment + a mix/mul.
* Standard lighting: three `exp()` plus a few selects for the highlight shoulder.
* Hover highlight: one extra multiply on alpha.

No extra render pass, render target, shadow-map resolution change, draw call,
geometry, or CPU logic was added. The shadow map was already being rendered
before the fix. In-game FPS counters in the screenshots stayed at 120–121 on the
test device. No abnormal power/heat impact was observed.

---

## 6. Applying the patch

[`shader-fixes.patch`](shader-fixes.patch) is a unified diff against the
plaintext GLSL tree extracted from the game's shader archive (`opengl/**`).
From the directory that contains `opengl/`:

```sh
patch -p1 < shader-fixes.patch
```

Then repack the modified files into the shader archive, rebuild and sign the
shader split, and install it (see section 7).

The patch touches 16 files: the 11 gain-compensated pixel shaders, the shared
`global.glsl`, the shadow-precision varyings/samplers, the terrain shadow
workaround, and the hover highlight alpha.

---

## 7. Field notes and pitfalls

* **Shader source**: `.ssh` files are compiled binary containers; the
  `opengl/**/*.glsl` files in the same archive are the plaintext GLSL actually
  used on the device. They are the files to edit.
* **Cheap iteration**: the shader split is ~1.2 MB while the full install is
  several GB. Rebuild/sign only the shader split and install it with the
  package-installer session API (`pm install-create` → `pm install-write` →
  `pm install-commit`), then relaunch and screenshot.
* **Do not rewrite ZIP CRCs blindly**: the observed installation performed an
  integrity check on the ZIP local-header declared CRC rather than on the real
  data CRC. In-place patching of the native library had to keep the declared
  CRC untouched. (Shader splits are rebuilt and re-signed as a whole, which is
  a different path.)
* **Binary screenshot transfer**: `adb exec-out screencap -p > file.png` must be
  run from a binary-safe shell. Redirection through PowerShell text pipelines
  produces UTF-16 and an unreadable PNG.
* **Keep probes short-lived**: diagnostic colour shaders make the scene look
  broken. Restore the clean patch after each probe and keep a known-good copy.
* **Probe tips**: encode a value in one colour channel; scale values by 0.5 to
  avoid saturating 8-bit output; use distinct channels for independent
  variables; prefer outputting the real helper function's return value instead
  of reimplementing its math (precision differences matter here).
* **Quantitative baseline**: compare per-channel quantiles of the same scene
  before and after every change. A constant ratio across percentiles means a
  linear scale; a varying ratio means gamma/tone mapping or clipping.

---

## 8. Scope and limitations

* Verified on one Mali device (Dimensity 9400 / Mali-G925-Immortalis MC12,
  Android 17) with Titan Quest 3.0.5339. Other Mali GPUs / game versions may
  need different constants or may already behave correctly.
* The terrain shadow fix is a shader workaround for a missing directional-light
  uniform; the engine-side cause was not identified.
* Shadows were verified only in the daytime outdoor village.
* Brightness/gain values are empirical calibrations for this display and build.
* This is a community technical record, not an official patch from the game's
  publisher. Game files are not included.
