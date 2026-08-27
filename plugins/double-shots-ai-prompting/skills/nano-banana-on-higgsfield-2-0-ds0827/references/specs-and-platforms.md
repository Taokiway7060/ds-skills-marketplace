# Nano Banana specs and platforms — verified 2026-08-27

Google's own docs contradict Google's own marketing in several places. Where they disagree, the
**API docs table wins**; marketing counts are noted so you recognise them in the wild.

---

## 1. The family — four models, all GA

| Model | ID | Status |
|---|---|---|
| **Nano Banana Pro** | `gemini-3-pro-image` | GA 2026-05-28 |
| **Nano Banana 2** | `gemini-3.1-flash-image` | GA 2026-05-28 |
| Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | GA 2026-06-30 |
| Nano Banana (legacy) | `gemini-2.5-flash-image` | GA — Google strongly recommends migrating off |

**No image-model release since 2026-06-30. There is no Nano Banana 3.** Anything claiming one is
rumour.

**Nano Banana 2 Lite is not for character work** — explicitly *"not optimised for multiple
reference inputs or multi-turn sequential editing"*. 1K only.

---

## 2. Reference budget

> Gemini 3 image models let you mix up to **14 reference images**.

| | High-fidelity objects | Characters | Style refs |
|---|---|---|---|
| **Pro** | up to **6** | up to **5** | up to **3** |
| **NB2** | up to **10** | up to **4** | — |
| NB2 Lite | up to 14 | — | — |

⚠️ Contradictions in the wild: the same Google page's Limitations section says Pro supports **5**
high-fidelity images; DeepMind's product page says "five characters and fourteen objects";
Google's NB2 launch post claims 5 characters / 14 objects against the docs' 4/10. **Marketing
counts ≠ API counts.** Use the table above, and remember the *useful* cap is 3–6 anyway —
fidelity drops past 6 as the model averages conflicting details.

---

## 3. Hard specs

**Nano Banana Pro**
- Context window **65,536** in / **32,768** out
- Max **14 images** per prompt; 7 MB inline / 30 MB from cloud storage; 500 MB total input
- **560 input tokens per input image**; output 1120 tokens at 1K and 2K, 2000 at 4K
- Resolutions **1K, 2K, 4K** (4K still labelled Preview on a GA endpoint)
- Aspect ratios: 1:1, 3:2, 2:3, 3:4, 4:3, 4:5, 5:4, 1:4, 4:1, 1:8, 8:1, 9:16, 16:9, 21:9, 9:21
- MIME in: png, jpeg, webp, heic, heif · knowledge cutoff Jan 2025
- Thinking ✅ (cannot be disabled) · system instructions ✅ · Google Search grounding ✅ ·
  **C2PA content credentials ✅** · structured output ❌ · function calling ❌
- Retirement no earlier than 2027-05-28

**Nano Banana 2**
- Context **131,072** in / 32,768 out · 14 images per prompt
- Resolutions **512px, 1K, 2K, 4K** (Preview) · same 15 aspect ratios · **C2PA content
  credentials ✅**
- **1120 input tokens per image**; output 747 / 1120 / 1680 / 2520 at 0.5K / 1K / 2K / 4K
- **Video-to-image is exclusive to NB2** — 10 video files or one YouTube URL, ~25 min
- ⚠️ Grounding is listed **Not supported** on the Vertex model page while the Gemini API docs
  list web + image search. Surface-dependent — verify on the surface you're actually using.

**Thinking mode.** Enabled by default and **cannot be disabled** on Pro or NB2. The model
generates up to two interim images to test composition and logic; the last interim image is the
final render. Thinking tokens are billed. `thinking_level: minimal | high` exists on the API but
is not exposed on Higgsfield for Pro or NB2 — only on Lite.

---

## 4. Parameters that no longer exist, or never did

- **No negative-prompt field.** `image_config` whitelists only `aspectRatio` and `imageSize`;
  the post-May-2026 `response_format` object carries only `type / aspect_ratio / image_size /
  mime_type`. Sending `negativePrompt` errors out. **Imagen 4 — the last Google image endpoint
  with a real `negative_prompt` — shut down 2026-08-17.**
- **No seed.** Anywhere. Guides recommending "seed locking" are inventing it.
- **`temperature` / `top_p` / `top_k` deprecated 2026-07-21.** Vertex image pages still list
  temperature 0–2 default 1.0 — vestigial, ignore it.
- **Interactions API migration (May 2026):** image params moved from
  `generation_config.image_config {aspectRatio, imageSize}` to
  `response_format {type, aspect_ratio, image_size, mime_type}`. Guides written before June 2026
  use the old shape.

**Aspect ratio behaviour.** Unset, the model matches the output size to the input image, or
generates 1:1. Set `response_format.aspect_ratio` + `image_size`. Google's own examples *also*
append "Aspect ratio 16:9." to the prompt string — belt-and-braces is sanctioned and harmless.

---

## 5. Pricing

| Model | Input | Output | Effective per image |
|---|---|---|---|
| Pro | $2.00/1M | $120/1M | ≈**$0.134** at 1K–2K, ≈**$0.24** at 4K |
| NB2 | $0.50/1M | $60/1M | ≈$0.045 / $0.067 / $0.101 / $0.151 at 0.5K/1K/2K/4K |
| NB2 Lite | — | — | ≈$0.034 at 1K |

Batch mode halves it. **4K costs ~1.8× and buys little on a multi-panel layout where each figure
is small** — and small faces are a named weakness. Reserve 4K for a hero panel.

---

## 6. Higgsfield — live model catalogue, 2026-08-27

| Model | Params | Media roles | Aspect ratios |
|---|---|---|---|
| `nano_banana_pro` | `resolution` 1k / 2k / **4k**, default **2k** | `image_references` | 10 (no `auto`, no ultra-wide) |
| `nano_banana_2` | `resolution` 1k / 2k / 4k default 1k, **`is_inpaint`** | `image_references`, **`mask`** | 11 incl. `auto` |
| `nano_banana_2_lite` | `resolution` 1k, **`thinking` MINIMAL/HIGH**, `is_inpaint` | `image_references`, `mask` | 11 incl. `auto` |
| `nano_banana_2_shots` | undocumented, labelled "Nano Banana Pro" | `image_references` | 11 incl. `auto` |

**Practical consequences on Higgsfield:** no negative field, **no thinking-level control on Pro
or NB2** (only Lite), no search-grounding toggle, no seed, **no mask on Pro**. Relight, colour
grade and camera angle are 100% prompt text — there is no studio parameter for any of them.

Pro on Higgsfield exposes **no `auto` ratio and none of the ultra-wide ratios** the API supports.
That is a Higgsfield restriction, not a model one.

Separate Higgsfield tools cover reframe, outpaint, background removal, and Topaz upscale — the
upscaler's `face_enhancement` plus creativity/strength controls are the one non-prompt lever on
faces in the stack.

---

## 7. Google's stated limitations — worth quoting to a client

- Best performance in English plus 14 named locales.
- **"The model won't always follow the exact number of image outputs that the user explicitly
  asks for."** Directly relevant: asking for "8 panels" is not guaranteed.
- Text: generate the wording in conversation first, then request the image.
- NB2 search grounding **does not support real-world images of people from web search**.
- **All generated images include a SynthID watermark.** No opt-out.
- DeepMind's product page adds: struggles with **small faces**, spelling, fine details, complex
  edits, and *"character consistency remains imperfect."*
- The model card adds *"occasional confusion around spatial localisation"* — the mechanism behind
  panel bleed on multi-panel sheets.

---

## 8. Refusals

No explicit public policy statement for photoreal identifiable individuals; the model card lists
CSAM and standard harm categories. Observed API block reasons: `SAFETY`, `OTHER`,
`PROHIBITED_CONTENT`, `IMAGE_SAFETY`, with false positives reported on clothing descriptions,
realistic portrait edits and reference-image modification. `BLOCK_NONE` affects only four
prompt-side categories and cannot override core protections. Consumer Gemini Apps is more
permissive than the API for people edits.

**Assume real-person likeness is the highest-refusal-risk axis and design characters as
original.** If a user names a celebrity, use it as a loose vibe and build a distinct original
face.
