# Nalox FF CC — Analysis & Preset Notes

**Deliverables:** `Nalox-FF-CC.ffx` (v1, built-in-based) and `Nalox-FF-CC-v2.ffx` (v2, external-plugin build — see the v2 section at the bottom) — one-click presets for an **Adjustment Layer**.
Apply: select an Adjustment Layer over your gameplay → Animation → Apply Animation Preset → pick the file. Then run your usual Topaz step as you already do (Topaz is not part of this CC).

**References downloaded** (all 60 fps, square 1:1): ref1 `sR34kK3lxNw` 2160×2160, 52.1 s · ref2 `TA09TLy1BdE` 1080×1080, 42.6 s · ref3 `0kYsfUYyVuM` 2160×2160, 21.1 s · ref4 `lUOUfnKOMeo` 2160×2160, 34.1 s.

## What each video looks like

- **Ref 1:** Bright, punchy teal-orange. Sky is very saturated cyan, oranges/HUD pop, textures look etched and hyper-detailed, ice/FX highlights bloom cyan-white. Clean — no grain, no vignette. Detail-pop first, color-pop second.
- **Ref 2:** Softer (1080p source, more motion blur). Strong teal-orange color-pop — mint-teal walls, deep cyan sky, neon red-orange jacket, deep near-black shadows, mild sharpening only. Color-pop first.
- **Ref 3:** HDR-painterly, strongest local contrast of the four. Stone/grass textures look waxy-etched, grass hue-pushed to saturated yellow-gold, blue-tinted shadows, colors clip hard, electric FX bloom. Denoised-smooth surfaces.
- **Ref 4:** Most aggressive overall. Extreme saturation (neon yellow-orange grass, electric-blue gloo walls), etched HDR detail, warm-dominant with cyan accents, deep blue-black shadows, bright edge-glow on the character.

**Shared DNA (all 4):** high saturation · teal/cyan shadows + warm orange highlights · strong S-curve with blacks at true black · strong local contrast ("clarity") · bloom only on bright FX · zero film grain · zero vignette.

Likely stacks (inference from the rendered look, not certainty):
- Ref 1 — Looks-style teal-orange grade + Sapphire Sharpen/Glow + Topaz upscale.
- Ref 2 — Looks teal-orange preset, gentle sharpen, Topaz lightly or none (1080p feel).
- Ref 3 — Looks/BCC HDR-style local contrast + strong hue pushes + S_Glow + Topaz denoise/upscale.
- Ref 4 — Same family as ref 3 (same editor's watermark) pushed harder: max saturation, stronger glow/edge light.

## What's inside Nalox-FF-CC.ffx (in order)

The preset is assembled from genuine After Effects-written effect blocks cloned from your own working preset library, with the values below patched in — every byte is real AE data, so it applies like any of your other .ffx files.

1. **Exposure** — Master Exposure +0.12, Offset −0.02, Gamma 0.90 (shadow depth + slight lift)
2. **Color Balance** (split tone) — Shadows R −15 / G +12 / B +30 (teal) · Midtones R −5 / G +3 / B +10 · Highlights R +16 / G +3 / B −14 (warm)
3. **Brightness & Contrast** — Brightness −4, Contrast +42 (the S-curve punch)
4. **Vibrance** — Vibrance +45, Saturation +28 (strong pop, skin stays sane)
5. **Unsharp Mask (Detail)** — Amount 80, Radius 1.6, Threshold 0 (fine detail / texture etch)
6. **Unsharp Mask (Clarity)** — Amount 50, Radius 12, Threshold 0 (the HDR local-contrast feel)
7. **S_Glow** (Sapphire — cloned as-is from a proven FF CC preset in your library) — the FX bloom

**Glow note:** AE's built-in Glow could not be cloned into the file (no preset in your library uses it — every FF editor, including the reference creators, uses Sapphire's S_Glow, which you own). If you ever want the pure built-in substitute, delete S_Glow and add built-in Glow: Threshold 65%, Radius 100, Intensity 1.2.

## Tweak knobs

- **Too strong / too crunchy:** lower Unsharp Mask (Clarity) Amount 50 → 30 first; then Contrast 42 → 32.
- **Night / dark maps:** Exposure +0.12 → +0.25 and Gamma 0.90 → 0.95; drop Vibrance Saturation 28 → 20 so neon signs don't clip.
- **More ref-4 aggression:** Vibrance Saturation 28 → 40 and Color Balance Highlight Red +16 → +22.

## Honest limits

- Real .ffx files are binary (RIFF), not XML — so this file was built by cloning and value-patching real AE-written effect blocks from your own presets rather than hand-writing data; structure re-validated chunk-by-chunk after assembly. There is no After Effects on this machine, so the first true apply-test is in your AE — if anything misbehaves, the fallback is rebuilding the 7 effects by hand from the values above (2 minutes).
- The "etched/HDR" part of the references also comes from Topaz in their chain — you already do that step yourself; this preset is the AE CC part only.

---

# v2 — External-plugin build (`Nalox-FF-CC-v2.ffx`)

Built after a forensic pass over the same 4 references: consecutive frame pairs at the fastest pans/flicks (found by a motion scan), 100% crops, and pixel-level noise/edge measurements. Every block is cloned from a real preset in your own library (FF_CC / Pro_CC / RMBS_Grade); the only values changed are RSMB's, patched in both storage copies inside the block and re-verified from the finished file.

## Scan verdicts (per video)

- **Motion blur / RSMB — LIKELY in all 4.** The blur is per-pixel and selective, which only optical-flow motion blur (RSMB) produces: ref1 @27.9 s — background streaks into long smooth vector trails during a pan while the character stays coherent; ref2 @4.7 s — character + left scene streak hard while the right wall and the crosshair stay razor sharp (frame-blending or a directional blur would smear those too); ref3 @6.8 s — texture combed along the motion vectors, continuous, not ghosted; ref4 @4.7 s — grass warped into directional trails, character comparatively clean. A 60 fps game capture has almost no native blur, so this blur was added in the edit.
- **Sharpening — Sapphire S_Sharpen pattern (multi-scale), + BCC Unsharp as the clarity layer.** Detail is etched at several scales at once (fine cracks AND stone shapes pop) while flat areas stay clean — S_Sharpen's multi-scale model with an edge threshold; a single-radius built-in Unsharp can't do that. The extra wide-radius local contrast matches BCC Unsharp Mask (the same pairing your own FF_CC / Pro_CC presets use).
- **Glow — Sapphire S_Glow.** Bloom appears only on bright FX, in the FX's own colour (cyan ice, orange flame), with soft rolloff — threshold-based glow, not whole-frame diffusion (no Boris Film Glow / Looks diffusion haze detected).
- **Colour pipeline — Magic Bullet Looks family.** Teal shadows + warm highlights + hard S-curve + hue pushes (ref3 grass → yellow-gold) in all 4; consistent with the Looks-based grades in your own library.
- **Not present (re-verified):** film grain (flat-area noise σ ≈ 0.2–0.3 @2160p — surfaces are clean/denoised), halation (no red-orange fringe on blown highlights; bloom stays in-colour), chromatic aberration (HUD/crosshair edges neutral), vignette.
- **Suspected but out of preset scope:** Topaz-style denoise/upscale in their chain (waxy-smooth flats + etched detail) — your own Topaz step already covers this.

## v2 stack (in order)

1. **MB LookSuite3** (Magic Bullet Looks, from FF_CC, as-is, Strength 100) — the teal-orange colour pipeline.
2. **S_Sharpen** (Sapphire, from FF_CC, as-is) — Amp 2.5, Edge Threshold 0.09, Small Detail Size 3.4, detail scales Tiny 2.3 / Small 2.5 / Medium 1.4 / Large 2.1.
3. **BCC Unsharp Mask** (Boris, from Pro_CC, as-is) — Radius 12, Amount 3.0, Threshold 0 — the wide-radius clarity layer.
4. **S_Glow** (Sapphire, from FF_CC, as-is) — Brightness 0.5, Threshold 0.5, Glow Width 96, channel widths R 1.0 / G 1.2 / B 1.4.
5. **RS Motion Blur Pro** (RE:Vision, from RMBS_Grade, patched) — Main_BG Blur Amt **0.5**, Sensitivity **80**; FG1 Blur Amt **0.5**, Sensitivity **80** (donor had 1.3 / 100 / 70 — 1.3 is a heavy cinematic setting; 0.5 with sensitivity 80 is the standard 60 fps gaming-CC strength and keeps HUD/text from smearing). Track Frame: Auto, GPU: On — as the donor had them. Runs last so it blurs the finished grade, like the references.

## What changed vs v1

- v1's built-in Exposure / Color Balance / Brightness & Contrast / Vibrance grade is **replaced by the real MB LookSuite3 block** (the colour engine the scan points to).
- v1's two built-in Unsharp Masks are **replaced by S_Sharpen + BCC Unsharp Mask**.
- S_Glow now comes from FF_CC (Brightness 0.5 — v1's donor copy was nearly off at 0.04).
- **RSMB added** — v1 had no motion blur at all; the scan shows it's a core part of their look.
- Honest gaps: no donor blocks exist in your library for Neat Video, FilmConvert, Dehancer, Universe, or Twixtor — the scan didn't call for them (no grain/halation/CA to reproduce), so nothing was faked. FG1 Sensitivity exists only in RSMB's main parameter record in the donor block (no secondary copy) — patched there and verified.

---

# Deep pipeline scan (second pass — where the quality REALLY comes from)

Question behind this pass: the friends' quality does not come only from the AE CC. Measurements below were run on the delivered YouTube files (AV1); methods are stated with each number, and confidence is graded honestly — YouTube compression caps what can be proven.

## A. Frame interpolation — RULED OUT in all 4 videos (high confidence)

- **Parity residual test** (each frame vs the average of its two neighbours, normalised by local motion; if alternate frames were synthesised from their neighbours, that parity's residual collapses): ref3 **0.658 vs 0.652**, ref1 0.815 vs 0.821, ref2 0.784 vs 0.783, ref4 0.672 vs 0.672. No parity moves. Mod-3 test (20→60 fps) is equally flat. No duplicate-frame cadence, even/odd motion symmetric.
- Per-frame camera steps during ref3's fastest pan are irregular (displacement CV ≈ 0.58) — human jitter, not the metronomic equal steps of interpolated motion.
- **Verdict: every one of the 60 frames per second is a genuine frame.** No Topaz interpolation, no FlowFrames/RIFE, no Twixtor, no CapCut frame generation. The "120 fps feel" is real high-rate gameplay (Free Fire rendering at 90/120 Hz on a high-refresh device, delivered at 60) + RSMB's liquid blur + noise-free frames. If a 120 fps master was decimated to 60, the kept frames are still all real — there is nothing here to reproduce with an interpolator.

## B. True resolution — ref3 is an AI upscale of a ~1080p master (high confidence)

- **Roundtrip detail test** (downscale ×0.5 and back; genuine detail is destroyed by the trip, fake detail survives): ref3 **0.941**, ref1 0.901, ref4 **0.744**, known-Lanczos-upscale control **0.985**. Sweep across factors: ref3's detail saturates by ×0.85 → its real detail ceiling is ≈1080p class. ref4 keeps genuine detail up to ≈1440p class — the most honest 2160 of the three. ref2 is genuine native 1080.
- **Watermark proof:** ref3's burned-in "DAZAI" text has ~6 px strokes with ~3 px soft edges at 2160 and **zero overshoot halo** — that text was rendered at ~1080 and upscaled ×2 with everything else. A 2160-native overlay would be twice as wide and razor sharp.
- **Texture proof:** ref3's stone/grass carries swirly, painterly, AI-synthesised pseudo-detail (visible at 100% crops) that no sharpen filter can invent — an AI enhancer generated it.
- So the 2160×2160 frame is a delivery size, not a capture size — for ref3 the whole edit (CC + text) was finished at ~1080p and upscaled as the last step.

## C. Denoise — strong, enhancer-class, in ref3/ref4 (likely)

- Flat-area noise σ (median of the flattest quartile of low-gradient 48×48 blocks, native res): **ref4 0.88 · ref3 0.97** · ref2 1.00 (at 1080) · **ref1 1.76**. At identical codec/resolution/bitrate, ref3/ref4 (same editor) run ~45% cleaner than ref1 — a real denoise stage, consistent with the AI enhancer's denoise+upscale single pass. Not capture alone, and not Neat-level forensic zero.

## D. Sharpening — two detail layers, only one of them is a sharpen filter

- **No sharpening after the upscale:** the cleanest measurable edges at 2160 (ref3 watermark, ref1's clean edges) show overshoot ≈ 0 — nobody ran S_Sharpen/BCC on the 2160 master.
- The two visible scales of "detail" in ref3 = (1) the multi-scale sharpen at the 1080 stage (the S_Sharpen pattern from the v2 scan) and (2) AI-synthesised micro-texture from the enhancer. Not two AE sharpen passes. The v3 preset (S_Sharpen + BCC clarity, applied BEFORE Topaz) already mirrors layer (1) correctly.

## E. RSMB amount — at least our 0.5; stronger background can't be proven past it

- At ref3's pan peak (6.80 s), the maximum gradient anywhere in the 2160² frame is 28 levels/px — every edge is smeared — and horizontal high-frequency energy falls to **0.59×** the vertical (still frame: 0.98) — strong directional blur along the motion, background-selective as in the v2 scan.
- But YouTube's AV1 at ~7.5 Mbps also collapses high frequencies in full-screen motion, and the two effects are confounded in the delivered file. The streak evidence fits Main_BG ≈ 0.5–1.0; **0.5 is inside the measured range, so the preset value stands.** Optional taste knob: Main_BG 0.5 → 0.75 gives ref3's meltier background (keep FG1 at 0.5 to protect HUD/text).

## F. Export / upload — the silent quality stage (proven)

- YouTube serves the 2160 uploads at **~7.5–7.7 Mbps (AV1)** vs ref2's 1080 upload at **1.58 Mbps** — a ~4.8× bitrate ladder difference. ref2 is the control case: similar editing, visibly softest file, purely because it was uploaded at 1080. A large slice of "their quality" is simply uploading at 2160.
- No banding penalty: ref3's sky gradient runs 17.5 levels over 360 rows with a max step of 0.71 — clean. Aspect is square 1:1 full-frame; no crop trick. Ref3's grade clips grass/sky to the rails — part of the HDR feel, already in the Looks block.

## The likely full pipeline (in order)

1. **Capture** — Free Fire at max graphics on a high-refresh device/emulator, ~1080p render, recorded at 60 fps (possibly rendered at 90/120 Hz). *Likely* (all frames genuine; detail ceiling ≈1080 for ref3, ≈1440 for ref4).
2. **Edit + CC at ~1080p** — Looks grade → S_Sharpen → BCC clarity → S_Glow → RSMB, plus watermark/text. *Proven for the text (rendered at 1080); the CC order/values are the v2 scan's verdicts.*
3. **AI enhance (Topaz Video AI class)** — denoise + detail synthesis + upscale 1080 → 2160, as the LAST processing step. *Likely* (painterly synthesised texture + σ drop + detail ceiling; the brand can't be proven from the file — CapCut/HitPaw enhancers leave similar traces — but Topaz is the standard tool in this scene).
4. **Upload at 2160×2160, 60 fps** → YouTube's premium bitrate ladder. *Proven* (delivered files: 2160, ~7.6 Mbps AV1).

## What this means for the preset — NO v4

Nothing measured contradicts the v3 stack; every new finding lives **outside** After Effects. The gap between Arjun's renders and ref3 is pipeline, not CC values:

1. **Order:** apply the AE preset at capture resolution (~1080p comp), then run Topaz LAST (denoise + upscale to 2160). Never sharpen after Topaz — the references don't.
2. **Topaz settings are the real gap:** ref3's etched-painterly texture and clean flats come from a detail-recovery/enhancement model (Proteus/Iris class) with denoise engaged, run as the final pass — a mild or denoise-only Topaz step won't produce it.
3. **Always upload the 2160 master** — worth ~4.8× YouTube bitrate over a 1080 upload.
4. **Do NOT add frame interpolation** (no Topaz Chronos, FlowFrames, Twixtor, CapCut smoothing): the references contain zero synthetic frames; the smoothness is real capture rate + RSMB. Keep Topaz frame interpolation OFF.
5. Optional: RSMB Main_BG 0.5 → 0.75 for ref3's meltier background (taste, not evidence-forced).

---

# v4 — Three Instagram reels folded in (`Nalox-FF-CC-v4.ffx`)

New references, all downloaded in full via yt-dlp (Instagram VP9 delivery): **ref5** `DebA-YQMw6b` — 1080×1080, 60 fps, 3.78 Mbps, 66.3 s, editor watermark "NEXUS" · **ref6** `DaX7LxCqCv0` — 1080×1080, 60 fps, 5.17 Mbps, 17.8 s · **ref7** `DfzcUwxAAD6` — 1360×1080, 60 fps, 7.67 Mbps, 13.5 s, editor "AADI FF". Three different editors. (Instagram delivery is a re-encode, so fine measurements carry wider error bars than the YouTube passes.)

## Per-reel findings

- **Ref 5 — the family look, pushed harder.** Mean saturation 0.418 vs ref1's 0.289 (+45%); teal-leaning shadows (darkest-decile RGB 28/29/33); etched painterly texture (palm trunk, grass) = enhancer + multi-scale sharpen; consecutive frames at the 36.2 s push-in show the background streaking along motion while the character stays coherent — RSMB FG/BG separation again. Flat-area σ 2.94 (moderately cleaned). Editing: one continuous clip with a single 1-frame black splice at 54.5 s.
- **Ref 6 — a DIFFERENT direction (the outlier).** Bright, lifted, pastel-clean: median luma 156.8 vs 107–118 for every other ref; shadows tinted hard cyan (10/37/51); satP90 0.971 (huge saturated areas — the electric-blue gloo wall — but washed midtones overall). Softest chain of the seven (σ 6.95, least enhancer evidence). At its 11.5 s pan the blur streaks *everything* including HUD — far less FG-selective than ref5/ref7, i.e. weaker/global blur rather than tuned RSMB Pro. This is the "bright cyan" school (cf. Creator_CC in the library: no Looks, gentler S_Sharpen Amp 1.0).
- **Ref 7 — the aggressive extreme of the family.** Highest saturation of all seven refs (mean 0.526, satP90 0.973), highlights clipped to full white (p99 = 252 — the blown ice-wall core), cleanest file (σ 1.36 → strongest denoise/enhancer pass), pine trees carry bright etched edge outlines (multi-scale sharpen + AI detail synthesis). At the 11.0 s kill moment the background smears into long horizontal trails while character + flame stay coherent — the strongest selective (RSMB) background blur of the set. One continuous 13.5 s clip, zero cuts.

## What v4 changes vs v3 — and what it deliberately doesn't

1. **ADDED: Vibrance (ADBE Vibrance, cloned as-is from Creator_CC) at position 2, right after Looks — Vibrance +30, Saturation +15** (both storage copies re-read from the finished file: 30.0 / 15.0). Why: ref5 and ref7 both sit measurably above the earlier refs on saturation, and v3 had no post-Looks saturation stage. The library's own editors pair the Looks grade with exactly such a stage (Hue/Saturation +15 in Best_of_Era_FF_CC, +20 in Creator_CC). Vibrance was chosen over Hue/Saturation because its value storage is unambiguous (pard float64 = cdat float64) and it lifts weak colours before strong ones, protecting skin tones; Hue/Saturation's master-saturation stream copy reads 0.0 against a +15/+20 parameter record in every donor, so it could not be patched or verified to the standard the tdix lesson demands.
2. **CHANGED: RSMB Main_BG Blur Amt 0.5 → 0.75** (patched in both storage copies — parameter-record fixed-point and stream float64 — and re-verified from the finished file; FG1 stays 0.5, Sensitivity stays 80/80). The deep scan had already put ref3's background in the 0.5–1.0 range and flagged 0.75 as its value; ref5 and ref7 now confirm the meltier background is the family norm.
3. **NOT changed — S_Sharpen:** FF_CC's settings (Amp 2.5, scales 2.3/2.5/1.4/2.1) are byte-identical in Best_of_Era_FF_CC — the aggressive family shares one sharpen setting; v3 already carries it.
4. **NOT changed — S_Glow:** all three library donors share Glow Width 96 and differ only in Brightness (FF_CC 0.5 / Best_of_Era 0.3 / Creator 0.04). v3 already carries the strongest (0.5). Ref7's bigger bloom is its blown-white FX content crossing the same threshold, not a wider glow — no invented values.
5. **NOT added — vignette / film effects:** the library contains them (CS Vignette in Nalox_Dark_Quality, S_FilmDamage in Elite_CC) but none of the seven references shows a vignette, grain, halation or CA. Nothing was faked.
6. **Ref 6 conflict — resolved for the majority DNA:** ref6's lifted pastel direction is one editor of seven and contradicts the other six on contrast, saturation structure and blur selectivity. v4 follows the six; ref6's look would be a separate preset (its recipe is approximately Creator_CC's own chain), not a compromise inside this one.

## v4 stack (in order)

1. **MB LookSuite3** (from FF_CC, as-is, Strength 100) — colour pipeline
2. **Vibrance** (from Creator_CC, as-is) — Vibrance +30, Saturation +15 — NEW
3. **S_Sharpen** (from FF_CC, as-is) — Amp 2.5, Edge 0.09, scales 2.3 / 2.5 / 1.4 / 2.1
4. **BCC Unsharp Mask** (from Pro_CC, as-is) — Radius 12, Amount 3.0
5. **S_Glow** (from FF_CC, as-is) — Brightness 0.5, Threshold 0.5, Width 96, R/G/B 1.0 / 1.2 / 1.4
6. **RS Motion Blur Pro** (from RMBS_Grade, patched) — Main_BG Blur **0.75**, FG1 Blur 0.5, Sensitivity 80 / 80

Assembly: same proven method — genuine donor blocks only, every tdsp tdix rewritten to the strict 0,1,2,3,4,5 stack sequence, trailing XMP restored, chunk tree walks cleanly to the RIFF boundary (206,550) + 3,783 B XMP. File: 210,333 B, md5 `8621fb4f44f36c3b8c3ed700186d8186`. Every value above was re-read from the finished file; every block is byte-identical to its source except the RSMB block (exactly 2 bytes — the two Main_BG Blur Amt copies).

## AE or Premiere Pro — where do they do this work?

**Verdict: the CC is done in After Effects (confidence ≈ 75–80%). The cutting host can't be identified — and barely matters, because the reels are single continuous clips with 0–1 cuts.**

- *Can't decide it:* the four plugin families in the stack — Magic Bullet Looks, Sapphire, Boris BCC, RE:Vision RSMB — all ship Premiere Pro versions too, and Lumetri-style grading leaves no unique fingerprint here (no Lumetri signature was detected in any of the seven refs; the one library preset containing a Lumetri block, FF_Pro_CC, is itself an AE-saved .ffx, since Lumetri also exists inside AE).
- *Points to AE:* (1) This scene's looks circulate as **.ffx presets — an After Effects-only format** (Premiere cannot read .ffx; it uses .prfpset). Arjun's entire donor library is .ffx files authored by editors in this exact scene, built from deep multi-plugin stacks of exactly the kind analysed here. (2) The stack is applied as one adjustment-layer-style chain of 5–6 heavy effects — the standard AE CC workflow; the same chain in Premiere is possible but is not how these editors package or share their work. (3) RSMB Pro's separate Main_BG / FG1 object setup in the donor preset is the RE:Vision multi-layer workflow most commonly driven from AE.
- *Editing evidence is neutral:* ref5 is one 54 s take + a 1-frame black splice; ref7 has zero cuts; ref6 one end cut. No Premiere-signature transitions (no Morph Cut, no dip-to-colour), no AE-signature compositing either. Watermarks are static text overlays — both hosts do those.
- *Honest caveat:* a rendered file can never prove the host outright. A determined editor could rebuild the identical chain inside Premiere with the same plugins. But everything about how these looks are *shared and reused* in this scene says AE — and for Arjun it changes nothing: his preset is an AE preset either way.

---

# Topaz estimate — how many passes, which model, what settings

Question (Arjun): "They use Topaz — how many times do they apply it, and with what settings?" New measurements this pass: multi-factor roundtrip sweeps + radial FFT spectra on all 7 refs, flat-area σ on fresh stills, clean-edge overshoot, a stroke profile through ref3's "DAZAI" watermark, glow-falloff width in ref7's kill frame, and a periodic-grid (blockiness) sweep. Exact slider values **cannot** be read from a YouTube/Instagram re-encode — what follows is the narrowest ranges the measurements support, each graded.

## Pass count — ONE enhance generation (likely, all enhanced refs)

- **No second spectral knee anywhere.** Every ref's radial spectrum rolls off smoothly once. A second upscale generation leaves a shelf near the intermediate Nyquist (e.g. 0.5 for a ×2 second pass) — none of the seven shows one.
- **Watermark stroke test (ref3):** a horizontal profile through the "DAZAI" letters is a **single smooth sigmoid** — one derivative peak, ~2–3 px transition at 2160 (≈1–1.5 px at the 1080 master). Two enhance generations over that text would have widened it ~2× and/or stepped the profile. Neither is present.
- **No texture-on-texture:** ref3/ref7's synthesised micro-texture is one generation deep — fine detail sits *on* clean denoised flats, never on top of an older synthesised layer.
- Verdict per ref: ref1 **1** · ref3 **1** · ref4 **1** · ref5 **1 (light)** · ref7 **1** — all *likely*. A second pass on ref7 cannot be absolutely excluded (its synthesis is dense enough to hide a first generation), but **no measurement requires one** — one strong pass explains everything. ref2: **0–1, none clearly detected**. ref6: **none detected**.

## Upscale factor (source detail ceiling → delivered)

| Ref | Source (est.) | Delivered | Factor | Grade |
|---|---|---|---|---|
| ref1 | ~1440–1800 class | 2160 | ×1.2–1.5 | estimate |
| ref2 | native 1080 | 1080 | ×1 (none) | likely |
| ref3 | ~1080 | 2160 | **×2** | high confidence |
| ref4 | ~1440 class | 2160 | ×1.5 | likely |
| ref5 | ~970–1080 | 1080 (IG) | ×1 (enhance at native res) | estimate |
| ref6 | ~864 class | 1080 (IG) | ×1.25 platform/editor upscale, no enhancer detected | estimate |
| ref7 | ~1080 (height native) | 1360×1080 | ≈×1.26 horizontal if from a 1080-square master | estimate |

## Model class — Proteus family (likely)

The texture signature decides it: heavy denoise **plus** invented painterly micro-texture in grass/stone **plus** crisp (not plastic) edges. That combination is Proteus's detail-recovery behaviour. **Artemis** denoises harder but invents less texture (too smooth/waxy for ref3/ref7); **Gaia** is for already-clean CG sources and synthesises little (plausible only for ref4/ref1, whose detail is the most genuine); **Iris** is face-centric — no face-specific enhancement is measurable on these small stylised characters.

- ref3 — **Proteus** (runner-up: Artemis) · ref7 — **Proteus, pushed hardest** (runner-up: a second Proteus pass — unproven) · ref4 — **Proteus** (runner-up: Gaia) · ref1 — **Proteus, light denoise** (runner-up: Gaia HQ) · ref5 — **Proteus, light–moderate** (runner-up: Artemis) · ref2/ref6 — no model call possible.

## Settings ranges (Topaz Video AI, Proteus manual sliders, 0–100 scale)

Derived from: delivered flat σ (ref3 0.97 · ref4 0.88 · ref7 1.36 · ref1 1.61–1.76 · ref5 2.9–4.1) against typical compressed-gameplay capture noise; synthesis intensity (ref7 highest — HF energy holds to Nyquist, synthesis gain 1.28; ref3's painterly repaint at the source band); clean-edge overshoot (median ≈5% on ref1/ref3 — that includes the upscaled AE-stage halos, so the in-pass share is small).

- **Recover Detail / Enhance:** ref7-class **60–85** · ref3/ref4 **45–65** · ref1 **35–55** · ref5 **30–50**. *(estimate)*
- **Reduce Noise (denoise):** ref3/ref4 **30–50** · ref7 **25–45** · ref1 **10–25** · ref5 **15–30**. *(estimate — σ also falls from the upscale and platform compression, so these are ceilings as much as values)*
- **Sharpen (in-pass):** **0–15, most likely ~0–10** in all enhanced refs. The etched look is NOT made here — watermark edges show no overshoot halo, and delivery-scale edges carry only the upscaled AE-stage sharpen signature. *(likely)*
- **Add Grain: 0 / OFF** *(proven — zero grain in every ref)* · **Frame Interpolation: OFF** *(proven — zero synthetic frames, deep-scan section A)*.
- If they used the older Proteus v3 UI, Revert Compression was **not** cranked on ref3: a measurable 16 px grid (≈8 px at its 1080 master) survives in ref3 on two different scenes (boundary-gradient ratio 1.30–1.43, vs ≈1.03–1.05 in ref1/ref4) — one extra block-codec generation sits somewhere before delivery in ref3's chain (compressed recording or a compressed pre-enhance export; YouTube's own AV1 can't be fully excluded, and no tool can be named). *(measured; seat inferred, low–moderate confidence)*

## Order — Topaz runs AFTER the AE CC (rechecked)

- ref3: text/watermark proven to be inside the upscaled generation (deep-scan B) and its stroke is single-generation (above); CC sharpen halos exist only at the 1080 scale, none at 2160 → **CC at 1080 → enhance last**. *(proven for text, likely for the CC)*
- ref7: glow falloff around the kill-moment flame measures 112 px ≈ **8.2% of frame width** — vs 8.9% predicted if S_Glow Width 96 was applied at a 1080-wide stage and upscaled ×1.26, and 7.1% if applied natively at delivery width. Consistent with **CC at ~1080 → enhance**. *(estimate, direction matches ref3)*
- No ref shows any post-enhance CC. The enhancer is the last processing stage in every chain we can read.

## ⭐ Recommended recipe for Arjun's own Topaz (match ref3/ref7)

1. Finish the AE CC at **1080×1080** (the v4 preset), export a **maximum-quality master** (ProRes 422 / DNxHR, or H.264 at 80–100 Mbps — do not feed Topaz a low-bitrate file).
2. **Topaz Video AI → Proteus (manual), ONE pass**, upscale **×2 → 2160×2160**:
   - **Recover Detail / Enhance: 55** (ref7 aggression: 70)
   - **Reduce Noise: 35**
   - **Sharpen: 5** (keep near zero — your S_Sharpen already did this job in AE)
   - **Add Grain: 0 · Frame Interpolation: OFF**
3. Upload the 2160 file as-is. Never sharpen or re-grade after Topaz.
That single pass at those settings reproduces ref3's chain; sliding Enhance toward 70 and holding everything else gets ref7's harder edge.

---

# The complete software chain — is there anything besides AE + Topaz?

Judged from picture evidence only (platform re-encodes hide the original encoder/metadata). Stage by stage:

- **Capture / recording — present (a compressed recording generation is measurable in ref3 only).** All frames are genuine 60 fps renders, plausibly from a 90/120 Hz device/emulator render (deep-scan A). Render resolution ≈1080p (ref3) / ≈1440p class (ref4). ref3's surviving 8 px-at-master grid says its gameplay reached the editor as a block-codec recording (phone recorder / OBS-class — brand indistinguishable after two re-encodes); ref1/ref4 show no grid (≈1.03–1.05), so no universal pre-AE stage is provable. **Emulator vs real phone: no measurable tell** — both produce identical evidence here. No pre-AE enhancement detected (no sharpen/denoise signature underneath the AE stack's own).
- **Between AE and the enhancer — no separate software stage detected.** The only thing between them is the AE export itself (see chain). No intermediate converter/enhancer signature exists in any ref.
- **After the Topaz-class pass — NO second enhancer.** No texture-on-texture, no second spectral knee, watermark edge single-generation → Wink / Remini / HitPaw / CapCut-enhance second passes: **no evidence in any of the 7 refs**.
- **Finishing grade in DaVinci Resolve (or anywhere else) — no evidence.** No film emulation, halation, grain, or selective-grade signature beyond what the AE Looks stack already explains; the grade's staging (halos at 1080 scale only) places it *before* the enhancer, i.e. inside the AE stage.
- **Deliberate high-quality master export — consistent, not provable.** ref3's sky gradient is banding-free (max step 0.71 levels — deep-scan F) and gradients stay clean across refs, which fits a high-bitrate/ProRes-class master before upload; the platform re-encode hides the actual format, so the honest grade is *likely, format unknowable*. ref3's grid is the one counter-hint (at least one compressed generation existed in its chain).

## The chain, capture → upload

1. **Free Fire** (max graphics, high-refresh device/emulator, ~1080–1440p render) → **screen recording at 60 fps** (OBS/phone recorder class; brand unknowable) — *proven: genuine frames; inferred: recorder details*
2. **After Effects** — cut + CC stack (Looks → Vibrance → S_Sharpen → BCC → S_Glow → RSMB) + watermark, all at master resolution — *proven for text staging; likely for the stack (v2/v4 scans)*
3. **AE export** — high-quality master at master resolution — *likely (format unprovable)*
4. **Topaz Video AI (Proteus-class)** — ONE pass: denoise + detail recovery + upscale to 2160 — *likely (brand = scene standard; settings ranges estimated above)*
5. **Upload of the 2160 file** → YouTube/Instagram premium bitrate ladder — *proven*

Nothing else is in the chain that the files can support: no interpolator, no second enhancer, no Resolve finish, no post-Topaz grade.

---

# v5 — Tuned against Arjun's own v4+Topaz result and a new target (`Nalox-FF-CC-v5.ffx`)

New inputs: **his_test.mp4** — Arjun's own render: v4 CC once in AE → Topaz once → 2880×2160, 60 fps, 17.0 s, H.264 at 50.7 Mbps. This is his master file, NOT a platform re-encode, so its numbers are cleaner evidence than any YouTube/IG ref. Content: the flame-emote lobby video. **ref8** — Instagram reel `DdZJnj8vCwr` by editor "Xriner": 1080×1350 canvas (letterboxed 1080-wide content), VP9 4.19 Mbps, 14.1 s. It is a **before/after CC demo of the same lobby scene**: "WITHOUT CC" (~0–5.5 s) → "WITH CC" (~6.5–14 s). That makes ref8 uniquely valuable — its WITHOUT→WITH delta is the target transform itself, measured on identical content.

## Measurements (same methods as refs 1–7; frames sampled across each clip)

| Metric | His (v4 + Topaz) | ref8 WITH CC (target) | ref8 WITHOUT (source) |
|---|---|---|---|
| Saturation mean / median / p90 | 0.641 / 0.657 / 0.916 | 0.613 / 0.643 / 0.967 | 0.367 / 0.344 / 0.696 |
| Luma p10 / p50 / p90 | 27 / 74 / 199 | 37 / 98 / 178 | 37 / 88 / 160 |
| Clipping, any channel ≥254 | **9.01%** | 6.40% | 0.92% |
| — of which R / G / B | **8.76** / 0.16 / 0.37 | 2.56 / 0.10 / 3.94 | 0.65 / 0.01 / 0.29 |
| Crushed blacks (luma ≤2) | 0.02% | 0.09% | 0.01% |
| Shadow tint (darkest decile RGB) | 33/12/31 (magenta) | 22/25/46 (blue) | 27/27/33 (neutral) |
| Highlight tint (brightest decile RGB) | 247/223/142 (hot yellow) | 215/218/201 (neutral) | 195/195/185 |
| Flat-area σ (native res) | 1.15 @2880w | 17.08 @1080w (IG encode) | 9.52 |
| Sharpening halo overshoot | 3.7–4.9% @1080w matched | **11.7%** | 0.7% |
| Laplacian p99 / median (native) | 74–83 / 1.0 | 91–100 / 6.0 | 50 / 2–3 |
| Glow falloff (half-dist, % of width) | 1.11% | 0.83% | 0.56% |

The target transform (ref8 WITHOUT → WITH, same scene): sat mean **+0.246** (0.367→0.613), p90 → 0.967; luma p50 +10 with **p10 unchanged** (shadows held, not crushed); shadows pushed **blue** (B 33→46, R 27→22); halo overshoot 0.7% → **11.7%** (very hard sharpening); σ rises (sharpening crunch — little or no Topaz-style smoothing in Xriner's chain).

## Diagnosis — his result vs the target

1. **Saturation level is right; its structure is wrong (the one real defect).** His mean (0.641) actually exceeds the target (0.613), but **8.76% of all pixels have the red channel railed at 254** — in the flame frames the FX subject itself flattens into a textureless red sheet (confirmed on a 100% crop: the flame background is one flat red wash; in ref8 the pet flame keeps individual tongues and structure). Cause: v4's flat **Saturation +15** multiplier adds the most exactly where pixels are already saturated; once railed in AE, Topaz cannot un-clip it (his post-Topaz file proves the clip survives). The target reaches the same mean saturation while its clipping lands on blue scenery (B 3.94%), not on the subject.
2. **Sharpening: family-normal, but ~2.8× softer than this target.** At matched 1080 width his delivered overshoot is 3.7–4.9% — the refs 1–7 family norm (~5%). ref8's 11.7% is exceptional even for this scene (plus σ-17 crunch and laplacian median 6.0 vs his 1.4 at matched width). Part of that gap is Xriner likely running little/no Topaz; with Arjun's Topaz step mandated, the CC must pre-compensate in AE — moderately, since halos fed to Topaz get synthesised into worms if pushed to extremes.
3. **Contrast, midtones, shadow hue, highlight warmth — scene, not grade (acquitted).** His lobby is a dark violet-lit scene with a flame emote; ref8's is a bright blue lab. His darker p50 (74 vs 98), magenta shadows (his scene has almost no green light to begin with) and hot-yellow highlights (his brightest decile IS flame) are what the target's own transform (p50 +10, p10 held) produces on such a scene. No curve or tint change is justified by this evidence.
4. **Glow — comparable** (falloff 1.11 vs 0.83 % of width; his slightly wider if anything). Unchanged.
5. **Motion blur — not judgeable from these two clips.** Both are locked-camera lobby showcases (his motion peaks are emote bursts, ref8's peak is the WITH/WITHOUT transition); no camera-pan evidence exists in either. RSMB values carried from the refs 1–7 verdicts.

## What v5 changes vs v4 — and why

1. **Vibrance: Saturation +15 → 0, Vibrance +30 → +40.** Removing the flat multiplier is the direct fix for the red-railing (it stops adding saturation to already-saturated FX); the +10 Vibrance compensates the mean in weak/mid colours, which is where Vibrance acts and where the target's high sat floor (median 0.643) lives. Expected post-Topaz: sat mean ≈0.60–0.62 with the R-clip cut hard. Both storage copies patched and re-read (pard @block+376/+580, cdat @block+1452/+1762 → 40.0/40.0 and 0.0/0.0).
2. **S_Sharpen Amp 2.5 → 3.0.** Pre-compensation for Topaz smoothing, aimed at delivered overshoot ~6–8% (between the family norm and this target). The stream slot (@block+15580) was located by diffing FF_CC's block against Pro_CC/Studio_CC's same-size block (0.65 at the identical slot) and cross-proven on 10 donor variants — every slot (Amp/Edge/Size/Tiny/Small/Med/Large) reads a plausible value in every preset. Honest note: 3.0 exceeds the donor library's own maximum Amp (2.5, FF_CC/Best_of_Era) — a deliberate, moderate step; Edge 0.09, Size 3.4 and scales 2.3/2.5/1.4/2.1 keep the family fingerprint.
3. **BCC Unsharp Mask Amount 3.0 → 4.5** (Radius stays 12). The wide-radius clarity layer is the detail that survives Topaz best and reads as the target's etched HDR feel. Slot (@block+23720) proven by Free_Fire_GFX_CC, which carries 6.0 at the identical slot — 4.5 sits between the family standard (3.0) and the library's own aggressive variant (6.0).
4. **Not changed:** MB LookSuite3 (diagnosis 3), S_Glow 0.5/0.5/96 (diagnosis 4), RSMB Main_BG 0.75 / FG1 0.5 / Sensitivity 80 (diagnosis 5). Stack order and count identical to v4.

## v5 stack (in order)

1. **MB LookSuite3** (from FF_CC, as-is, Strength 100) — colour pipeline
2. **Vibrance** (from Creator_CC, patched) — Vibrance **+40**, Saturation **0** — CHANGED
3. **S_Sharpen** (from FF_CC, patched) — Amp **3.0**, Edge 0.09, Size 3.4, scales 2.3 / 2.5 / 1.4 / 2.1 — Amp CHANGED
4. **BCC Unsharp Mask** (from Pro_CC, patched) — Radius 12, Amount **4.5** — CHANGED
5. **S_Glow** (from FF_CC, as-is) — Brightness 0.5, Threshold 0.5, Width 96, R/G/B 1.0 / 1.2 / 1.4
6. **RS Motion Blur Pro** (from RMBS_Grade, as in v4) — Main_BG Blur 0.75, FG1 Blur 0.5, Sensitivity 80 / 80

Assembly: v4 chassis (field-proven in AE) with value patches only — **exactly 8 bytes differ from v4**, all at the four patch sites; Looks / S_Glow / RSMB blocks byte-identical to v4; every tdsp tdix re-verified as the strict 0,1,2,3,4,5 sequence (+ sentinel); RIFF tree ends at 206,550 with the trailing 3,783 B XMP identical to v4. Every value above was re-read from the finished file. File: **210,333 B, md5 `cf0b2c992d60ef24574d17b168d6c8dd`**. Caveats: no After Effects on this machine — the first true apply-test is Arjun's (v4 remains the proven fallback); ref8 is an Instagram re-encode, so its σ/halo figures carry codec noise (direction reliable, exact values ±); the two clips show different scenes, so scene-driven rows were identified as such instead of chased.
