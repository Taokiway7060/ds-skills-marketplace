# Photoreal people — making a face read as a real human in a real photograph

The north star: **a real human in a real photograph**, not a rendered face. These outputs often
feed a video model, and realism has to be baked in here — downstream is too late, and an
over-sharp, over-clean still turns waxy the moment it animates.

---

## 1. The twelve levers, in order of leverage

**1. The anti-airbrush line — include it verbatim in every portrait.**
> Render natural skin texture with visible pores, not an airbrushed look. Add natural catchlights
> to the eyes.

**2. Skin texture vocabulary.** visible pores · fine peach-fuzz / vellus hairs · slight T-zone
shine · subtle skin unevenness · faint redness · natural facial asymmetry · soft subsurface
scattering. Close-up escalators: faint capillaries, individual hair strands, loose strands across
the face, fabric fibres.

⚠️ **Describe texture as surface relief, never as coloured marks.** "Fine surface texture and
relief in the skin, never pigment." Pore descriptions that mention *dots* or *specks* come back
as dots and specks.

**3. Name real gear and film stock** — the model emulates its physics, and unlike video models,
image models *do* respond to focal lengths and exposure blocks:
`Shot on Kodak Portra 400` (warm skin, soft grain) · `Sony A7III, 85mm f/1.4, portrait
compression` · `Hasselblad X2D, 135mm f/5.6` · `Fujifilm Superia 400, slight green shift in the
shadows`. A full exposure block triggers photographic priors harder still: `f/2.8, ISO 400, 1/60
with flash, auto-flash white balance`. **Camera language beats "8K ultra realistic" every time.**

**4. Downgrade the camera AND the location.** The strongest anti-gloss trick there is: telling
the model the photo is mediocre and the place mundane.
`casual iPhone photo, NOT professional, good but not studio, not over-processed` ·
`normal apartment, not luxury, lived-in` · `a clumsy snapshot on a low-quality disposable
camera`. Era simulation works the same way: 90s front-flash, early-2000s digicam, compact
point-and-shoot.

**5. Harsh direct flash is the #1 amateur-realism cue.** Write its consequences, not its name:
`harsh direct on-camera flash, blown highlights, hard shadow cast on the wall behind, subject
squinting slightly from the flash`.

**6. Document, don't create.** Frame the image as a record of a moment that happened: `a candid
behind-the-scenes moment, not a studio photo` · `chairs slightly out of place, no one posing`.
Describing the scene's untidiness makes faces realer.

**7. Ask for the flaws explicitly.** Sterile perfection is the default failure. Lens smear, minor
overexposure in the highlights, a subtle vignette "as if taken with an ageing compact camera",
dust in the air, slight motion blur. Degradation vocabulary: authentic film grain, chromatic
aberration, halation, slightly muted colours, imperfect framing.
⚠️ **Keep flaws in the optics and the environment, not on the skin.**

**8. Never praise looks.** "Beautiful", "flawless", "stunning" push toward idealised = plastic.
Neutral physical description only.

**9. Candid beats posed.** `candid and unposed` · `caught mid-gesture` · `looking slightly away
from camera`. Directional light with gentle shadow, never flat even light.

**10. Identity lock: open AND close with it.** State "keep the facial features exactly the same
as @image1" at the start, and end the prompt with "Important: do not change the face." The
bookend measurably reduces drift.

**11. Anti-polish line for video-bound references:**
> natural skin texture with subtle imperfections, 35mm film grain, soft subsurface scattering, no
> digital sharpening.

**12. Macro texture-ref trick.** Generate `an extreme close-up macro portrait, @image1 as strict
identity reference, microscopic skin clarity` once per character — then feed it back as a
dedicated skin-texture reference in later generations, tagged with its own role line.

---

## 2. The eye clause

Glowing, over-specular irises are one of the loudest AI tells and one of the cheapest to fix:

> naturally muted catchlights, no oversized specular glare in the iris, eye colour muted rather
> than glowing

Pair it with the anti-airbrush line's *"add natural catchlights to the eyes"* — you want
catchlights, just not chrome ones.

---

## 3. Age structure

The model has a documented **babyface bias** on adult characters. Counter it structurally, not
with an age number:

> defined (not soft-round) jaw and cheekbones, longer facial thirds, mature bone structure

Exclusion tail: `no babyface, no overly youthful rounded proportions`.

Note that ages in prompts are also a moderation-tightening signal in the downstream video models.
Prefer role, build and wardrobe to a stated age wherever the image is destined for a video
pipeline.

---

## 4. What plastic skin actually means, and where to fix it

| Symptom | Where the fix lives |
|---|---|
| Waxy, over-smooth skin in the output | Prompt: skin texture block + film stock + delete every praise adjective |
| Waxy skin that appears only when the still is animated | **The reference, not the prompt.** An ultra-sharp, perfectly clean ref reads as *digital* to a video model's denoiser. Pre-process with subtle grain + 5–10% blur + a grade before reuse |
| Skin tone or apparent age shifting across a set | Reference pack lighting isn't matched. Mixed warm/cool refs average into drift |
| Detail refs contaminating the whole image | Isolate them with a role line: `@image4 = skin texture reference only` |

**Pick the most believable generation, not the sharpest.** Generate ~10 and choose on
believability.

---

## 5. Makeup

Makeup is a **deliverable**, not a footnote. Write a proper face chart: base finish → eye colour,
placement and finish → liner → lashes → brows → cheek → lip. Then add *"The makeup must be
clearly legible in the large close-up."*

Keep gloss on the **eyelid and the lip only**; skin stays matte —
`gloss only on the eyelid and the lip, never on the skin`.

**Makeup can legitimately override the skin lock.** If the brief calls for full-coverage
foundation over freckles, that contradicts "keep skin exactly as @image1", so split the lock:
keep face shape / eyes / nose / lips / hair exactly, then a separate paragraph —

> The one thing that changes on her skin: she is now wearing full-coverage foundation; her
> complexion reads completely even and unblemished under it — smooth and uniform, but keep real
> skin texture with fine visible pores so it reads as real makeup, not a plastic retouch.

⚠️ **This is the one place the skill knowingly brushes against its own #1 rule.** Naming the
marks you want covered ("her freckles and every mole are completely covered") is exactly the
described-a-small-feature trap — it has produced the marks it was meant to remove. Write the
**positive end state** instead, as above: *even, uniform, unblemished under the foundation*, with
no noun for the thing being covered. If marks still come through, the fix is a cleaner identity
reference, not a longer instruction.

---

## 6. Body description

Structural nouns beat adjectives. "Slim" is a weak token; shoulder width relative to hips,
ribcage depth, wrist and ankle thickness, and the presence or absence of a thigh gap are strong
ones. Give the build its own titled paragraph rather than scattering adjectives through the
prompt, and repeat that paragraph verbatim across a series.

Translate measurements into plain physical description — the model doesn't parse cm, kg or bra
sizes.

---

## 7. Hands, and other places to just not go

- **Hands** are still the most fragile region. In an image you can't hide them the way you can in
  video, so give them something concrete to do — holding a named object, in a pocket, resting
  with fingers relaxed and separated — rather than leaving them unspecified.
- **Small faces** are a named Google limitation. Don't build a layout that puts eight small
  figures in one frame and expect faces to hold.
- **Long fine print** in-image fails reliably. Generate the plate clean and composite type in
  post.
