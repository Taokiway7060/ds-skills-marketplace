# Camera style library — Seedream 5.0

Stack one from each row, never three from one:
`[format] + [lens character] + [lighting scheme] + [grade] + [imperfections]`

Marks: **V** verified to do something in Seedream 5.0 specifically · **C** contested between
credible sources · **I** inert or actively harmful.

---

## Verified strong — the tokens that carry the most weight

| Class | Why it ranks | Mark |
|---|---|---|
| **Light direction, quality and colour** | The strongest signal in every source. *Placing the light by direction and quality does more for a scene than any style word.* Without a clear direction the image lacks cinematic feel | **V** |
| **Mixed colour temperature in one frame** | The vendor's own flagship example is built on it — two temperatures split across the subject and the floor | **V** |
| **Named lighting schemes** | `single window light from left` · `one hard low key light rakes from the left` · `mixed neon and sodium streetlight` · `single key at 45° from camera left, minimal fill on the right` | **V** |
| **Shot type** (close-up / medium / long / full) | Documented as required alongside focal length for a cinematic read | **V** |
| **Camera height / eye level** | Used in the vendor's own worked examples; eye-level tested reliable | **V** |
| **Over-the-shoulder** | Best-performing of six tested shot types | **V** |
| **Capture-format contracts** | One token triggers a whole bundle of physics: `ultra-realistic smartphone photo` · `handheld smartphone photo at night` · `mirror selfie` · `direct flash photo at night` · `85mm editorial studio portrait` · `shot on medium format` | **V** |
| **Material and texture naming** | The official "precise style keywords" rule; universal across sources | **V** |
| **HEX colour codes** | Drop them directly in, paired with the colour name — `#FF006E hot pink` beats the code alone. Most accurate on large flat areas | **V** |
| **Explicit positional language** | `on the left side` · `in the centre` · `between them` · `behind` · `foreground` · `background` — removes placement ambiguity, and the model plans layout first | **V** |
| **Grid-based layout for multi-element frames** | `Top-left cell: [subject 1]` etc. **Cap at ≤9 subjects** or attributes start swapping | **V** |

---

## Format / capture medium — the biggest single lever

- `anamorphic 2x, oval bokeh, horizontal blue flares, slight edge stretch` — instant cinema
- `65mm large format, shallow falloff even at wide angle, epic scale`
- `35mm spherical film, classic neutral cinema look` — safe default
- `Super 16mm, heavy visible grain, gritty documentary texture`
- `Super 8, soft halated highlights, gate weave, nostalgic`
- `expired film stock, shifted colour, unpredictable casts`
- `medium format digital, clinical resolution, enormous tonal latitude`
- `ultra-realistic smartphone photo` / `handheld smartphone photo at night` — the strongest
  anti-gloss format contract
- `direct flash photo at night` / `night paparazzi flash photo`
- `disposable camera, harsh direct flash, hotspot falloff, dense grain`

## Lens character

- `vintage uncoated primes, low contrast, warm veiling flare, soft edges` — 70s
- `Cooke S4 look, warm rounded skin rendering, gentle falloff`
- `Zeiss Master Prime, clinical, high micro-contrast, edge-to-edge sharp`
- `black pro-mist filter, lifted blacks, bloomed highlights` — modern commercial
- `long lens 135mm compression, layers stacked flat`
- `14mm wide with visible barrel distortion, foreground exaggerated`
- `split diopter, near and far both sharp`
- `swirly Petzval bokeh`
- `tilt-shift, plane of focus cutting across the frame`

## Lighting scheme

- `motivated practical light only, sources visible in frame`
- `low-key chiaroscuro, single hard source, deep shadow`
- `high-key, near shadowless, bright and open`
- `hard overhead noon sun, short black shadows`
- `backlit silhouette through atmospheric haze, visible light shafts`
- `soft north-window bounce`
- `neon-noir mixed colour, magenta key against cyan fill`
- `firelight and candle only, warm flicker falloff`
- `bright overcast diffusion, soft shadowless light on faces`

## Grade / stock emulation

- `bleach bypass, desaturated, crushed blacks, silver-retention contrast`
- `teal shadows warm highlights, blockbuster grade`
- `high-energy blockbuster grade: punchy S-curve contrast, rich saturation, deep teal shadows
  against hot amber highlights, specular highlights allowed to bloom rather than clip, crisp
  blacks with a faint film-print lift`
- `Fuji Eterna, muted low-saturation, slight green cast`
- `Cinestill 800T, red halation blooming around every light source`
- `Kodak Portra warmth, creamy skin tones`
- `Technicolor three-strip, saturated primary reds and blues`
- `day-for-night, cool underexposed, moonlit`
- `Kodak 2383 print emulation, filmic rolloff`

⚠️ Film-stock behaviour is **verified on Lite, not on Pro** — flag it as a test item rather than
a certainty when it matters.

## Imperfections — never skip this row

`fine natural sensor grain` · `visible high-ISO grain` · `natural sensor noise` · `mild colour
cast` · `subtle motion softness in the nearest figures` · `slight motion blur on background` ·
`mild halation around the brightest highlights` · `slight handheld imperfection in the level of
the frame` · `motion blur on moving vehicles against a locked frame` · `faint atmospheric haze
between camera and the far side` · `heat shimmer rising off the asphalt` · `harsh flash shadows
on the wall behind` · `slightly overexposed skin` · `soft focus on the far ear` · `slightly
off-centre framing` · `subtle HDR`

**This is imperfection engineering.** Every flaw you specify makes the output more convincing,
because flaws are exactly what over-polished AI images lack.

---

## Focal lengths, f-stops, ISO — genuinely contested

| Position | Weight |
|---|---|
| **They work.** Specific film stocks, lens characteristics and lighting setups are understood at depth — `Leica M with a 50mm Summilux wide open`, `shot on expired Kodak Portra 800, pushed two stops` | one source |
| **They work, with specifics.** `85mm f/1.2`, `400mm telephoto`, `14mm ultra-wide` produce corresponding DoF and compression; **shutter speed works** — `1/8000` freezes, `25-second exposure` gives star trails; `shot on ARRI Alexa` + `anamorphic lens` reliably produces cinematic results | one source, **Lite-tested** |
| **Partially.** The vendor's own Pro examples ship f-stops — `90mm macro at f5.6` | one source |
| **Focal length is required**, or the image lacks cinematic feel | one source |
| **⚠️ Sceptical.** The most methodologically careful source *deliberately omits* f-stops, ISO values and film stocks from its Pro framework, holding that the camera **type** carries the physics, not the numeric settings | one source, dissenting |

**Working position for this skill:**

- **Focal length: reliable.** Four independent sources, and `85mm` is a strong semantic token —
  it implies portrait compression plus shallow DoF as a bundle.
- **f-stop: a weak modifier.** It probably works as a *proxy for depth of field* rather than as
  an aperture simulation, so `f/1.2` and `shallow depth of field` are near-synonyms and the
  plain-English form is safer.
- **ISO: a grain proxy only.** `visible high-ISO grain` is documented as effective; a bare
  `ISO 3200` is not.
- **Film stock: real but Lite-verified.** Flag for testing on Pro.
- **Emit capture-format contracts as primary and numeric settings as optional garnish.**

Note the contrast with video models, where all of these are genuinely inert. Seedream is an image
model and the evidence points the other way — do not carry a video skill's "no focal lengths"
rule across.

---

## Director / DP shorthand

Blunt but effective — always combine with concrete physics above, never alone. Reported to
trigger framing and lighting grammar: Sergio Leone (framing), Kurosawa (lighting approach),
Deakins (hard single source, deep space, restrained colour), Lubezki (natural light, wide, magic
hour), Fincher/Cronenweth (green-cyan, locked-off, surgically precise), Wes Anderson (frontal
symmetry, pastel, flat), Doyle (saturated neon, wide, tilted), Wong Kar-wai (tight framing,
smeared motion, warm saturation), Kubrick (one-point symmetry, wide, available light),
Villeneuve/Fraser (monochrome haze, silhouette, monumental scale). **Lite-tested.**

**Register labels are the safer alternative** and are what the vendor ships in its own Pro
showcase: `cinematic realism` · `editorial fashion` · `celebrity off-duty aesthetic` ·
`cinematic minimalism` · `moody fashion photography` · `raw film grain` · `medium format film
grain` · `shot on 65mm` · `direct flash photography`.

---

## Inert, harmful, or unreliable — cut or handle with care

| Token | Why | Mark |
|---|---|---|
| **`4K` / `8K` in the prompt** | Changes *style* only, not pixels. Resolution comes from the `size` parameter | **I** |
| **`masterpiece`, `best quality`, `ultra HD`, `ultra detailed`** | Adds nothing and pushes output toward the generic render look | **I** |
| **`well lit`** | Only ever hands you the even, sourceless glow — the render default | **I** |
| Beauty and polish words generally | The inverse of imperfection engineering | **I** |
| **True 90° top-down** | Not achieved by the model at all | **I** |
| **Precise angle degrees** ("35° Dutch") | Attenuated toward the mean — over-specify, or describe the geometry instead | **C** |
| **Long negation lists** | Longer lists produce inconsistent results. Keep to 1–2 | **I** |
| **Mixed-language prompts** | Rendering anomalies. Unify the language; parenthesise technical terms | **I** |
| **Keyword-soup style** | Officially deprecated in favour of coherent natural language | **I** |

## What does not transfer to stills at all

Dolly, crane, Steadicam, push-in, whip pan, frame rate, shot duration. Cut them — but keep their
**residue**: `motion blur on the moving vehicles against a locked frame`, `1/60 shutter motion
softness in walking figures`, `long-exposure light trails`.
