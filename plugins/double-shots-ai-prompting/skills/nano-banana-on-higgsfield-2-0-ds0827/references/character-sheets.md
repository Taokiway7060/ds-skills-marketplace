# Character sheets, model sheets and turnarounds

Research current to 2026-08-27.

**Start with the honest limit.** Google documents no single-image multi-panel turnaround. What it
documents is an **iterative, one-angle-per-call 360 method**, and a plain warning that *the model
won't always follow the exact number of image outputs requested*. Single-image multi-panel is a
**layout problem the model solves through composition wording**, and it degrades as panel count
rises:

- **Two panels are reliable.**
- **Four views are workable.**
- **Eight panels are a gamble.** Beyond four views, use the iterative method and composite the
  sheet yourself.

Use **Nano Banana Pro**, never Lite. Pro's 6 high-fidelity + 5 character + 3 style slots, its 2K
default and its stronger layout handling are the whole reason to be on it.

---

## 1. Slot order — earlier tokens weigh more

Composition and identity first; the quality tail and exclusions last.

```
[COMPOSITION CLAUSE], identical original [subject] on all views,
[BACKGROUND], professional character sheet presentation,
[IDENTITY: adult age register in words — "mid-twenties", "early forties" — + ethnicity/skin],
[FACE: shape, jaw, cheekbones, nose, lips],
[EYES + anti-glare clause],
[EYEBROWS],
[HAIR: colour, tone, length, style, finish, parting],
[REALISM MODULE],
[BODY],
[WARDROBE: top → layers → bottom → belt → shoes → jewellery → bag],
[LIGHTING MODULE],
[QUALITY TAIL],
[EXCLUSION TAIL — last]
```

**What goes in the QUALITY TAIL:** capture terms, not praise words. A camera or film-stock
contract, a lens behaviour, and a grain or texture cue — e.g. `shot on medium format digital,
85mm, natural colour, fine grain, no digital sharpening`. Keep it to one clause; camera language
does more than a paragraph of adjectives. **Never `4k`, `8K ultra realistic`, `masterpiece` or
`highly detailed`** — those are dead weight and push toward the render look.

**On the age register:** write it in words, and only as much as the face needs to read right.
Prefer building age **structurally** — jaw, cheekbones, facial thirds; see
`references/photoreal-people.md` §3 — over stating a number. If the sheet is destined for a video
pipeline, drop the age entirely: video models tighten their content filters on age descriptors,
and role, build and wardrobe carry the same information.

**Aspect ratio: 16:9 or 3:2 for any sheet. 2:3 or 3:4 for a single portrait.** Set it as a
parameter.

---

## 2. Composition presets — the panel-layout wording

**Split-screen (the reliable default, 2 panels):**
> Split-screen character sheet composition, left side a full-body shot of the character standing
> upright in a neutral straight standing pose facing the camera with both feet flat on the ground
> and arms relaxed at the sides, full head-to-toe framing with the whole body and both feet
> visible, right side a tight close-up chest-up portrait of the same character,

**Turnaround (4 views):**
> Character turnaround model sheet, four consistent full-body views in a row — front view, 3/4
> view, side profile, and back view, evenly spaced,

**Expression sheet:**
> Character expression sheet, one full-body reference on the left and a grid of head-and-shoulders
> portraits on the right showing varied expressions (neutral, smiling, serious, surprised),

**Outfit variations:**
> Character wardrobe sheet, the same character shown full-body in [N] different outfits side by
> side,

**Triple panel:**
> Three-panel character sheet — full body, chest-up portrait, and detail close-up of face and
> accessories,

**Five-panel house layout** (a large front chest-up close-up left, two ¾ close-ups stacked
middle, full-length front and back figures right) is a workable extension of the split-screen
pattern, but it sits at the edge of reliability — expect to run two takes and pick.

---

## 3. The anti-bleed / anti-duplicate tail

This is **the recurring breakage**. Put it at the very end of every multi-panel sheet. The first
part is fixed; the last clause is **layout-specific** and must be rewritten to match the panels
you actually asked for.

**Fixed part — paste verbatim on any sheet:**

> single subject only, exactly one person, only the character in frame, no other people, no
> duplicate figures, no mannequin, no reflections, no props, no furniture, no background objects,
> empty seamless studio

**Layout part — pick one and adapt:**

- *Split-screen:* `left panel standing full-body head-to-toe not cropped not sitting, right panel
  tight close-up not full body`
- *Four-view turnaround:* `all four views full-body head-to-toe not cropped not sitting, evenly
  spaced, the same distance from camera, no panel showing a close-up`
- *Expression sheet:* `left panel full-body head-to-toe not cropped, every portrait in the grid
  head-and-shoulders only, no full bodies in the grid`
- *Five-panel house layout:* `the two right-hand figures full-body head-to-toe not cropped not
  sitting, the left and middle panels close-ups only, no full body in a close-up panel`

Two failures it guards against, both common: **duplicated figures**, and **the full-body panel
drifting into a sitting or cropped pose**. The mechanism behind panel bleed is a named model
weakness — occasional confusion around spatial localisation — so it is worth the tokens.

---

## 4. Face lock across a sheet

- Write the physical face description **once**, near the top, then rely on `identical original
  [character] on all views`.
- **Trait-token discipline:** if the character has "emerald eyes" in one prompt, never write
  "green eyes" in the next. Synonym swaps cause drift.
- The eye anti-glare clause — cheap, and it kills a strong AI tell:
  > naturally muted catchlights, no oversized specular glare in the iris, eye colour muted rather
  > than glowing
- **Never enumerate small skin features.** Moles, freckles and beauty marks belong to the
  reference, not the description. Naming them is a request to draw more of them. See the
  negatives taxonomy in SKILL.md.
- For a **locked recurring character**, feed the existing base sheet as `@image1` and add:
  > Keep her face, hair, body and complete wardrobe from @image1 and nowhere else.

---

## 5. ⚠️ Feed the WHOLE sheet — do not hand-crop it

When restyling from an existing character sheet, pass the **entire sheet** as `@image1`. Do not
assemble a tight two-panel crop by hand. Tested head to head, the whole-sheet version wins.
Re-save a large PNG as JPG q94 if the file size is a problem.

Because the whole sheet goes in, the prompt has to tell the model **what the sheet is** and
**what not to take from it**:

> @image1 is a five-panel character reference sheet of ONE woman on a plain grey studio
> background — a large front close-up on the left, two three-quarter close-ups stacked in the
> middle, and a full-length front view and a full-length back view on the right. All five panels
> are the SAME person. Take her face, her hair, her body and her complete wardrobe from @image1
> and nowhere else. **Do not copy the grey studio background, the panel layout, the studio
> lighting or the standing catalogue pose from @image1 — only the person and what she is
> wearing.**

Add on the expression line: `— do NOT copy the neutral catalogue expression from @image1`, and to
the exclusion tail: `a studio background, a grey backdrop, a panel or split-screen layout, more
than one copy of her`. Zero panel-bleed across three consecutive takes with that block.

**Corollary for video pipelines:** the same leak happens downstream. Any character-sheet
reference passed to a video model needs its own exclusion — *do not take the backdrop, panel
borders, panel layout or multi-view arrangement.*

---

## 6. Wardrobe consistency between panels

- **Describe head-to-toe with no gaps**, one material / cut / colour detail per item.
- **State "no bag" explicitly** if there isn't one. Unmentioned slots get invented.
- **The consistency principle:** every previously established detail — face, hair, body, outfit,
  accessories, jewellery — carries forward unchanged unless explicitly changed. **Change only
  what's requested; restate the rest so nothing silently drifts.**
- **Anything appearing in two panels is a defined variable, not two descriptions.** Shoes are the
  classic failure — the back figure invents a different shoe from the front one:
  ```
  Define SHOES as: flat black leather ballet flats, plain round toe, no strap, no visible sole edge.
  The front figure wears SHOES. The back figure wears SHOES, seen from behind.
  ```
  The cheapest fix is still the shoe *choice*: flats, sneakers, flat thongs, tabi boots and closed
  pointed courts match front-to-back first try; open sandals, mules and block heels split.

---

## 7. The iterative 360 method — Google's documented path

For anything beyond four views, or when a sheet keeps failing, build it one call at a time:

```
A studio portrait of [character] against [background], [looking forward / in profile looking
right / three-quarter left / from behind].
```

1. Generate the front view.
2. **Include the previously generated images in each subsequent prompt** — this is Google's own
   consistency mechanism.
3. Keep the character description **byte-identical** across every call. Change only the angle
   clause.
4. Match reference angle to requested angle where possible.
5. Composite the panels yourself. You get a cleaner sheet and full control of the layout.

For complex poses, include a pose reference image and tag it `@imageN = pose only`.

---

## 8. Realism modules for a sheet

**Skin** — the anti-retouch block, mandatory on any photoreal human sheet:
> visible fine skin texture with natural pores, fine lines, subtle asymmetries and texture
> irregularities, natural visible makeup with slightly uneven foundation blending rather than
> flawless coverage, faint natural blush, slight natural sheen rather than a glossy or dewy
> retouched finish, no digital smoothing, no beauty filter, no AI-airbrushed look, skin free of
> artificial glare or highlight blooms, matte-to-natural complexion

**Age structure** — the model has a documented babyface bias on adult characters:
> defined (not soft-round) jaw and cheekbones, longer facial thirds, mature bone structure

and in the exclusion tail: `no babyface, no overly youthful rounded proportions`.

**Body** — if renders read too broad, give the build its own titled paragraph rather than
scattering adjectives. Structural nouns (shoulder width relative to hips, ribcage depth, wrist
and ankle thickness, thigh gap) outperform adjectives like "slim".

**Lighting** — even, frontal, soft, consistent across every panel, and say so. A harsh one-side
shadow in a sheet gets read as a permanent skin trait in every downstream generation.

**Makeup is a deliverable, not a footnote.** Write a proper face chart — base finish, eye colour
and placement and finish, liner, lashes, brows, cheek, lip — and add *"The makeup must be clearly
legible in the large left close-up."* Keep gloss on the eyelid and the lip only; skin stays
matte.

---

## 9. Headless and cropped figures

A headless panel is useful when you want the wardrobe read without the face competing, and it is
a common video-reference layout. **Absence needs a positive description** — an empty region won't
stay empty because you forbade its contents:

> THIS FIGURE HAS NO HEAD AND NO FACE: the frame cuts off cleanly and horizontally across the
> middle of the neck, just below where the chin would be, so the head, chin, jaw, mouth and face
> are simply not in the picture at all. Only the base of her neck, her body, the outfit and her
> shoes are visible. Do not draw a head, do not draw a face, do not draw a chin on this figure.

Exclusion tail: `a head on the middle figure, a face on the middle figure, a chin on the middle
figure`. This renders reliably first try — it is one of the few places heavy emphasis is worth
the budget.

---

## 10. Originality and refusals

Real-person likeness is the **highest-refusal-risk axis**. Design the character as original:
if the user names a celebrity, use it as a loose vibe and build a distinct original face. Never
replicate a recognisable real person's likeness or a copyrighted character. NB2's search
grounding explicitly does not support real-world images of people from web search.

---

## 11. What to discard

- **"Seed locking for pose matching."** There is no seed parameter — not in the Gemini
  Interactions API, not on Vertex, not on Higgsfield. Any guide recommending it is inventing a
  feature.
- **"Lower the temperature for consistency."** `temperature` / `top_p` / `top_k` were deprecated
  across Gemini on 2026-07-21. Vertex image pages still list them; treat as vestigial.
- **"Always use 7+ references."** Contradicted by two better sources and by the observed
  averaging failure past 6.
- **Stable-Diffusion-era negative token soup** ("blurry, lowres, deformed, extra fingers"). It is
  a wrapper UI concatenating text into the prompt, not a model feature. The tokens are harmless
  as a terminal tail; the framing is wrong.
