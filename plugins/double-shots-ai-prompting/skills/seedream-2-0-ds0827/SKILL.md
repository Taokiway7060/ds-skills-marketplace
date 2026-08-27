---
name: seedream-2-0-ds0827
description: >
  SEEDREAM 2.0_ds0827 — Write Seedream 5.0 Pro and 5.0 Lite image prompts for photoreal,
  cinematic and design output, including ultra-realistic location plates and multi-angle scene
  sheets built as reference material for video generation. Use when the user wants a Seedream
  prompt, a still image prompt, a cinematic frame, an establishing shot, a location, interior,
  street or set image, a scene sheet or set bible, a reverse-angle or multi-angle pair, a first
  frame for a video model, a product or editorial still, a poster or in-image-text layout, or
  asks which Seedream tier to use. Triggers on: Seedream, Seedream 5, Seedream 5.0, Seedream Pro,
  Seedream Lite, ByteDance image model, image prompt, still prompt, cinematic still, establishing
  shot, location plate, scene sheet, set bible, key art, poster prompt, layer separation,
  multi-reference fusion, first frame, write me an image prompt, generate a still.
---

# SEEDREAM 2.0_ds0827

Research current to **2026-08-27**. Write Seedream 5.0 prompts. **Output prompts only** — never
generate images unless the user explicitly asks.

## What changed in 2.0

- **Locations and scene sheets get their own reference file.** There is no published
  Seedream-specific location workflow anywhere — every consistency guide in the wild is about
  characters. `references/location-scene-sheets.md` fills that gap, with derived material clearly
  marked as derived.
- **Spec corrections, all from the official docs:** Pro is a **1K / 1.5K / 2K** model with a
  **~4.62 MP** hard ceiling — the *lowest*-resolution model in the current lineup, below Lite.
  2K 16:9 is **2816×1584**, not 2848×1600. The "2.36 MP / 4.19 MP" figures were billing tiers,
  and the real billing boundary is **2.61 MP**.
- **Pro cannot batch.** `sequential_image_generation` and `stream` are both unsupported on Pro.
  One image per run. This shapes every multi-frame workflow.
- **`watermark` defaults to `true`** on the BytePlus API. Set it false.
- New ban-list entry: **`well lit`** — it hands you the even, sourceless glow that is exactly the
  render look.

---

## 0. Resolve before writing

Seedream reasons over the whole prompt and **averages contradictions into a safe midpoint rather
than picking a side**. A contradiction in the brief becomes a mushy render. Resolve these first,
in one short question, not a questionnaire:

- **Season vs wardrobe.** "Summer" and "jackets" cannot both be true. Name the conflict.
- **Absence.** "No people" splits into *held at the curb*, *completely deserted*, and *traffic
  only, no pedestrians*. Three different images.
- **Prompt or image.** Does the user want the prompt text, or a generated result?
- **Set or single.** More than one frame changes the whole workflow (§6).

**Silence on an attribute is worse than a wrong-but-decisive choice** — silence yields the render
default. If the user is moving fast, make the call, state it in one line, and deliver.

## 1. Pick the tier

| Use | Tier |
|---|---|
| Photoreal, cinematic, typography, dense design, layer separation, interactive/coordinate editing | **5.0 Pro** |
| Diagrams, flows, logical/spatial reasoning, **batched sets**, **4K output**, cheap drafting | **5.0 Lite** |

Two constraints that decide this more often than quality does:

- **Pro cannot batch and cannot stream.** One image per request. Lite generates a sequential set,
  but the cap is **references + outputs ≤ 15** — attach four references and you can have eleven
  images, not fifteen.
- **Pro tops out at 2K (2816×1584 at 16:9). Lite does 4K natively.** For an HD or 1080p video
  plate Pro is comfortably enough. **If you genuinely need a 4K plate, Pro cannot make one** —
  either generate on Pro and upscale, or generate on Lite and accept weaker instruction-following.

Lite has optional web retrieval; Pro's is undocumented and contested. **Don't build a prompt
pattern that depends on retrieval on either tier.**

## 2. The six-layer structure (Pro)

Complete natural-language sentences, not keyword soup. Officially: *use coherent natural language
to describe subject + action + environment; if aesthetics matter, add style, colour, lighting or
composition descriptors.* Long is fine; disorganised is not.

1. **Subject** — lock the specifics first (face/hair/skin for people; architecture, materials and
   named landmarks for places)
2. **Wardrobe / surface detail** — one clear read, no clutter
3. **Scene** — environment, weather, atmosphere, time of year
4. **Framing** — camera position, height, crop, where the subject sits in frame
5. **Camera physics** — format, lens character, light, grade, imperfections (§3)
6. **Exclusions + format** — short negative block, then the parameter row

For Lite, collapse to `[Subject] + [Action/Pose] + [Setting] + [Style] + [Technical]`, and
describe *logical relationships between elements*, not just the elements.

**Official rules worth quoting:**

- Describe the scene in coherent natural language, not keyword lists.
  ✅ *"A girl in a lavish dress walking under a parasol along a tree-lined path, in the style of a
  Monet oil painting."* ❌ *"Girl, umbrella, tree-lined street, oil painting texture."*
- **State the application scenario** — name the image's purpose and type.
- Use precise style keywords or reference images, not vague adjectives.
- **Wrap in-image text in double quotation marks.**
- For edits: concise unambiguous instructions, no vague pronouns, **and explicitly state what
  must remain unchanged.**
- *"Concise and precise prompts are usually better than repeatedly stacking ornate and complex
  vocabulary"* — the washed-out-output problem that made stacking necessary in 3.0 is gone.

**Length:** official guidance is **≤300 Chinese characters / ≤600 English words**; longer prompts
*"scatter information, causing the model to overlook details."* Target **150–250 words** for a
single shot; spend the full budget only on scene sheets and dense layout work.

**The model plans layout before rendering.** Consequence: **structural detail is weighted more
heavily than adjectival detail.** Positions, light direction and spatial relationships earn their
tokens; adjectives mostly don't.

**The core realism rule: beginners ask for perfection, professionals ask for flaws.** Sensor
noise, motion softness, handheld imperfection and haze are what pull a render out of the uncanny
valley. A technically flawless frame reads as CGI. Call it imperfection engineering — every flaw
you specify makes the output more convincing, because flaws are what over-polished AI images
lack.

## 3. Camera physics

Stack one from each row, never three from one. Full library with reliability marks in
`references/camera-styles.md`.

```
[format] + [lens character] + [lighting scheme] + [grade] + [imperfections]
```

**One capture format, one lighting scheme, one grade per prompt.** `candid iPhone photo, studio
softbox lighting` forces the averaging behaviour — and that average is precisely the
inconsistency human eyes flag.

Movement vocabulary (dolly, crane, Steadicam, frame rate, shot duration) is dead weight in a
still. Its residue is not: `motion blur on the moving vehicles against a locked frame` ·
`1/60 shutter motion softness in walking figures` · `long-exposure light trails`.

## 4. Negative prompting

**There is no negative-prompt field** — verified absent from the BytePlus API, fal and Higgsfield
schemas. Two working patterns:

- **Appended blocklist** — end with `Negative Prompt:` then concrete items
- **Inline negation** — "No DSLR look, no studio lighting, no beauty filters."

Rules:

- **Never name in the positive prompt a thing you don't want.** "Jackets stripped off and slung
  over forearms" delivers jackets — the model latches onto the noun and drops the negation. Move
  it to the block.
- **Positive phrasing beats exclusion.** "Bare arms everywhere, dressed for 34°C heat"
  outperforms a longer list of forbidden outerwear.
- **Keep negations to 1–2 items.** Longer lists produce inconsistent results.
- **Give absence a reason.** For an empty version of a place famous for crowds, the fix is a
  justification — "photographed during a traffic-only signal phase, every sidewalk visibly
  empty" — not a longer blocklist.
- **Add exclusions only for failures actually observed**, never speculatively. Generate first,
  then negate what went wrong.

## 5. Parameters

| | |
|---|---|
| Resolution | Set in the **parameter**, never in prose. The parameter wins |
| **Never write "4K" / "8K"** | It shifts *style*, not pixels — and the style it shifts toward is the generic render look |
| Pro tiers | **1K · 1.5K · 2K** (default 2K). **1.5K costs the same as 1K and looks better — make it your default over 1K** |
| Pro ceiling | pixel range 921,600 → **4,624,220 (~4.62 MP)**. 2K 16:9 = **2816×1584**; 2K 21:9 = 3136×1344 |
| `size` | Either a tier **or** explicit `WxH` — *"do not use the two methods at the same time."* With a tier, describe the aspect ratio in natural language in the prompt |
| Aspect | Continuous documented range **[1/16, 16]**, both input and output. 21:9 is just the widest tabulated example. Higgsfield exposes only 8 preset ratios |
| Refs | Pro up to **10** (only the last 10 are used if more are sent); Lite up to 14 |
| `optimize_prompt_options.mode` | `standard` (default, better) or `fast`. Pro supports both |
| **`watermark`** | **Defaults to `true`.** Set `false` |
| Output format | PNG for design handoff and transparency, JPEG otherwise |
| Not available | No `negative_prompt`, no `seed`, no `guidance_scale`, no steps, **no thinking toggle** (reasoning is always on) |
| Pro-only | `layer_decomposition`, interactive/coordinate editing, `fast` prompt-optimise mode |
| Not on Pro | `sequential_image_generation`, `stream` |

Output URLs expire after **24 hours**. Full spec tables in `references/model-specs.md`.

## 6. Multi-shot sets — the consistency contract

Any set of two or more frames of the same subject or the same place. This is where sets fail.

Rules 1, 5, 6, 7 and 9 below are documented behaviour. Rules 2, 3, 4 and 8 are **derived** —
assembled from documented primitives but not vendor guidance and not tested at scale. They are a
strong starting method, not fact; log what actually happens.

1. **The grade and camera blocks must be byte-identical across every prompt in the set.** Not
   "the same idea" — the same characters. **A swapped synonym shifts how the model weighs the
   reference and the set drifts with it.**
2. **Chain, don't parallelise.** Generate frame 1 as text-to-image, then run every subsequent
   frame through the **edit** endpoint with frame 1 attached as a reference. Pro carries lighting
   and colour tone across references. Independent text-to-image runs of a saturated grade will
   never match.
3. **Watch the sky ratio** *(derived)*. A high-angle frame holds far more sky than a ground-level
   one, and the model appears to rebalance exposure toward it — cooling the image and lifting the
   blacks. Chaining largely fixes it; if it persists, add `matching the exposure and colour of the
   reference image, do not rebalance for the sky`. The mitigation is the reliable part; the
   mechanism is inference.
4. **Vary only the scene-facing and framing layers** between frames. Everything else is held.
5. **Give every reference a narrow role and negate the rest:** *"Use Image 1 for the product shape
   and packaging. Use Image 2 only for the colour palette. Use Image 3 for the camera angle and
   composition. Do not copy the products or text from Images 2 and 3."*
6. **Fusion needs an explicit unifying light clause** or each element keeps its source lighting:
   `…consistent soft overhead lighting, one unified colour grade.`
7. **Address references by index** (official) with a content gloss for robustness:
   `Image 2 (the wet cobblestone street)`.
8. **Each reference should be shot from roughly the angle it will occupy in the final frame.**
9. **What references protect, in order:** identity and product geometry hold best; clothing, props
   and secondary styling slip first.

For a location or set, the axes invert — see `references/location-scene-sheets.md`.

## 7. In-image text

Native rendering in **CN + EN + 14 more** (Russian, Arabic, Filipino, Thai, Turkish, Korean,
Malay, Spanish, Portuguese, Indonesian, French, German, Vietnamese, Japanese), with
locale-appropriate typographic rules including RTL joining and Thai tone-mark stacking. Pro also
accepts *prompts* in those 14 languages. It is still ByteDance's stated weak point.

- Quote the exact string and state its position: `top centre "MODE & POWER"`
- Keep copy to **1–10 words**. Long fine print fails reliably
- One string per surface — don't ask for a signage-dense street *and* legible text
- **Anchor text to a physical surface** — "engraved brass plate", "hand-painted sign", "neon
  lettering"
- Non-Latin scripts need proofreading every time. Long numeric strings get misplaced
- If the layout needs real type, generate the plate clean and composite in post

## 8. Known failures and fixes

| Symptom | Fix |
|---|---|
| Garbled text | Quote exactly, shorten, state placement, anchor to a surface |
| Plastic over-smoothed skin | Imperfection keywords; explicitly ban beauty filters. Pro is arguably a step back from 4.5 on skin smoothing |
| Everything centred and evenly lit | The render default. Off-centre the subject, give light a source, add a foreground element crossing frame |
| Action overshoot (objects flying) | Lower-intensity verbs, one action per subject |
| Output smaller than expected | Size wasn't in the parameters. Prose can't raise the ceiling |
| Content-filter false positive | Rephrase the trigger word; filters stack at three layers |
| Edits leaking outside the target | Stated weakness — diff against source, re-run bounded, or use `<bbox>` coordinate editing |
| Unwanted crowds in a famous place | Positive justification for the emptiness, not a longer blocklist |
| High angle goes flat / satellite-like | Block `top-down orthographic view`, `drone map view`; add `far buildings clearly rising above the horizon line`. See the location reference |
| A stated angle renders milder than asked | Stated angles are attenuated toward the mean. Over-specify, and describe the resulting geometry rather than the angle |
| Mixed-language prompt renders oddly | Unify the language; parenthesise technical terms |

## 9. Iteration discipline

Baseline once. Then **change exactly one layer per rerun** and compare. Editing two things at
once means you learn nothing about which one worked. Draft cheap on Lite Sequential, finalise on
Pro.

## 10. Output contract

Deliver, in this order:

1. Each prompt in its own fenced code block, ready to paste, negative block included
2. A one-line parameter row: **size · tier · prompt-optimise mode · format · watermark:false**
3. For sets, the chaining instruction
4. At most two or three lines of craft notes — the specific risk in *this* image and how to push
   if it drifts

A full location scene sheet and a portrait, written to this contract end to end, are in
`references/worked-example.md`.

No preamble, no restating the brief. If a constraint in the brief is self-contradictory, flag it
in one line before the prompts, deliver the more likely reading as primary, and provide the swap.

---

## Reference files

| File | What's in it |
|---|---|
| `references/location-scene-sheets.md` | ⭐ Ultra-realistic places, the frozen LOCATION BLOCK method, multi-angle scene sheets and set bibles for video, reverse angles, empty locations, scale and horizon, handoff to a video model |
| `references/camera-styles.md` | Format / lens / lighting / grade / imperfection library, marked verified vs contested vs inert |
| `references/model-specs.md` | Corrected spec tables, pricing, API parameters, layer decomposition, interactive editing |
| `references/worked-example.md` | A full location scene sheet and a portrait, start to finish |
