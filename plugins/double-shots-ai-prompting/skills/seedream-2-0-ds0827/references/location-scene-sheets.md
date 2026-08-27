# Ultra-realistic locations and scene sheets for video

Research current to 2026-08-27.

**Read this first.** There is **no published, Seedream-5.0-Pro-specific location or scene-sheet
workflow anywhere.** Every consistency guide in the wild is about characters. The two
location-adjacent pieces that exist both stop short: one offers only *text-based* location
documents; the other reserves reference slots for "Environment/Background" in a video pipeline
but gives no method for producing them.

So this file is in two parts. **§1 is documented.** **§2–§6 are DERIVED** — built from documented
primitives (frozen fixed blocks, seed-image anchoring, narrow reference roles, official
preservation clauses, and one controlled camera-angle test) but not vendor guidance and not
tested at scale. Treat them as a strong starting method, not as fact, and log what actually
happens.

---

## 1. Making a place read as photographed, not rendered

**The load-bearing finding:** left to compose a scene on its own, the model **centres the subject
and lights it evenly — which is exactly what a generic render looks like.** The render look is
the *default*. Every realism technique below is a deliberate departure from centred,
evenly-lit, sourceless symmetry.

### The five levers

**1. Break the symmetry.** Off-centre the subject. Let a foreground element cross the frame.
Capture a mid-action moment rather than a static setup.

**2. Give light a source, a hardness and a colour.** *Placing the light by direction and quality
does more for a scene than any style word.* Formula:

```
[intensity] [colour temperature] light from [direction], [shadow behaviour]
```
> "Warm afternoon light from the upper right, long shadow falling left, slight flare across the
> lens."

**Mixed colour temperatures in one frame** are the strongest available "this is a real place"
signal: *"the vending machine glowing cold cyan-green against the sodium-orange of an empty
parking lot, two colour temperatures split across her scrubs and the waxed vinyl floor."*

**And delete `well lit`.** It only ever hands you that even, sourceless glow.

**3. Name materials, never "detailed".** `aged reclaimed oak with visible grain and knots` ·
`textured concrete wall` · `white subway-tile backsplash` · `wet cobbles with standing water in
the joints`. Generic descriptors land you in the averaged render zone.

**4. Give the frame air.** *Drifting mist, a shaft of volumetric light, shallow depth of field, a
thin rim tracing the subject.* These are plane-separators — they do the depth work a real lens
does.

**5. Use named vernacular architecture, not generic geography.** This is the **highest-leverage
location technique found.** "Moroccan riad", "Edo-period Japan", "Jiangnan watertown" trigger
appropriate architecture, materials and atmospheric rendering. "Half-timbered buildings" conveys
a medieval market better than "old town". A named vernacular is a dense, low-token pointer deep
into the training distribution; a generic descriptor is a pointer at the average.

### Prompt in the location's own language

*"Writing a prompt in French doesn't just translate the request. The output genuinely looks more
French — the model adjusts architecture, lighting and atmosphere to match the language's cultural
context."* Pro accepts prompts in 14 additional languages, so this is mechanically available.
**Single-source, untested on Pro — but cheap to try and potentially a signature technique for
European and Asian location work.**

### The one complete published location prompt for Pro

Note: pure structural description, zero adjectival padding, and it names placement wall by wall.

> A photorealistic straight-on daytime photograph of a mid-sized modern kitchen, shot at eye
> level with soft natural light from a large window on the left. A run of flat-front sage-green
> lower cabinets with brushed brass handles lines the back wall, under a white subway-tile
> backsplash and a shelf of open oak. A kitchen island with a white marble waterfall countertop
> stands in the centre of the frame, three black leather bar stools tucked under its near edge.

**The anatomy to reuse:**
`[capture format] + [space type and size] + [camera height] + [light source, quality, direction]`
→ then **surface by surface, named by wall**: back wall → backsplash → island (centre) →
foreground furniture **with its relationship to the frame edge** ("tucked under its near edge").
That last clause is the depth cue. Copy the habit.

---

## 2. The scene sheet — same location, multiple angles *(DERIVED)*

### The hard constraint that shapes everything

**Pro cannot batch.** `sequential_image_generation` is not supported, `stream` is not supported,
and the generation limit is one image (or one base plus layers). Expect exactly one image back
per run, playground or API.

That kills the obvious approach. On **Lite / 4.5 / 4.0** you *can* say "generate a series of
four…" and get a coherent set in one call — and the official example is directly analogous:

> "Generate a series of 4 coherent illustrations focusing on the same corner of a courtyard
> across the four seasons, presented in a unified style that captures the unique colours,
> elements and atmosphere of each season."

Same place, varied condition, unified style — the scene-sheet primitive. **But it only runs on
Lite / 4.5 / 4.0.** On Pro the sheet is built **serially**, with a locked text block plus
reference feedback.

### The three mechanisms that make serial work

**(i) The fixed-block / variable-block discipline — the core technique.**
Copy the fixed block **verbatim** between plates. *Rephrasing it, even swapping a synonym, shifts
how the model weighs the reference and the set drifts with it.*

For a **character** set the fixed block is the person and the variable block is the scene. For a
**location** set you **invert the axes**: the fixed block is the *place*; the variable block is
the *camera*.

**(ii) Seed-image anchoring.** Plate 1 becomes a reference image for plates 2…n, with an explicit
instruction to refer to its tone and texture. This is the mechanism that beats text-only drift,
and Pro's 10-reference budget is ample.

**(iii) Narrow reference roles plus explicit negation.** *"Use Image 2 only for lighting; ignore
its background and objects."* And always give a **complete positive description of the target
scene** — an incomplete description lets unwanted environmental details transfer from the
reference.

### The method

```
PLATE 0 — Master establishing plate. Text only. 1.5K or 2K, 21:9 or 16:9.
          Write the LOCATION BLOCK in full. This text is now frozen.

LOCATION BLOCK  (frozen — byte-identical in every subsequent plate)
  • Place identity: named vernacular ("a Jiangnan watertown alley", not "an old street")
  • Architecture: materials wall by wall, storey count, roofline
  • Ground plane: surface material + condition (wet / dusty / cracked)
  • Dressing: 3–6 named props with fixed positions relative to the architecture
  • Light: source, direction, hardness, colour temperature, time of day
  • Weather and air: humidity, haze, wind evidence
  • Grade: one named stock or palette
  • Imperfections: one sensor cue + one atmospheric cue

CAMERA BLOCK  (the only thing that changes between plates)
  • Camera height + distance + which architectural feature is behind the camera
  • Lens character
  • What occupies foreground / midground / background
  • Where the horizon sits

PLATES 1…n — run through the EDIT endpoint with PLATE 0 attached as a reference:
  "Image 1 is the same location. Keep the exact architecture, materials, dressing, light
   direction, time of day and colour grade. Match the exposure and colour of Image 1; do not
   rebalance for the sky. Move the camera to: [CAMERA BLOCK]."
```

The preservation clause is the officially sanctioned pattern — *"if other elements should remain
unchanged, specify that explicitly"* — and mirrors the tested phrasing *"keep the exact
silhouette, the exact camera angle, the exact backdrop, and the exact studio lighting."*

**Chain, don't parallelise.** Each new plate references plate 0 (and, for a tight run, the
immediately preceding plate as a second reference). Independent text-to-image runs of a saturated
grade will never match.

---

## 3. Reverse angles *(DERIVED)*

The relevant empirical constraint **is** documented, from a controlled six-shot-type test:

> **Spatial rotations that require a fundamentally different camera axis — straight overhead
> being the clearest example — are interpreted rather than executed.**

A true 180° reverse angle is exactly such a rotation.

**So do not ask for "the reverse angle."** Instead, **re-describe the location from the new
vantage** — write the reverse angle as a fresh forward-facing description in which the former
background becomes the foreground, and **name the specific architecture now behind camera**.
Anchor with the frozen LOCATION BLOCK and the plate-0 reference. You are asking the model to
render a described scene (strong) rather than to perform a rotation (weak).

If the two frames genuinely must read as one place, say so explicitly in the framing layer of the
second: `reverse angle of the same alley, the tea-house awning now behind the camera`.

---

## 4. Holding light, time of day, weather and dressing across angles *(mixed)*

| Lever | Status |
|---|---|
| **An explicit unified-lighting clause is mandatory in any fusion** — without it, composites retain each source's original lighting | documented |
| **Byte-identical fixed block** — synonym swaps cause drift | documented |
| Light must carry **direction + quality + colour**; without a clear direction the image lacks cinematic feel | corroborated |
| Seed-image anchoring for tone and texture | documented, single source |
| **Time-of-day and weather variants via the edit endpoint** — the edit preserves spatial composition while changing season, weather, time of day or material | documented |

That last row is the most useful trick in this file. **Do not regenerate for a dusk version of a
plate — run the locked plate through edit with only the condition changed.** Composition and
architecture survive; only light and atmosphere move. That gives you dawn / day / dusk / night
and dry / wet variants of one angle that are guaranteed to register with each other.

```
Image 1 is the same location. Keep the architecture, materials, dressing and camera position
exactly as they are. Change only the time of day to blue-hour dusk: the sky deep indigo, the
shop practicals now the dominant light source, warm 2800K spill on the wet ground, long soft
shadows gone.
```

---

## 5. Empty locations *(DERIVED)*

Two documented facts constrain the approach:

- Negations are appended instructions, not a suppression field, and **negation lists should stay
  to 1–2 items** — so `no people, no cars, no pedestrians, no crowds` is likely to backfire.
- The model **resolves ambiguity toward the safe average** — and an unpopulated street is not the
  average street, so *silence yields people*.

**Use positive emptiness with a diegetic reason.** Give the model a *state of the world* that
entails absence, rather than asking it to subtract:

- `deserted at 5am before the shops open`
- `the set struck and empty between takes`
- `a Sunday morning with every shutter down`
- `photographed during a traffic-only signal phase, every sidewalk visibly empty`

Reinforce with **evidence-of-absence props** — stacked chairs, closed shutters, a single parked
bicycle, a lone traffic cone. These also carry the "photographed" texture signal from §1.

---

## 6. Scale, horizon, and the high-angle-goes-flat problem *(DERIVED from a documented test)*

The controlled six-shot-type test gives the mechanism:

| Shot type | Result |
|---|---|
| Eye level | reliable |
| Extreme close-up | reliable |
| **Over-the-shoulder** | **best of the six, most consistent** |
| Low-angle hero | partial — captures the concept, doesn't execute the precise angle |
| Dutch 35° | rendered **milder** than asked — stated angles are attenuated toward the mean |
| **True 90° top-down** | **not achieved at all** |

**Reading:** the model is strong on camera positions well represented in photographic training
data and weak on extreme axis rotations, which it *interprets* and *under-shoots*. "High angle
goes flat" follows: as you push toward top-down the model averages back toward a milder angle
**and** loses the vertical cues — walls, horizon, receding verticals — that carry depth, leaving
an evenly-lit orthographic-feeling plate. The render default, again.

**Mitigations:**

1. **Over-specify the angle you want.** If you need 45°, ask for steeper — stated angles are
   under-shot.
2. **Never rely on the angle token alone — describe the resulting geometry.** State what is at
   the top of frame versus the bottom, where the horizon sits, which verticals are visible and
   how they converge. This converts a weak axis rotation into a strong spatial description and
   exploits the model's layout-planning strength.
3. **Restore the depth cues the high angle removes.** Add explicit foreground occlusion — a roof
   edge, a branch, a railing crossing the near frame — plus one of the four air tokens
   (volumetric shaft, mist, shallow DoF, rim light).
4. **Give scale a human referent.** `tiny silhouette at the entrance` · `a lone red-coated figure
   walking across the cracked white salt flat, dramatic scale contrast`.
5. **Place the horizon explicitly.** `horizon line splitting the frame` is a vendor-shipped
   token — the closest thing to a verified horizon control.
6. **Reserve negative space deliberately** — `vast empty sky occupying the upper half for a title
   overlay`. Do this at plate stage if the frame will carry type in the edit.
7. **Block the failure directly** when it recurs: `top-down orthographic view`, `drone map view`
   in the negative block; `far buildings clearly rising above the horizon line` in the positive.

---

## 7. Handing the plate to a video model

**The resolution reality.** Video first-frame workflows generally want ≥1080p. Pro tops out at
**2816×1584** at 16:9 — comfortably above 1080p, fine for HD delivery — but **Pro cannot deliver
a true 4K plate.** Options: generate on Pro for control and upscale; or generate on Lite (4K
native) and accept weaker instruction-following. State the trade-off to the user rather than
silently picking.

**What the video model wants from a plate:**

- **Aspect ratio matched to the video output**, exactly. A mismatched first frame stretches or
  gets re-cropped.
- **A slightly flat, correctly-lit plate**, not a finished grade — the video model will impose
  its own colour behaviour, and an already-saturated plate compounds. Prompt to
  `natural grain, neutral colour, soft contrast, lifted blacks, highlights hold detail, muted
  saturation, no stylised grade` and grade in post.
- **Not over-sharp.** An ultra-sharp, perfectly clean plate reads as *digital* to a video model's
  denoiser and animates into waxy morphing. A slightly softer, grainier plate is more
  in-distribution. Keep the sensor-imperfection row in the prompt.
- **Room for the action.** If a character will be inserted, leave the ground plane clear where
  they'll stand and describe it: "clear open asphalt in the middle distance".
- **A bound role when it reaches the video prompt:** `@Image 2 defines the location, its
  architecture and window positions. Do not use its people.`

**Set-bible deliverable.** For a production, a usable location sheet is: one master establishing
plate + 3–5 angle plates + 2 condition variants of the hero angle, all chained from plate 0, plus
the frozen LOCATION BLOCK saved as text. The text block is as much the deliverable as the images
— it is what makes the set extensible six weeks later.

---

## 8. What is genuinely unknown here

- No vendor has published a location or scene-sheet workflow for this model. §2–§6 are inference.
- The reverse-angle method is untested at volume.
- The prompt-in-the-location's-language claim is single-source and Lite-tested.
- Nobody has measured how many chained plates you get before drift becomes visible. **Log it.**
