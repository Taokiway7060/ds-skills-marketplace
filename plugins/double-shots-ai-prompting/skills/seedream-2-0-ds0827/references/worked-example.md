# Worked examples

Two, start to finish: a **location scene sheet for video** (the harder case), and a **single
photoreal portrait**.

---

## A. Location scene sheet — four plates of one place, built for a video model

**Brief:** "I need reference plates of a rainy Taipei alley at night for a video shoot — the same
place from a few angles, so the shots cut together."

**Resolve first (one line, then proceed):** *Set, not single — four plates, chained. Emptiness
read as "a few people at a distance, no foreground crowd", so the alley reads lived-in rather
than post-apocalyptic. Say if you wanted it fully deserted.*

### The frozen LOCATION BLOCK

Written once. **Byte-identical in every plate below.** Do not rephrase it — a swapped synonym
drifts the set.

```
A narrow Taipei back alley at night after rain, three storeys of weathered tile-faced walls with
rusted window grilles and cantilevered air-conditioning units, tangled overhead cabling strung
between buildings, a corrugated steel awning over a closed metal shutter on the left, a single
run of glowing shop signage in traditional Chinese characters on the right. The ground is old
grey concrete with standing water pooled in the joints and a shallow drainage channel running
down the centre. Dressing: a stacked pallet of plastic crates against the left wall, two parked
scooters nose-in on the right, a lone traffic cone near the drain, a wall-mounted mailbox.
Light: shop practicals at 2800K from the right as the dominant source, one cool 5600K fluorescent
tube spilling from a doorway on the left, no moon, no fill — the two colour temperatures split
across the wet ground. Faint humid haze in the air. Grade: muted, slightly desaturated, deep
open blacks, no stylised push. Fine natural sensor grain and mild halation around the shop
signage.
```

### PLATE 0 — master establishing plate (text-to-image)

```
A photorealistic night photograph in a 21:9 ultra-wide frame, of a narrow Taipei back alley after
rain, shot at chest height from the mouth of the alley looking straight down its length, the alley receding to a lit cross
street about forty metres away. The wet concrete fills the lower third of frame and carries the
reflections of the shop signage; the tangled overhead cabling crosses the upper quarter. A single
figure walks away from camera at the far end, small in frame, giving the alley its scale.

[LOCATION BLOCK — pasted verbatim]

Slightly off-centre framing, the left wall closer to camera than the right. 35mm spherical film,
classic neutral cinema look. Slight handheld imperfection in the level of the frame.

Negative Prompt: crowds in the foreground, daytime
```

`size: 2K · 21:9 · Pro · standard · jpeg · watermark:false`

### PLATE 1 — reverse angle (edit endpoint, Plate 0 attached)

Note it is written as a **fresh forward-facing description**, not as "the reverse angle" — the
model interprets axis rotations rather than executing them.

```
Image 1 is the same location. Keep the exact architecture, materials, dressing, light direction,
time of day and colour grade. Match the exposure and colour of Image 1; do not rebalance for the
sky.

Move the camera to the far end of the alley at chest height, now looking back toward the alley
mouth: the corrugated awning and the closed shutter are now on the right of frame, the shop
signage and the two scooters on the left, and the lit cross street is behind the camera. The
stacked crates sit in the near foreground on the right, cropped by the frame edge. The alley
mouth opens onto the brighter street at the far end of frame.

[LOCATION BLOCK — pasted verbatim]
```

### PLATE 2 — low three-quarter (edit endpoint, Plate 0 attached)

```
Image 1 is the same location. Keep the exact architecture, materials, dressing, light direction,
time of day and colour grade. Match the exposure and colour of Image 1.

Move the camera to knee height, three-quarters to the left wall, close enough that the stacked
plastic crates occupy the near foreground and are partly out of focus. The wet ground and the
drainage channel run diagonally out of the bottom-left corner. The shop signage is visible in the
upper right, its reflection stretched across the standing water. The overhead cabling converges
toward the top of frame.

[LOCATION BLOCK — pasted verbatim]

Long lens 135mm compression, layers stacked flat.
```

### PLATE 3 — condition variant of Plate 0 (edit endpoint, Plate 0 attached)

Do **not** regenerate for a weather or time variant — edit the locked plate. Composition and
architecture survive; only light and atmosphere move.

**This is the one plate that does NOT carry the LOCATION BLOCK, and that is deliberate.** The
block hardcodes the light and the air — exactly what this plate changes — so pasting it in would
contradict the instruction. The reference image plus the preserve clause carries the architecture
instead. Rule of thumb: **paste the block when you move the camera; drop it when you change the
condition.**

```
Image 1 is the same location, same camera position, same framing. Keep the architecture,
materials, dressing and camera position exactly as they are.

Change only the condition: the rain has just started again. Fine rain falls through the shop
light, visible as streaks against the dark wall; the standing water is now stippled with impact
rings; the haze is heavier and the far end of the alley reads softer. The light sources and
their directions do not change.
```

### Craft notes to hand back with the prompts

- Chain them: plate 0 first, then attach it to every subsequent run. Independent runs of this
  grade will not match.
- If the reverse angle drifts architecturally, add plate 0 **and** the nearest matching plate as
  two references, and name the shared feature explicitly ("the same corrugated awning, now on
  the right").
- 21:9 at 2K = 3136×1344 — above 1080p, fine as a video first frame. **This is not a 4K plate**
  and Pro cannot make one; upscale if a 4K deliverable is required.
- Save the LOCATION BLOCK as text. It is as much the deliverable as the images — it is what lets
  someone extend the set in six weeks.

---

## B. Single photoreal portrait

**Brief:** "A tired nurse on a night shift, break room, realistic — not a stock photo."

```
A photorealistic candid photograph in a 3:2 frame, of a nurse standing at a vending machine in a
hospital break room at 3am, caught mid-gesture as she reaches for the tray, looking down and slightly away from
camera. She wears pale blue scrubs, an ID badge clipped at the hip, hair tied back with strands
loose at the temples. Skin shows natural texture — visible pores, subtle unevenness, faint
redness across the nose, a slight sheen at the temple. No retouching.

The vending machine glows cold cyan-green from frame left; a warm sodium-orange corridor light
spills through the doorway behind her on the right. The two colour temperatures split across her
scrubs and the waxed vinyl floor. Hard shadow behind her from the vending machine's own light.
The room is ordinary and lived-in: a wall clock, a wiped-down table with two mismatched chairs
pushed out of place, a noticeboard with curling paper.

Shot at eye level, standing back about three metres, 50mm, she sits in the left third of frame
with the doorway open behind her. Fine natural sensor grain, mild motion softness in her reaching
hand, slightly off-centre framing.

Negative Prompt: beauty filter, studio lighting
```

`size: 1.5K · 3:2 · Pro · standard · jpeg · watermark:false`

**Craft notes:**
- The two named light sources with different colour temperatures are doing most of the realism
  work here. Do not add a third.
- Everything asking for imperfection is in the **optics and the environment**, never on her skin
  beyond plain texture — describing skin marks makes the model author them.
- If she still reads glossy, change exactly one layer and compare: add `slightly overexposed
  skin` to the imperfection row. If that isn't enough, swap the capture format to `handheld
  smartphone photo at night` on the *next* run — never both in one rerun, or you learn nothing
  about which one worked.
