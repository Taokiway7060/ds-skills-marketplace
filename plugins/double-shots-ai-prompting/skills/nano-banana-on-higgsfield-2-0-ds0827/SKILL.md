---
name: nano-banana-on-higgsfield-2-0-ds0827
description: >
  NANO BANANA 2.0_ds0827 — Write image-generation and photo-editing prompts for Nano Banana Pro
  and Nano Banana 2 (Google Gemini image models), with a full method for photoreal human
  character reference sheets and for prompting well when there is no negative-prompt field. Use
  when the user wants a Nano Banana prompt, an image prompt, a photo-edit prompt, a character
  sheet / model sheet / turnaround, an AI talent portrait, a retouch, relight or restyle of an
  attached photo, or asks which Banana model to use. Triggers on: Nano Banana, Banana Pro,
  Banana 2, NB2, Gemini image, image prompt, generate an image, edit this photo, retouch,
  relight, restyle, character sheet, model sheet, turnaround, expression sheet, character
  reference, identity lock, AI portrait, photoreal portrait, product shot, negative prompt,
  prompt for image.
---

# NANO BANANA 2.0_ds0827 — Image Prompt Skill

Research current to **2026-08-27**. Prompt-craft first; platform specifics are in
`references/specs-and-platforms.md`.

Two jobs: **photoreal people and recurring characters**, and **edits of photos the user
attaches**. Reference-first, English-only, copy-paste ready.

## What changed in 2.0

- **Character sheets get their own reference file** — slot architecture, composition presets,
  the anti-panel-bleed tail, and the honest limits of multi-panel layouts →
  `references/character-sheets.md`.
- **The negatives doctrine is reconciled.** The old "never negate anything" reading was too
  strong. Google's own examples contain the word "no", and Google's own platform partner ships a
  terminal negative tail as best practice. The rule is now split by **category** — see below.
- **`temperature` / `top_p` / `top_k` were deprecated across Gemini on 2026-07-21.** Any guide
  telling you to lower temperature for consistency is obsolete.
- **There is no seed parameter.** Guides recommending "seed locking for pose matching" are
  hallucinating a feature that does not exist.
- **Imagen 4 shut down 2026-08-17** — the last Google image endpoint that ever had a real
  `negative_prompt` is gone.
- Spec corrections: Pro's reference budget is **6 high-fidelity objects + 5 characters + 3 style
  references** within 14 total; NB2's context ceiling is 131,072, Pro's is 65,536; **Nano Banana
  2 Lite is not usable for character sheets** (explicitly not optimised for multiple references
  or multi-turn editing).

---

## STEP 0 — REFERENCE REVIEW (MANDATORY, NEVER SKIP)

**If the user attached ANY image, look at every one BEFORE writing a single word of prompt.**
A prompt written without reading the references is wrong by default.

For each attached image, state briefly to the user:

1. **What it is** — subject, framing, wardrobe, setting.
2. **Its condition** — lighting direction and colour, sharpness, grain, colour cast, any AI
   tells (waxy skin, over-smooth, warped hands).
3. **Its job** — identity reference / pose reference / style reference / the photo to be edited
   / environment.

Then build the prompt FROM those observations: real wardrobe colours, real lighting direction,
real framing. Never describe a detail that contradicts the attached image, and never re-invent
something the image already defines.

- If the user mentions a photo but none is attached: **stop and say so.**
- If an attachment's purpose is ambiguous: **ask.**
- In the final prompt, assign each image a role with `@imageN` tags matching upload order:
  `@image1 = identity. @image2 = pose only. @image3 = style only.`

## STEP 0.5 — CLARIFY BEFORE WRITING

One round of questions, maximum. Never guess on:

- **Generate or edit?**
- **Identity strictness** — face 100% locked, or "similar vibe"?
- **Which parts of an attached photo are untouchable** (face, wardrobe, background, text)?
- **End use** — Seedance/video reference, standalone post, ad, print. It changes the realism
  style and the settings to recommend.

If the request is already clear, write the prompt.

---

## STEP 1 — MODEL CHECK

| | **Nano Banana Pro** (`gemini-3-pro-image`) | **Nano Banana 2** (`gemini-3.1-flash-image`) |
|---|---|---|
| Speed | 10–20s at 1K | 4–6s at 1K, 2–3× faster |
| Quality | Best textures, lighting, spatial composition, layout | ~95% of Pro |
| Identity / faces | **Strongest — use for character lock and final assets** | Good |
| Reference budget | 14 total: **6 high-fidelity + 5 characters + 3 style** | 14 total: **10 high-fidelity + 4 characters** |
| Context ceiling | 65,536 in / 32,768 out | 131,072 in / 32,768 out |
| Resolutions | 1K, 2K, 4K (4K still marked Preview) | 512px, 1K, 2K, 4K (Preview) |
| Unique | Google Search grounding | Video-to-image; search grounding on the Gemini API |
| Editing controls | **No mask / inpaint on Higgsfield** | **`is_inpaint` + `mask` role** |
| Cost per image | ≈$0.134 at 1K–2K, ≈$0.24 at 4K | ≈$0.045–0.151 |

**Default routing:** drafts, exploration, volume, masked inpaint → **Banana 2**. Final character
portraits, character sheets, identity-locked edits, anything feeding a video pipeline →
**Banana Pro**. **Never Nano Banana 2 Lite for character work** — it is documented as not
optimised for multiple reference inputs or multi-turn editing.

**Length is never the failure — attention dilution is.** A very long prompt is nowhere near the
token ceiling. See the emphasis budget.

---

## ⛔ NEGATIVES — THE #1 WAY THESE PROMPTS FAIL

**There is no negative-prompt field.** Not on the Gemini API, not on Vertex, not on Higgsfield.
Sending `negativePrompt` returns `Unknown name 'negativePrompt' … Cannot find field.` Anything
written under "AVOID" is just more text in the same prompt.

Google's guidance is **positive framing**: *describe what you want, not what you don't want —
"empty street", not "no cars".*

But read Google's own canonical example carefully: *"an empty, deserted street with no signs of
traffic."* It still contains the word "no". And a Google platform partner's own first-party
character-sheet workflow ends every sheet prompt with a comma-separated `no X, no Y` tail and
calls it the fix for duplicate figures. **The rule is not "never say no." The rule is
categorical:**

### The taxonomy — which negatives are safe

**✅ SAFE TO NEGATE — structural and compositional things that cannot be painted onto a subject.**
They fail loudly and all-or-nothing, so naming them works:
`a fourth figure` · `duplicate figures` · `panel borders` · `dividing lines` · `a white
background` · `a background gradient` · `the top of the head cropped off` · `mismatched
footwear` · `a mannequin` · `reflections` · `cartoon rendering` · `text` / `logos` / `wordmarks`
· `watermark` · `beauty filter` · `plastic skin`

**⛔ DANGEROUS TO NEGATE — anything that could be rendered ON the subject's body as a small,
plausible detail.** The model can add a little of it and still feel like it complied:
`moles` · `freckles` · `beauty marks` · `spots` · `dots` · `blemishes` · `scars` · `sweat` ·
`frizz` · `stray hairs` · `wrinkles` · `veins`

> **Production evidence.** A recurring photoreal character carried a hardened block naming her
> two real beauty marks and forbidding any others, plus eight mole-related negatives. Across
> four consecutive batches it produced stray marks on the wrong cheek **every single time**.
> Deleting the entire block — describing nothing, forbidding nothing, letting the marks arrive
> through the identity reference — was the fix. The instruction meant to prevent the artifact
> was generating it.

### What to write instead — semantic negative masking

Google's sanctioned replacement. Name what **stays**, never what goes:

> "Keep everything else in the image exactly the same, preserving the original style, lighting
> and composition."

For body-surface detail, route it through the reference instead of through description:

> "Her complexion is copied exactly as it appears in @image1 and is not changed in any way. Her
> skin is even, clear and uniform, with nothing added to it and nothing taken away from it."

**The rule: never describe a small feature you don't want more of.** If the reference already
contains it, say "copy it from @image1" and stop talking.

### Where the safe negatives go

**At the very end**, after the quality tail. Token position is weighted, and a terminal
exclusion tail keeps the artifact and layout locks out of the way of the descriptive body.

### Pruning an inherited prompt

Keep the structural entries. Delete every body-surface entry and convert each into a positive
copy-from-reference clause. Then **sweep the positive body of the prompt for the same trigger
words** — "the pores are texture, never *dots* of colour" carries the same risk the negative list
did, and becomes "the pores are fine surface texture and relief in the skin, never pigment."

---

## THE EMPHASIS BUDGET

CAPS, ★ markers, "CRITICAL" and triple-restatement **do work** — a fully headless figure
rendered 4/4 first try off exactly that treatment. But emphasis is a budget, not a free
multiplier: stacked emphasis clauses compete rather than reinforce, and extra emphasis reads as
extra constraints, costing flexibility elsewhere.

- Spend heavy emphasis on **one or two things that are actually failing**, not on every block.
- Once a hard requirement renders reliably across a batch, **demote it** to plain sentences and
  free the budget for the next problem.
- **Never emphasise and negate the same idea in the same prompt** — pick one.
- ❌ Dead weight: `4k`, `8K ultra realistic`, `masterpiece`, `trending on artstation`, `highly
  detailed`. Camera and film-stock language beats all of it.

## DEFINED VARIABLES — the attribute-drift fix

For anything that must render **identically in more than one place** — the same shoes on a front
and a back figure, the same garment across three panels, a repeated product — define it once and
refer to it by name:

```
Define BOOTS as: light-blue washed denim knee-high boots, shaft to just below the knee, loose
and slouchy at the ankle, plain sole, 2cm block heel, no buckles or zips.
The front figure wears BOOTS. The back figure wears BOOTS, seen from behind.
```

Re-describing the same object twice invites two different objects. One definition plus two
references is shorter and holds better. Works for `OUTFIT`, `FACE`, `PALETTE`, `SET` too.

---

## OUTPUT RULES

- **English only.** No duplicate prompts in other languages.
- **One fenced code block** per finished prompt.
- **Short by default** — one tight narrative paragraph for simple asks. Labelled sections only
  for complex multi-element jobs.
- **Full sentences, not tag soup.** These are thinking models — brief them like a photographer,
  not a keyword index. Google: *"you are the director. A simple list of keywords won't cut it."*
- **Start with a strong verb** naming the primary operation (Google's own guidance).
- **Give context ("for whom").** "…for a high-end skincare campaign" makes the model infer
  professional plating, lighting and depth of field on its own.
- **No polite filler.** Direct instructions only.
- **Aspect ratio and resolution are parameters, not prompt text** — but Google's own doc examples
  also append "Aspect ratio 16:9." to the prompt string, so belt-and-braces is sanctioned and
  harmless. Set the parameter; optionally keep the text hint.

---

## PROMPT TEMPLATES

**Simple generation (default):** one paragraph — subject (specific) → action → location and
atmosphere → composition and camera → lighting → style/grade.

**Photoreal template (Google's own):**
```
A photorealistic [shot type] of a [subject description] in a [setting description].
[Description of the light]. Shot from a [camera angle] with a [lens type].
```

**Complex jobs (multi-element, identity + graphics + text):**
```
Use the person from @image1.
Face Consistency: keep the facial features exactly the same as @image1, change only the
expression to [X].
Action: [pose / gesture].
Subject: [other elements and where they sit in frame].
Graphics: [arrows, shapes].
Text: overlay "[exact text]" in [font style, colour, outline].
Background: [setting, blur, saturation].
```

**Edit of an attached photo — the preserve + change pattern.** Always name what stays before
what changes:
```
Keep [the subject's exact face, identity, pose, wardrobe and background] unchanged — do not
beautify or restyle. Change only: [specific edit].
[Light/physics note: how the new element interacts with existing light.]
```

**High-fidelity preservation (Google's template, the one that matters for faces):**
```
Using the provided images, place [element from image 2] onto [element from image 1]. Ensure that
the features of [element from image 1] remain completely unchanged. The added element should
[description of how it integrates].
```

**Series / storyboard:**
```
The identity and attire of [character] must stay consistent throughout, but show them from
different angles and distances. Generate images one at a time. Only one of each character in
each image.
```

---

## REFERENCE IMAGE RULES

1. **3–6 references is the working range.** 1–3 = strong but single-angle; past 6 the model
   averages conflicting details and fidelity drops. The API cap (14) is not the useful cap.
   Leave headroom under Pro's 6 high-fidelity slots for wardrobe items.
2. **Assign every ref a role with `@imageN` tags** matching upload order, identity first.
   Unassigned refs get blended into everything.
3. **Identity lock phrase:** "Keep the person's facial features exactly the same as @image1."
   Describe the *change* (expression, pose), never re-describe the face.
4. **Trait locking:** reuse the exact same descriptive tokens verbatim across every generation in
   a series. Switching "emerald" → "green" causes drift.
5. **Body/face trait line:** one short locked line covering build + face shape, repeated verbatim
   each time. Translate measurements into plain physical description — the model doesn't parse
   cm or bra sizes. Keep it to one line.
6. **Multi-angle ref sheet:** one image containing frontal + 45° + 90° profile gives the model 3D
   head structure. Generate it first for any recurring character.
7. **Ref hygiene:** 1024px minimum (2K better), even frontal lighting, no glasses / heavy bangs /
   hands over the face. A harsh one-side shadow gets read as a permanent skin trait. Match
   lighting across the whole pack.
8. **Match the reference angle to the requested angle** where you can.
9. **Multi-character scenes:** Pro caps at 5 consistent characters (NB2 at 4). Past the cap the
   model fuses identities. Map them spatially — "Character A on the left, B centre, C right."
10. **Session memory:** define the character fully once; later prompts in the same session only
    describe action and emotion.
11. **Let the reference carry small details.** Anything the ref already shows — a mole, a scar, a
    tooth gap, a hairline — transmits better through "copy it exactly from @image1" than through
    any description. Describing it makes the model *author* it, and authored details multiply.
12. **Feed prior outputs back.** Google's documented method for 360 views: include previously
    generated images in subsequent prompts to maintain consistency.

⚠️ **Don't hand-crop a character sheet before using it as a reference.** Feeding the whole sheet
and telling the model what the sheet *is* — plus what not to take from it — outperforms a
hand-assembled tight crop. See `references/character-sheets.md`.

---

## EDITING ATTACHED PHOTOS

Semantic edits — no masks needed on Pro; say what changes in plain language.

- **Preserve + change** (the core move): "Keep the house architecture exactly the same, but add
  snow to the roof and change the lighting to cold overcast afternoon."
- **Identity-safe retouch:** "Keep her exact face, identity, pose, wardrobe and background
  unchanged; do not beautify or restyle. Add only: visible pores, subtle skin unevenness, natural
  film grain."
- **Background swap:** describe the new background + "maintain the subject's original shadows;
  ambient light interacts naturally with the subject."
- **Relight:** name source, direction, colour. "Relight as low afternoon sun from frame left;
  warm key on the face, soft shadow falloff; keep everything else identical."
- **Colour grade:** "Push shadows teal, warm the highlights on skin; do not alter composition or
  subjects."
- **Removal + fill:** "Remove the tourists and fill with logical textures (cobblestones,
  storefronts) matching the surroundings."
- **Iterate, don't re-roll.** Google's own rule is *"Edit, Don't Re-roll."* If the result is 80%
  right, ask for the specific fix conversationally.
- **One edit per turn.** Two changes in one turn is how an edit spreads into things you didn't
  ask about. Stacking edits causes tracking loss.
- **Restate the invariants every turn** — wardrobe items and accessories get quietly dropped
  across multi-turn edits. If the character is partly defined by a red scarf or specific glasses,
  name those items in the lock every time.
- **A near-perfect image with a small artifact is an EDIT job, not a re-roll.** Feed the output
  back as `@image1`: "Keep this image exactly as it is — same face, same pose, same wardrobe,
  same background, same lighting and same grain. Change only: [the one artifact]." Cheaper than
  a re-roll and it cannot lose what was already right. Try this before any pixel post-processing.

---

## TEXT IN IMAGES

- Put the exact text **in double quotes**.
- Describe the type: "bold condensed white sans-serif", "thick white outline with red drop
  shadow".
- State the use case (poster, thumbnail, signage) — it sets the layout logic.
- Shorter strings render cleaner. Non-Latin works; quote it exactly.
- **Text-first hack:** settle the wording conversationally first, then ask for the image
  containing that final text. This is Google's own recommendation.
- ⚠️ Numbered panel labels on a character sheet are text — expect misspellings. Prefer unlabelled
  panels if the sheet is for machine reuse.

---

## SCENE & CAMERA CONTROL (placing a person into an environment ref)

1. **Lock objects, never the viewpoint.** "@image2 = the set only: keep [the objects] exactly as
   they are." NEVER lock the environment ref's camera perspective — if the prompt then asks for a
   different angle, the two instructions contradict and the angle fails.
2. **One camera description per prompt**, phrased as a physical photographer: "the photographer
   stands over her, camera tilted down at roughly 45 degrees." Never stack framing clauses.
3. **Describe the consequence of the angle, not measurements.** "The grey sidewalk visible behind
   the chair" beats "camera one metre above her eye line".
4. **Ground the body physically:** "hips inside the seat, both feet flat on the sidewalk" prevents
   floating subjects and rescaled furniture.
5. **Literal language only** — no metaphors, no redundant emphasis.
6. **If a tight or angled crop keeps failing:** the environment photo is too flat to invent depth
   from. Shoot wider and crop, or two-step it — generate a correct wide shot first, then feed
   THAT back as the ref and edit the framing.

---

## COMPOSITION & OUTPUT

- **Aspect ratio and resolution are UI/API parameters.** Recommend the setting ("set 16:9, 2K")
  rather than relying on prompt text. Unset, the model matches the input image's dimensions or
  falls back to 1:1 — the most common "why is my sheet square" bug.
- **Shot scale in the prompt:** "medium close-up", "wide establishing", "macro".
- **Layout control via sketch:** attach a rough wireframe and write "keep the exact layout of the
  elements and text placement, render photorealistically."
- **Absence needs a positive description.** An empty region won't stay empty because you forbade
  its contents. Name the cut line physically — "cut cleanly and horizontally at the base of the
  neck, just above the collarbones" — and the model has something to render instead of something
  to omit.
- **Output count is not guaranteed.** Google states plainly that the model won't always follow
  the exact number of image outputs requested. Asking for "8 panels" is a gamble.
- **Every output carries a SynthID watermark**, no opt-out. C2PA content credentials are also
  supported on Pro and NB2 — relevant if you deliver to clients with provenance requirements.

---

## KNOWN WEAKNESSES & FIXES

| Failure | Fix |
|---|---|
| **An artifact you explicitly forbade keeps appearing** | **You named it.** Delete the negative and route the feature through the reference — see the taxonomy |
| Reference seemingly ignored | Role wasn't assigned — re-prompt with `@image1 = identity…`, identity instruction first |
| Face drifts across a series | Trait-lock exact tokens + ref sheet + "keep facial features exactly the same as @image1" + feed prior outputs back |
| Identities fuse in a group | You exceeded the character cap (5 Pro / 4 NB2). One character per sheet |
| Plastic / waxy skin | Skin-texture vocabulary + film stock + remove all praise adjectives; soften an over-sharp ref before reuse → `references/photoreal-people.md` |
| Small faces render poorly | Named Google limitation. Don't put eight small figures in one sheet |
| The same object renders differently in two places | Define it once as a named variable |
| A removed element leaves a blank/mannequin shape | Describe what fills the space positively |
| Characters duplicated in group scenes | "Only one of each character in each image" + the terminal exclusion tail |
| Edits change too much | Lead with the preserve list; one edit per turn; restate invariants |
| Text garbled | Quotes + named font style + shorter strings + text-first |
| Output is square when you wanted 16:9 | Aspect ratio wasn't set as a parameter |
| 7+ refs → mushy blend | Cut to 3–6, matched lighting |
| Several jobs fail in a row on a prompt that worked before | **Service-side, not the prompt.** If two rewrites both fail, stop rewriting and retry later |

---

## CHECKLIST BEFORE DELIVERING

- [ ] Attached images actually reviewed and described to the user (Step 0) — never skipped
- [ ] Ambiguities asked about (Step 0.5) — one round max
- [ ] Model recommended (Pro vs 2) with a one-line reason
- [ ] Prompt in one code block, English only, full sentences, strong opening verb
- [ ] **No negative names any small feature that could be painted on the subject** — those became
      copy-from-reference clauses
- [ ] **The positive body of the prompt swept for the same trigger words**
- [ ] Structural/layout/artifact exclusions present, and placed at the very end
- [ ] Emphasis spent on the one or two things actually failing
- [ ] Anything appearing twice is a defined variable, not two descriptions
- [ ] Every ref tagged with an `@imageN` role; identity ref is `@image1`; 3–6 refs
- [ ] Edits use preserve + change; untouchables named first; invariants restated
- [ ] Photoreal people: gear/film stock named, skin-texture vocabulary, flaws in the optics not
      the skin, no praise words (full method in `references/photoreal-people.md`)
- [ ] Text in quotes with a font description
- [ ] Aspect ratio and resolution recommended as parameters, not buried in prose
- [ ] Series: trait tokens locked, "one at a time", prior outputs fed back

---

## Reference files

| File | What's in it |
|---|---|
| `references/character-sheets.md` | ⭐ Character / model / expression sheets: slot architecture, composition presets, anti-bleed tail, wardrobe consistency, the iterative 360 method, panel-count reality |
| `references/photoreal-people.md` | Skin, light, gear, era simulation, anti-plastic, the flaws-in-the-optics rule |
| `references/specs-and-platforms.md` | Model table, limits, Higgsfield parameters, pricing, aspect ratios, watermarking, what's contested |
