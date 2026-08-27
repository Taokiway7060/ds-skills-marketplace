# Camera for Seedance — the text-to-video pick-list

Research current to 2026-08-27. Built for **pure text-to-video with no reference image or
video** — the hardest case, where every camera decision has to survive on the token alone.

Marks: **R** works reliably · **P** works with the specific phrasing given · **U** unreliable ·
**I** inert, cut it.

---

## 1. The official trained-in vocabulary

ByteDance publishes a short list — four classes, about 25 tokens. **Most of what prompt writers
reach for is not in it.** That absence is the single most useful fact in this file.

| Class | Official tokens |
|---|---|
| **Shot size** | extreme wide · wide/full · medium · medium close-up · close-up |
| **Camera movement** | push in · pull out · pan · track/truck (lateral) · follow · orbit · dive · pull back · tilt up · handheld shake |
| **Camera position** | low angle · overhead / high angle · first-person |
| **Named techniques** | one-take / long take · Hitchcock zoom (dolly zoom) · aerial perspective · FPV · bullet time · handheld shot · rebound speed-ramp |

Three things that list tells you:

1. **There is no standalone "zoom" token.** The only zoom in official vocabulary is inside
   "Hitchcock zoom". The model was trained on *translate toward / away*, not optical zoom. This
   is the structural reason `dolly in` renders as a zoom about half the time.
2. **Rack focus is the guide's own example of a term too niche to write bare.** Official
   instruction: *convert overly niche or technical terms into [term + descriptive explanation]*.
3. **Crane/jib, whip pan, dolly-as-a-word, Dutch angle, POV-as-such and match cut are all
   absent.** Not forbidden — they just need the bracketed treatment.

### Official rules that matter more than the word list

- **One camera-movement type per shot.** *Don't ask for push + pull + pan + track together; it
  increases instability.*
- **The model understands standard camera terms well — just use them.** No need to invent
  vocabulary.
- **Per-shot ordering:** camera move or cut → subject action and expression → position or spatial
  change → audio.
- **Transitions need a trigger point AND a method:** *"at the 5-second mark, a fast leftward
  transition — left wipe combined with a natural dissolve."*
- **Negative control is officially documented only for subtitles and audio.** There is no
  sanctioned negative control of camera — force a locked-off shot positively.

---

## 2. Movement pick-list

| Move | Write this | Mark |
|---|---|---|
| Push in | `MCU, slow push in` — always name the shot size with the move | **R** |
| Pull out / pull back | `slow pull back revealing…` | **R** |
| **Dolly vs zoom** | Never the technique name alone. **Dolly:** `the camera walks toward her; the background shifts and reveals new geometry behind her`. **Zoom:** `the framing tightens; the background stays fixed and flattens` | **P** |
| Pan | `slow pan left` | **R** |
| Tilt up | `tilt up` | **R** |
| Tilt down | `tilt down` | **P** — symmetric to an official token, not itself listed |
| Track / truck | `steady lateral track`, `a fast tracking move sweeping past him`, `move alongside the cyclist at matching speed` | **R** — the most reliable move class |
| Follow | `tracking shot following her from behind at walking pace` | **R** |
| Orbit / arc | `slow prowling orbit`, `a full orbit all the way around her` | **R** |
| Dive | `first-person dive` | **R** |
| **Crane / jib** | Not official. Prefer a lateral move. If essential: `[crane up] the camera rises from knee height to rooftop level, the alley falling away below frame` | **P**, lower yield than tracking |
| **Whip pan** | `a fast handheld whip-pan at the 5-second mark` — bind it to a time point or a trigger | **P** — used in ByteDance's own example prompt |
| Steadicam / gimbal | `steadicam, slow advance`, `handheld gimbal tracking shot` | **R** |
| Handheld | register + physics + micro-behaviour: `handheld shot, slight handheld sway, slightly imperfect framing, subtle natural drift` — ByteDance's "breathing feel" | **R** |
| Locked-off / static | `static camera shot, locked tripod, fixed framing` — **positively, never as a list of moves not to make** | **R** |
| Hyperlapse / timelapse | Not official for Seedance | **U** |

**Rig nouns are register flags, not physics.** `handheld` reads raw and documentary; `gimbal` /
`steadicam` / `jib` / `crane` read "produced". If UGC output looks too polished, delete the rig
word. If cinematic output is too chaotic, swap `handheld` → `gimbal glide`. For deliberately
violent handheld, stack it: `completely unstabilised, constant micro-jitters, abrupt jerks, no
stabilisation`.

## 3. Angle and framing

| Term | Write this | Mark |
|---|---|---|
| Low angle | `low-angle` | **R** |
| Overhead / high angle | `overhead shot` | **R** |
| First-person / POV | `first-person perspective` (+ `dive` for the FPV plunge) | **R** |
| Shot sizes | extreme wide / wide / medium / MCU / close-up — **name one with every move** | **R** — the single most reliable camera control |
| Extreme close-up | `extreme close-up` | **P** |
| Dutch angle | `slight Dutch tilt` | **P** — used in an official example, not in the vocabulary list |
| Camera height | `low camera position`, `camera at chest height, eye-level with the subject` | **R** |
| Frame position | `keep her in the left third of frame`, `keep the subject in frame throughout` | **R** |

## 4. Named techniques

| Technique | Write this | Mark |
|---|---|---|
| **One-take / long take** | `single continuous take, smooth camera movement, no cuts` — 2.5's headline capability | **R** |
| **Hitchcock / dolly zoom** | The token works; the outcome phrasing works better: `the subject stays the same size in frame while the background pulls closer and distorts` | **R** / **P** |
| **Aerial / drone** | `aerial perspective` | **R** |
| **FPV** | `FPV` — pair with `dive` | **R** |
| **Bullet time** | `bullet time` | **R** as a token; no independent quality test found |
| **Speed ramp** | The official form is a *rebound* speed-change. Safer: `motion snaps into slow motion on the impact, then whips back to normal speed` | **P** |
| **Rack focus** | The doc's own template: `rack focus — the focus shifts smoothly; the trees clear in the foreground go soft while the figure behind them becomes sharp` | **P** — explicitly requires term + description |
| **Match cut** | Not official. Use the transition rule: trigger time + named method + arrival composition | **P** |
| **Hard cut** | `hard cut on the beat`, and change two things at once — *"double contrast at every switch: shot size and camera type change together"* | **R** |
| Snorricam · robo-arm · through-object · crash zoom · yo-yo zoom | Higgsfield **preset** names, not Seedance tokens. Write them out as `[term] + [description]` | **U** as bare tokens |

---

## 5. Capture-medium and aesthetic bundles

Naming a device or format pulls colour science, grain, dynamic range, distortion, framing
convention and operator behaviour as **one bundle**. Pick one and let it work.

**Officially sanctioned — these appear in ByteDance's own example prompts (all R):**

| Bundle | Official-style form |
|---|---|
| 35mm film | `colour 35mm cinema film texture, fine authentic film grain, rich cinematic grading` |
| IMAX / large format | `IMAX large-format texture` |
| Documentary naturalism | `realistic natural documentary style, cinematic true-to-life light and shadow` |
| Teal-and-amber | `teal-and-amber grade, 4000K white balance` |
| Handheld film texture | `handheld camera, breathing sway, shallow depth of field with a wide aperture` |
| Pixel art / 8-bit · ukiyo-e · cyberpunk · retro film · Japanese-fresh | all appear as official style examples |

**Practitioner bundles — decompose them, don't just name them (P):**

| Token | Decompose as |
|---|---|
| `iPhone` / front camera | `shot on iPhone — clipped highlights, wide-angle edge distortion, autoexposure hunting, visible sensor noise in the shadows` |
| `CCTV` / security camera | `degraded overhead CCTV, fixed high angle, wide distortion, low frame-rate feel, crushed blacks, timestamp burn-in` |
| `VHS` / camcorder | `VHS, chunky macroblock compression, chroma bleed, muddy colour` |
| `anamorphic` | `anamorphic — oval bokeh, horizontal blue flares, slight desaturation` |
| `night vision` | `monochrome green night vision, static frame` |
| `Super 16` · `dashcam` · `bodycam` · `disposable camera` · `Polaroid` | **U — untested against 2.5 by anyone.** Plausible family, no evidence. |

**The camera-name test:** a device name works if it names an **aesthetic** (Polaroid, iPhone,
CCTV, Super 16). It does nothing if it names a **spec sheet** (Canon EOS 5D Mark IV).

**Genre register beats bare "cinematic":** `near-future warm disaster-film atmosphere` ·
`bright colourful commercial style` · `cinematic hip-hop music-video register`.

**Director / DP shorthand** works as visual grammar, not as technique instruction, and only
alongside concrete physics. **P, unverified.**

---

## 6. Grade, stock and palette

**Film stock.** Any stock name adds saturation, contrast, vignette and grain — counteract with
`slightly desaturated tones` for restraint. Stock shifts palette and grain, **not skin**.

| Stock | What it pulls |
|---|---|
| Cinestill 800T | Tungsten-blue daylight cast, red halation on point sources, neon night |
| Kodak Portra 400 | Warm, low contrast, flattering skin |
| Kodak Tri-X 400 | Punchy contrasty B&W, coarse grain |
| Fujichrome Velvia | Extreme saturation, crushed shadows — anti-realism for people |
| Kodachrome | The 1960s–70s *era*, not just the colour |

⚠️ Portra 400 and Cinestill 800T are over-prompted AI signatures now — swap to `Kodak Gold 200`,
`Ektachrome` or `Ilford HP5` when output reads generic. Skip motion-picture stock numbers
(`Vision3 250D`, `5219`) — text unattached to images.

**Grade anchors that parse:** `bleach bypass` · `lifted blacks` / `milky shadows` · `cool noir`
· `warm sunset` · `mono B&W`. **Pick one, never stack.** ⚠️ `teal and orange` is the most
over-represented grade in the corpus — a trailer/AI signature; use only deliberately.

**Null tokens — cut:** `log flat profile` · `Rec.709` · `S-Log3` · `graded in DaVinci` ·
`Kodak 2383` · named LUT products · `split toning` · `film density`.

**Strongly positive and cheap:** `no 3D, no cartoon, no VFX`.

**Palette.** 2–3 named colours hold; 4+ degrade. Weight by area — `60% deep indigo, 30% neon
magenta and cyan, 10% warm accent`. Analogous beats complementary for realism. **Hex codes do
not work in video prompts** — lock a palette by generating a still with it and using that as a
reference or first frame.

**Grain, matched to output:**

| Output | Instruction |
|---|---|
| 480p blocking | none, or `natural grain` |
| 720p final | `subtle film grain` / `fine 35mm film grain` |
| 1080p native | `subtle film grain` to `35mm film grain` |
| Native 4K (2.0 std) | `heavy film grain` viable |
| **Anything you will upscale** | **omit grain, add it in post** — grain before upscaling crawls |

**Prompt the causal, grade the result.** Prompt what you cannot add later — light source,
temperature, direction, wardrobe palette, contrast ratio, capture medium. Leave the final
palette push, contrast curve, print emulation and grain to post. Prompt to a slightly flat,
correctly-lit plate: `natural grain, neutral colour, soft contrast, lifted blacks, highlights
hold detail, muted saturation, no stylised grade.`

**No Seedance model on any surface exposes a seed.** Holding a grade across shots means: one
style/palette reference image, a byte-identical colour sentence in every prompt, and a final
match in post.

---

## 7. Translate every technique name into its visible result

| Instead of | Write |
|---|---|
| shallow depth of field, f/1.4 | `blurred background, subject sharp` |
| deep depth of field | `everything in sharp focus` |
| rack focus | `shift focus smoothly from the leaves in the foreground to the person behind them` |
| 85mm portrait lens | `close-up, camera about a metre from her face` |
| wide-angle lens | `wide-angle distortion at the edges of frame` |
| telephoto | `background compressed and stacked behind her` |
| 180-degree shutter | `motion blur on fast actions` |
| golden hour | `warm low sunlight from behind, throwing a long shadow` |
| tracking shot | `move alongside the cyclist at matching speed` |
| dolly zoom | `subject stays steady in frame while the background pulls closer and distorts` |

---

## 8. Inert — cut these

`focal lengths in mm` · `f-stops` · `ISO` · `shutter speeds` · `specific lens models` ·
`generic camera bodies` · `megapixels` · **camera angles stated in degrees** ("a 35-degree
Dutch tilt", "rotate the camera 90 degrees") · bare `dynamic`, `cinematic`, `epic`, `8k`,
`masterpiece`.

Note the narrow scope of the degrees entry: it is *angle* measurements that do nothing. `a full
orbit all the way around her` is a described trajectory and works; `a 90-degree arc` is a
measurement and does not. Metric distances and travel lengths are a separate, contested case —
see below.

**Worse than inert:** an f-number *reshuffles the scene* between iterations. Delete apertures
from any prompt you plan to iterate on.

⚠️ **Contested.** ByteDance's own examples use `35mm` as a *format* word and *shallow depth of
field with a wide aperture* as a visible-result phrase — both fine. Separately, Higgsfield's own
2.5 prompt library leans on numeric optics (`47° diagonal field of view`, `camera 4 metres from
the face`, `travelling forward 2 metres at constant slow speed`) and claims LENS LOCK
declarations prevent mid-sequence drift. Nobody has A/B tested this. **Working position: metric
distances and travel are plausibly useful; mm and f-stops are probably inert. Test before
betting a batch.**

---

## 9. What is NOT reachable from Seedance 2.5

Higgsfield's Seedance 2.5 endpoint exposes **no genre parameter, no camera preset, no
motion-strength, no CFG, no speed-ramp control, and no seed.** Every camera decision is made in
prompt text.

The genre / speed-ramp / preset dials belong to **Higgsfield's own Cinema Studio model**, not to
Seedance. Higgsfield's 60+ **Camera Controls presets** (Bullet Time, Crane Up, Crash Zoom,
Snorricam, Robo Arm, Through Object, 360 Orbit, Whip Pan, Hero Cam…) are **image-to-video only**
and take no prompt — they are not selectable on a Seedance text-to-video job.

They are still a good **naming vocabulary to mine for phrasings**. If a writer wants "Snorricam"
on Seedance, write it out per the official niche-term rule: `[Snorricam] the camera is rigged to
her body and moves with her — she stays fixed in frame while the street swings behind her`.

---

## 10. Moderation and style tokens

One uncorroborated report of a 2.5 refusal triggered by "35mm film look" style language, fixed by
stripping stock and format names. **Weak evidence** — ByteDance's own official example prompts
use "35mm cinema film texture" and "IMAX large-format texture" freely. If a job is refused,
stripping stock names is a cheap first thing to try, but don't build the pick-list around it.

---

## 11. The first test battery worth running

Nobody has published quantitative reliability testing of Seedance 2.5 camera moves in pure
text-to-video. Highest information per credit:

1. Dolly-vs-zoom outcome phrasing versus the bare token
2. Crane versus lateral track for the same reveal
3. Whip pan with and without a time anchor
4. Official rebound speed-ramp phrasing versus plain "speed ramp"
5. Bare rack focus versus the official term + description form
6. mm/f-stop specification versus metric camera distance
