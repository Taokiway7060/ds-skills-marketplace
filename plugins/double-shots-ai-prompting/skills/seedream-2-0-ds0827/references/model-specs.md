# Seedream 5.0 — specifications, verified 2026-08-27

Figures differ wildly between resellers, and **several widely-circulated Pro numbers are actually
Seedream 4.x / 5.0-Lite numbers copy-pasted onto Pro.** Trust the provider dashboard over any
published table, including this one.

---

## 1. Lineup

| | **5.0 Pro** | 5.0 Lite | 4.5 | 4.0 |
|---|---|---|---|---|
| Model ID | **`dola-seedream-5-0-pro-260628`** | `seedream-5-0-260128` | `seedream-4-5-251128` | `seedream-4-0-250828` |
| Released | 2026-07-08 | 2026-02-13 | 2025-12 | 2025-09 |
| Text-to-image | ✓ | ✓ | ✓ | ✓ |
| **Text-to-batch-image** | **✗ not supported** | ✓ | ✓ | ✓ |
| Single/multi image-to-image | ✓ | ✓ | ✓ | ✓ |
| **Image(s)-to-batch-images** | **✗ not supported** | ✓ | ✓ | ✓ |
| **Interactive editing** | **✓ Pro only** | ✗ | ✗ | ✗ |
| **Layer decomposition** | **✓ Pro only** | ✗ | ✗ | ✗ |
| **Streaming output** | **✗** | ✓ | ✓ | ✓ |
| **Resolution** | **1K, 1.5K, 2K** | 2K, 3K, 4K | 2K, 4K | 1K, 2K, 4K |
| Output format | png, jpeg | png, jpeg | jpeg | jpeg |
| Prompt-optimise mode | **standard, fast** | standard only | standard only | standard, fast |
| Generation limit | **1 image** (or 1 base + ≤16 layers) | refs + outputs ≤ 15 | — | — |

⚠️ Note the **`dola-` prefix** on Pro. `seedream-5-0-pro` is not a valid model ID; guides telling
you to call it are wrong.

**No Seedream 5.1 or 6.0 exists.** No point release since launch — the live build is still the
launch build.

**Pro is capped below Lite on resolution.** It is the *lowest*-resolution model in the current
lineup. If you need a 4K plate, Pro cannot make one.

---

## 2. Resolution mapping (Pro)

| Ratio | 1K | 1.5K | **2K** |
|---|---|---|---|
| 1:1 | 1024×1024 | 1536×1536 | 2048×2048 |
| 4:3 | 1152×864 | 1792×1344 | 2368×1776 |
| 3:4 | 864×1152 | 1344×1792 | 1776×2368 |
| **16:9** | 1424×800 | 2048×1152 | **2816×1584** |
| 9:16 | 800×1424 | 1152×2048 | 1584×2816 |
| 3:2 | 1248×832 | 1872×1248 | 2496×1664 |
| 2:3 | 832×1248 | 1248×1872 | 1664×2496 |
| **21:9** | 1568×672 | 2352×1008 | **3136×1344** |

- **`16:9 = 2848×1600` is WRONG for Pro** — that is the 4.0 / 4.5 / 5.0-Lite value, which
  resellers repeat.
- **"~2.36 MP standard / ~4.19 MP high" were billing tiers, not resolutions.** Official pixel
  range for an explicit `size`: **921,600 → 4,624,220 (~4.62 MP)**.
- **1.5K costs the same as 1K and looks better.** Make 1.5K your default over 1K, always.
- **`size` has two mutually exclusive methods:** pass a tier (`1K` / `1.5K` / `2K`, default 2K)
  **and** describe the aspect ratio in natural language in the prompt; **or** pass explicit
  `WxH`. Do not use both.

**Aspect ratio: the full documented range is `[1/16, 16]`**, for both input and output — 21:9 is
merely the widest tabulated example. Both constraints must hold at once: total pixels in range
**and** ratio in range. `2048x1024` is valid; `512x512` is invalid (too few pixels).
**Higgsfield exposes only 8 preset ratios** — 1:1, 4:3, 3:4, 16:9, 9:16, 3:2, 2:3, 21:9 — with no
free-form entry.

---

## 3. Reference images

- **Pro: up to 10.** If more are sent, **only the last 10 are used.** Lite / 4.5 / 4.0: up to 14.
- Input constraints: jpeg / png / webp / bmp / tiff / gif / heic / heif · ratio [1/16, 16] ·
  width and height > 14px · **≤30 MB** · total pixels 196 – 36,000,000.
- **Output URLs expire after 24 hours.** Download immediately.

---

## 4. API parameters (BytePlus)

`POST https://ark.ap-southeast.bytepluses.com/api/v3/images/generations`

| Param | Type / default | Pro | Notes |
|---|---|---|---|
| `model` | string, required | ✓ | `dola-seedream-5-0-pro-260628` |
| `prompt` | string | ✓ | **≤300 CN chars / ≤600 EN words** recommended |
| `image` | string \| string[] | ✓ | URL or `data:image/<fmt>;base64,…` (lowercase fmt). ≤10 refs |
| `layer_decomposition` | bool, `false` | **Pro only** | requires exactly 1 `image` |
| `size` | string | ✓ | tier or `WxH` (`auto` for layers) |
| `optimize_prompt_options.mode` | `standard` (default) \| `fast` | ✓ | standard is higher quality, slower |
| `response_format` | `url` (default) \| `b64_json` | ✓ | |
| `output_format` | `jpeg` (default) \| `png` | ✓ | |
| `background` | `opaque` (default) \| `transparent` | ✓ | i2i only, exactly one input image that **already has an alpha channel**; jpeg input errors |
| **`watermark`** | bool, **`true`** | ✓ | ⚠️ **defaults ON** — an "AI-generated" mark bottom-right. Set `false` |
| `sequential_image_generation` | `disabled` | **✗** | Lite / 4.5 / 4.0 only |
| `max_images` | 15, [1,15] | **✗** | refs + outputs ≤ 15 |
| `stream` | bool | **✗** | Lite / 4.5 / 4.0 only |

**Absent everywhere: `negative_prompt`, `seed`, `guidance_scale`, `num_inference_steps`, and any
thinking/reasoning toggle.** Reasoning is intrinsic and always on. The only latency/quality knob
is `optimize_prompt_options.mode`.

Python SDK note: `image`, `watermark` and friends go in `extra_body={}` when using the OpenAI
client shim.

**fal** (`SeedreamV5ProTextToImageInput` / `…EditInput`): `prompt`, `image_urls[]`, `image_size`
(`square_hd | square | portrait_4_3 | portrait_16_9 | landscape_4_3 | landscape_16_9 | auto_1K |
auto_2K` or `{width,height}`, default `auto_2K`), `num_images` (separate generations),
`output_format`, `sync_mode`, `enable_safety_checker`. **No `max_images` on Pro** — confirming no
batch.

**Higgsfield** (`seedream_v5_pro`, live 2026-08-27):
```
resolution:     "1k" | "1.5k" | "2k"   (default "2k")
width, height:  optional, nullable
remove_bg:      bool, default false        ← Higgsfield-only convenience
is_inpaint:     bool, default false        ← routes the request as an edit of the reference(s)
medias role:    "image_references"
aspect_ratios:  1:1, 4:3, 3:4, 16:9, 9:16, 3:2, 2:3, 21:9
```
No layer-decomposition parameter on the model — decomposition lives in Higgsfield's separate
**Layers** product (shipped 2026-08-11). No `<point>` / `<bbox>` parameter either; embed those
tags in the prompt text.

⚠️ Higgsfield marketing claims Pro *"holds up under scrutiny at 4K"*. The same page says "up to
2K output" and the API caps at 2k. **Puffery — ignore it.**

---

## 5. Pricing (USD per output image)

| Model | Input images | Output |
|---|---|---|
| **Pro** | 1st **free**, 2nd+ **$0.003** each | **≤2.61 MP: $0.045** · **>2.61 MP: $0.09** |
| ↳ layer decomposition | same | ≤2.61 MP: **$0.0225/layer** · >2.61 MP: **$0.045/layer** |
| Lite | free | $0.035 |
| 4.5 | free | $0.04 |
| 4.0 | free | $0.03 |

Each decomposed layer bills separately at its own pixel tier. **Content-moderation failures are
not billed.**

**The tier boundary is 2.61 MP** (= 1536² × 1.1025), not the 2.36 MP that fal and Runware quote —
which means a 1.5K 4:3 plate (1792×1344 = 2.41 MP) bills at the **low** tier on BytePlus.

Resellers: **fal** $0.0675 (<1536²) / $0.135 (1536²–2048²) **+$0.0045 per additional input
image** — roughly a 50% premium. **Replicate** $0.045 (1K) / $0.09 (2K) — passes BytePlus pricing
through at cost.

---

## 6. Layer Separation — Pro-exclusive

- `layer_decomposition: boolean` (default `false`). Decomposes **one** input image into **one
  base image + up to 16** alpha-channel PNG layers.
- `image` becomes required and must be **exactly one** image; multiple images error. Input must
  be png/jpeg, ≥512×512.
- Per-layer response: `url`, `z_index` (base = 0, layers ascending), `bounding_box.absolute`
  `[left, top, right, bottom]` in base-image pixels, `bounding_box.normalized` (0–1000),
  `name`, `description`.
- `size` for decomposition accepts `1K/1.5K/2K/auto`, default **`auto`**.
- Layers are **always PNG** regardless of `output_format` (which controls only the base image).
- **No partial success** — if any layer fails, the entire request fails.
- Prompt is **optional**: omit for automatic decomposition, or use natural language, or use
  normalised `<bbox>` tags to target exact regions.
- **IPM accounting:** each request pre-deducts 17 IPM (1 base + 16 layers), refunded down to the
  actual count.
- To re-edit a returned layer and keep transparency: `background: "transparent"` +
  `output_format: "png"`.

Reseller availability: fal ships "Seedream 5.0 Pro Layerize" as a separate endpoint; Higgsfield
ships **Layers** as a standalone product (decomposition + edit-text + remove-background).

---

## 7. Interactive editing — Pro-exclusive, the precision tool

Two forms:

**Free-form marking.** Draw sketches, doodles or circles on the reference image, then describe the
marker position and intent in natural language.

**Coordinate tags.** A normalised **0–999** grid; top-left `0,0`, bottom-right `999,999`.
Conversion: `x = round(x_px / width * 1000)`, **clamped to 999** at the right and bottom edges.

- `<point>x y</point>` — the model determines the affected area
- `<bbox>x1 y1 x2 y2</bbox>` — a precise region

```
Replace the object at <point>520 460</point> in Image 1 with a crown.
Replace the area <bbox>120 180 640 760</bbox> in Image 1 with a garden.
Place the subject from Image 1 <bbox>179 283 796 986</bbox> at the position of Image 2
<bbox>118 331 933 871</bbox>, and replace the object at Image 2 <point>50 50</point> with a crown.
```

This is the sanctioned fix for the documented "edits leaking outside the target" weakness.

---

## 8. Four official capability pillars

1. Dense information visualisation — posters, charts, product boards
2. Interactive precision editing — sketch and annotation driven, bounded revisions
3. Photorealism — lighting, reflection, materials, skin, motion
4. Native multilingual in-image text — CN + EN + 14 more, RTL, locale-appropriate typography

## 9. Stated limitations

ByteDance acknowledges room to improve in **fine-grained text rendering** and **pixel-level edit
consistency**. Pro is arguably a step back from 4.5 on skin smoothing. Production work requires
human review of all text, figures and targeted edits.

## 10. Contested: web retrieval

**No `web_search` parameter exists in the BytePlus API for any Seedream model.** Retrieval is
attributed to **Lite** by multiple sources. Higgsfield's **Pro** product page claims Pro
auto-searches when a prompt touches current events, brands or live data, with nothing to enable —
a single, contradicted source. **There is no user-facing switch on either tier. Do not build a
prompt pattern that depends on retrieval.**
