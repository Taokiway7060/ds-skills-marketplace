---
name: seedance-on-higgsfield-5-0-ds0827
description: >
  SEEDANCE 5.0_ds0827 — Write Seedance 2.5 / 2.0 / 2.0 Mini video prompts: cinematic and
  candid UGC registers, timed one-take structure, reference binding, and advanced character
  acting and emotion control. Use when the user wants a Seedance prompt, a video prompt, a
  shot list or shot breakdown, a character performance or emotional beat directed on camera,
  a camera-move pick for text-to-video, or wants to extend or edit an existing AI clip.
  Triggers on: Seedance, Seedance 2.5, Seedance 2.0, Seedance mini, Higgsfield, video prompt,
  shot list, shot breakdown, cinematic video, AI video, UGC video, iPhone selfie video,
  TikTok/Reels footage, talking-to-camera, vlog, lip sync, character acting, emotion,
  micro-expression, performance direction, camera movement, video extension, video edit,
  write me a video prompt, prompt for video, generate video, video scene description.
---

# SEEDANCE 5.0_ds0827 — Video Prompt Skill

Research current to **2026-08-27**. Prompt-craft first; platform specifics (Higgsfield, fal,
BytePlus, Volcengine) are in `references/specs-and-platforms.md`.

Convert a scene beat into a Seedance prompt that actually renders. Engine-aware, explicit,
short by default.

**Seedance 2.5 and 2.0 take different prompt syntax. Pick the model first, then stay on that
track. A 2.0 prompt run on 2.5 produces visibly broken, glitchy output.**

## What changed in 5.0

- **Performance is now a first-class section.** ByteDance's official guide has a short but
  decisive acting section (§3.4) with two templates and a hard "2–4 cues per emotional turn"
  rule. It is the single highest-value thing in this skill → `references/performance-and-emotion.md`.
- **Camera vocabulary is now sourced, not guessed.** The official trained-in list is short —
  ~25 tokens in 4 classes — and most of what prompt writers reach for is *not* in it. Full
  pick-list with reliability marks → `references/camera-t2v.md`.
- **1080p on 2.5 is GA on Volcengine since 2026-08-17** with native 10-bit colour; still
  labelled early access on Higgsfield; still absent from BytePlus international. Region- and
  provider-gated, not one global state.
- **No native 4K on 2.5** — `4k` is an ESR upscale from 1080p. Native 4K is a **Seedance 2.0**
  capability. Ignore marketing pages that say otherwise, including Higgsfield's own.
- Corrections: "24fps fixed" has one exception (a bundled `1080p-esr & 60fps` tier); the
  "500–1500 words" rule is wrong — the official guide sets **no length target**; the
  real-face block appears to be an **upload-path restriction with a sanctioned authorized-asset
  route** rather than a model-layer wall — *single-source and unconfirmed against ByteDance's
  own docs, so verify before building a workflow on it* (see `references/specs-and-platforms.md`
  §5).

---

## OUTPUT RULES

- **English only.** Never output a Chinese or other-language duplicate prompt.
- **Deliver in one fenced code block** so it can be copy-pasted clean. Section labels stay as
  plain text inside the block.
- **Concise AND explicit.** Cut mood-padding; keep every concrete physical fact.
- **Structure beats length.** The official corpus runs from 10 characters to 2,000+. Long is
  fine when it is sectioned into materials / timeline / audio blocks; long is fatal as
  undifferentiated prose.
- **Never write duration, fps, resolution or aspect ratio into the prompt** — those are UI or
  API parameters. Recommend the setting in a line outside the code block.

---

## STEP 0 — PICK THE MODEL

| | **Seedance 2.5** | **Seedance 2.0** | **2.0 Mini** |
|---|---|---|---|
| Duration | 4–30s (+2 extensions ≈ 90s) | 4–15s | 4–15s |
| Resolution | 480p / 720p / 1080p native. **No native 4K** | 480p→**native 4K** (`std`) | 480p / 720p |
| References | 30 img / 10 video / 10 audio | 9 / 3 / 3 | 9 / 3 / 3 |
| Timestamps | **Yes**, 1-second granularity | **No** — use `Shot N` | No |
| Edit / extend a clip | Yes, native | Not on Higgsfield | No |
| Relative cost | ~3× | 1× | ~0.5× |

Route on the job:

- **Long single takes, timed beats, dialogue and acting scenes, heavy identity work, editing
  or extending an existing clip** → **2.5** → TRACK A. The 30-second window suits *talky*
  scenes specifically: characters get time to deliver a line and react.
- **True 4K finals, short cinematic beats, fast cutting** → **2.0** → TRACK B.
- **Drafting, blocking, volume** → **Mini** → TRACK B syntax. Mini is a *reference-pack*
  proving ground, not a prompt proving ground.

## STEP 0.5 — REGISTER CHECK

Cinematic (default) or candid UGC/iPhone? They are opposite modes and must never be mixed in
one prompt. UGC tells: selfie, TikTok, Reels, vlog, "filming herself", "talking to camera",
candid, iPhone, phone footage, GRWM. → `references/ugc-mode.md`.

---
---

# TRACK A — SEEDANCE 2.5

## A1. The official base formula

> **Subject + action/event + scene & environment + visual style + camera movement or cut + sound**

Only **subject + action** are mandatory. Everything else is optional — omit rather than pad.

## A2. The four-block template (anything over ~10 seconds)

```
MATERIALS
@Image 1 defines [subject + which specific attributes]. Do not use [what to ignore].
@Image 2 defines [environment / prop]. Do not use [what to ignore].
@Video 1 is a camera-movement reference only. Do not reference its visual content.
@Audio 1 supplies [voice timbre / music bed].

SUMMARY
[One line: subject + location + event + genre register + primary camera move.]

TIMELINE
0-8s: [Initial state]. [ONE primary event]. [Explicit end state]. Camera: [shot size + ONE move].
      Performance: [2-4 observable cues]. Subtext: [why].
      Audio: [ambient / SFX].
8-20s: Continuing from the previous beat, [what is unchanged]. [ONE primary event].
       [Explicit end state]. Camera: [shot size + ONE move].
       Performance: [2-4 cues]. Subtext: [why].
       Dialogue ([Character], [delivery]): "[short line]."
20-30s: Continuing from the previous beat, [what is unchanged]. [ONE primary event].
        [Explicit final locked frame]. Camera: [shot size + ONE move].

GLOBAL
[Exact character count, wardrobe held throughout, prop positions AND physical dimensions,
lighting continuity, one grade anchor, the liveness line, eyeline rules.]
[Strictly exclude] [medium/style exclusions, on-screen text, extra characters.]
```

Drop any block the scene doesn't need. A 6-second single-beat clip needs MATERIALS plus one
TIMELINE beat; the SUMMARY line earns its place above ~10 seconds.

## A3. Timeline and beats — the core 2.5 technique

2.5 responds to **integer-second timestamps**. This is the mechanism 2.0 lacks and the main
reason to be on 2.5.

1. **Three legal forms**, all official: interval (`0-5 seconds:`), time-point (`a quick left
   whip-pan at the 5-second mark`), relative (`three seconds after the door closes…`).
2. **Continuous, non-overlapping, no gaps.** `0-8s` → `8-20s` → `20-30s`.
3. **Timestamps allocate a pacing budget, not frame-accurate cut points** — official. Expect
   drift near boundaries. Never use them to control *frequency* ("shake the head three times
   in one second").
4. **One main change and one explicit END STATE per beat.** The end state is the handoff
   contract that stops back-half drift. Say where motion *settles*; never stop mid-action.
5. **Open every beat after the first** with `Continuing from the previous beat, [what is
   unchanged]…`
6. **3–5 beats across 30 seconds.** More and the model loses the thread.
7. **`Shot N:` still works** and combines: `Shot 3 (6-10s):`. Numbered shots for hard cuts,
   timestamps for a continuous take with internal beats.
8. **2.5 resists rapid cutting.** Give each intended cut ~3+ seconds. Music-video cut rhythms
   are a 2.0 job or an edit-suite job. Scenes that breathe test better.
9. **Avoid repeating an action** inside one prompt — a repeated gesture invites a loop.

## A4. References — bind, grade, exclude

References are the primary control surface. The highest-leverage technique in this whole skill
is **bind-and-exclude**: state what each asset contributes, then what it must NOT contribute.
This mirrors the official pattern exactly.

```
@Image 1 defines Lucy's face, hairstyle and dark green apron. Do not use its background.
@Image 2 defines the pottery studio, its shelving and window position. Do not use its people.
@Video 1 controls only the low side-tracking camera height, parallel motion and movement
rhythm. Do not reference its visual content.
@Audio 1 supplies Lucy's voice timbre.
```

1. **Use 4–8 references, not 30.** The API cap is 30/10/10; the *quality* recommendation is
   ≤8 images, ≤5 video, ≤5 audio. A published 2m22s short film used three images total.
2. **One reference, one job.** Two images defining the same element is a coin flip.
3. **Declare a fidelity grade** where it matters: *full-preserve* ("exactly as shown"),
   *partial-preserve* ("keep the jacket and the scar; hairstyle may change"),
   *attribute-transfer* ("apply this fabric's weave to Mira's coat"), *loose-guide* ("mood
   reference only").
4. **Multi-view images of one subject:** declare them as one thing AND pin the count —
   `@Image 1 through @Image 3 are three views of the same jacket. The output must contain only
   one jacket throughout.`
5. **Character-sheet refs leak staging.** Always pair with `Do not take the backdrop, panel
   borders, panel layout or multi-view arrangement from @Image 1.`
6. **Most-precise-adherence asset first**, in both upload order and prompt order. There is no
   numeric weighting; ignore any guide claiming `:1.2`-style weights.
7. **Don't re-describe what the reference already shows.** Official: *there is no need to
   describe details such as raising a hand or turning around.* Re-describing gives the model a
   chance to disagree with the picture.
8. **In the timeline, use the character's name + one visible marker** (`Mira — silver streak,
   rust-red jacket`), not `@Image` tags. Tags live in MATERIALS.
9. **Trim video references hard** — input video bills at the same rate as generated video, and
   on fal supplying video refs multiplies the base price.
10. **Scrap footage is fine** for camera binding. A phone clip of a dog park can drive a sci-fi
    corridor chase; you're binding the camera's behaviour, not its content.

### First and last frame

- Assigning the `start_image` / `end_image` media role **locks output aspect ratio to the first
  frame**; declaring anchors in prompt text alone does not.
- One sentence per anchor, **never merged** — `"@Images 1 and 2 are the first and last frames"`
  is a documented failure.
- **First and last images must share an aspect ratio** or the last frame stretches.
- **Same image as both first and last frame** is the most reliable way to force a locked-off shot.
- For clip-to-clip continuity: extract the last frame of clip N and use it as `start_image` for
  clip N+1 — `Use @Image 1 as the exact first frame and continue forward from that moment.`

### 3D blockout — the sanctioned fix when the model won't do your camera move

Render a rough previz pass and feed it as a video reference (`@Clay Render` in official
notation):

```
Use the 3D clay-model reference video @Video 1 as the only reference for the entire video's
camera movement, shot rhythm, shot-size changes, subject motion trajectory and camera blocking.
Strictly preserve the shot order, camera position changes, movement patterns and pacing. Do not
change the shot structure, add new shots, or alter the subject's motion logic. Do not reference
its visual content.
```

Keep the geometry **simple and untextured** — silhouette, depth and framing are what read — and
**strip viewport gizmos** (trajectory lines, axes, camera cones corrupt the render).

## A5. Performance — read the reference file

Undescribed characters render **expressionless**. This is the most common complaint on
otherwise-good renders and it is entirely fixable in text.

The three rules to carry in your head; everything else is in
**`references/performance-and-emotion.md`**:

1. **Keep the emotion word** (it sets direction — official) **and add 2–4 observable cues**
   drawn from the official six: **gaze · brow · mouth corners · breathing · eyeline · hands**.
   Never more than four per turn. Listing every facial detail is explicitly discouraged.
2. **Write emotion as: trigger → immediate reaction → gradual change → settled expression.**
   The turn is driven by an *event*, not a clock.
3. **Add a global liveness line** to GLOBAL: `Faces stay alive in every beat — irregular
   natural blinks, never more than two seconds without a blink, chest rise from breathing,
   micro-pauses before reactions. Characters never stand, they react. No frozen stare, no
   blank faces.`

## A6. Dialogue and audio

**Official delivery formula** — the manner-of-expression slot is sanctioned, not a hack:

> dialogue language + regional variety + **manner of expression** + speaker + line

```
Dialogue language: authentic Los Angeles English. The young man says, in natural Los Angeles
vernacular: "No way, you actually made it."
```

Plain form also works and is what most official English examples use:
`Dialogue (Lucy, quiet and worn out): "You didn't have to wait."`

**Official audio channel brackets** — reach for them when a beat has overlapping audio and you
need channels kept apart:

| Channel | Bracket | Example |
|---|---|---|
| Music | `( )` | `(soft rhythmic piano)` |
| SFX | `< >` | `<a bell rings in the distance>` |
| Dialogue | `{ }` | `{Order's up, table six.}` |
| On-screen subtitle | `【 】` | `【Chapter One】` |

Dialogue and subtitle are **separate channels** — repeat the line in both only if you want it
spoken *and* burned in (and you usually don't; burned text is a post job).

Rules:

- **Under ~10 words per line.** Budget roughly one short line per action beat; a 15-second
  drama scene comfortably carries two lines totalling six words.
- **Assign mouths in multi-person scenes**: `Her mouth moves only during her own lines. The man
  listens, lips closed.` Unassigned mouths flap.
- **Mark non-verbal vocalisations as wordless and count them**: `ONE nervous breathy laugh —
  the laugh and the grunt are wordless.` Counting stops repetition.
- **Give silence its own time block.** `3-6s: she stops speaking, looks down, turns the lid one
  quarter turn with both hands, and waits until it clicks.` Reserve the tail: `All speech ends
  by 25s.`
- **Silence must be explicit.** Write `No music.` or you get an unrequested score.
- Mix priority is promptable: `Dialogue clean and prominent, music low, ambience subtle.`
- Two or three specific physical effects beat a paragraph of sound description. Describe audio
  diegetically, never as a toggle.
- Best lip-sync: front-facing, medium close-up, locked-off camera, start tests at ~5 words.
- **Accent gotcha:** voice and accent are inferred from the *character reference image*. To fix
  an unwanted accent, name the accent alone — `"American"`, **not** `"American English"`. The
  token "English" pulls delivery British.
- **Dialogue lives in the audio clause only.** Subtext written into an action clause becomes a
  voicing request and gets read aloud. Write it on its own `Subtext:` line instead.

## A7. Edit and extend

**`video_extension`** — the critical rule is **align the boundary frame before describing new
content**.

```
Extend @Video 1 forward. The boundary frame: [what the last frame shows, motion trend, audio
state]. Continuing from it, [what happens next]. Hold the same lighting, wardrobe and grade.
```

- **Backward:** describe the preceding action and make the extension's LAST frame land exactly
  on the source's FIRST frame as an explicit end state.
- **Never write "then connect to the source video"** — documented failure that leaks later
  content early.
- Aspect ratio inherits from source. **Extension audio level may differ slightly** — plan a
  normalisation pass.
- Official ceiling is 30s + two extensions ≈ 90s. Past that, re-anchor a fresh generation from
  the original references; don't extend an extension.

**`video_edit`** — four mandatory pieces: which video is master · what changes · how far the
change reaches · what stays exactly the same.

```
Strictly edit @Video 1: replace the red mug on the table with a white ceramic mug. The mug
inherits the red mug's exact position, motion path, occlusions, timing and speed throughout.
Keep everything else unchanged — same framing, lighting, motion and audio.
```

- **Object swaps need that Timeline Inheritance clause** or the new object invents its own blocking.
- **Audio categories edit independently** — dialogue, language, timbre, BGM, SFX each alone:
  `Remove only the background music from @Video 1. Keep the dialogue, lip sync, ambience and
  action sound effects.`
- Edit **inherits source aspect ratio and duration**; output may drift up to **±0.3s**.
- Editing is **not automatically cheaper** than regenerating. Check before assuming.
- Official boundary: an edit raises the probability that key events align with the source; it
  does **not** guarantee frame-for-frame alignment.

## A8. Known 2.5 weaknesses

| Failure | Workaround |
|---|---|
| **Back-half drift** — first 3s land, then control slips | Timed beats, each with an explicit end state. Always review the full clip. |
| **Morphing / spiky limbs on fast action** — survives upscaling | Slow the beat. Sprints, big jumps, violent tumbling are the documented failure class. Redirect energy into cutting and camera. |
| **Expressionless faces** | A5 + `references/performance-and-emotion.md`. |
| **Reaction arrives before its cause; crowds react in sync** | Write cause and effect as separate actions — contact, resulting movement, sound, then reaction. Add `the other diners react at slightly different times`. |
| **Pronoun drift** ("a woman" → "she" → "the character") | Fix one exact descriptor and repeat it verbatim everywhere. |
| **Prop scale errors** (a book rendered like a suitcase) | State physical dimensions in GLOBAL. |
| **Text and signage break** | Post job. Anything needing exact subtitles, formulas, signage or product specs should be pre-composited. |
| **Multi-subject contact instability** | Keep contact beats simple; cut at the moment of impact, not through it. |
| **Subjects vanish behind occluders** | State the occlusion duration and repeat identity markers on reappearance. |
| **Hands** | In motion, at frame edges, or off-screen. |
| **Wrong accent** | A6. |
| Spurious subtitles / unrequested BGM | Reduced vs 2.0 but not eliminated. `No subtitles. No music.` |

## A9. Track A checklist

- [ ] Model confirmed 2.5; duration and resolution set in the UI, not the prompt
- [ ] MATERIALS: every asset bound with a job, a fidelity grade where it matters, AND an exclusion
- [ ] 4–8 references, most-precise first, multi-views declared as one object with a count line
- [ ] Timeline continuous, no gaps, 3–5 beats across 30s
- [ ] Every beat: ONE primary event + explicit end state; motion settles, never stops mid-action
- [ ] Beats after the first open with a continuity clause
- [ ] Every character carries 2–4 observable cues per beat; `Subtext:` line present on emotional beats
- [ ] GLOBAL liveness line present
- [ ] One camera instruction per beat; camera motion and subject motion in separate sentences
- [ ] Dialogue: language + manner + speaker; <10 words; silent mouths assigned; silence has a block
- [ ] Music or silence explicitly specified
- [ ] GLOBAL: character count, wardrobe, prop dimensions, `[Strictly exclude]` list
- [ ] First/last frame anchors one sentence each, never merged, matching aspect ratios
- [ ] No age descriptors on characters
- [ ] No Chinese (or other-language) duplicate

---
---

# TRACK B — SEEDANCE 2.0 / 2.0 MINI

Condensed here; full track in **`references/track-b-seedance-2-0.md`**.

- **Numbered `Shot 1:` / `Shot 2:` labels are the mechanism. Never use timestamps** — officially
  unstable on 2.0.
- 3–5 shots typical, 2–3 safest, ~6 hard cap. **150–300 words** across those shots.
- **4–5 assets total**: 1–2 character images + 1 scene + 1 camera-move video + 1 audio. Hero
  identity is always `@Image 1`.
- **Character pack = headshot + full body, NOT a turnaround.** Model sheets cause identity drift
  and twin artifacts on 2.0.
- **Always add the twins constraint** with more than one person: `Characters with completely
  identical appearance, clothing and accessories are prohibited; do not generate duplicate
  avatars or a twin effect.`
- Each shot carries, in order: **camera move → subject action and expression → position →
  audio**.
- Going past 15s: feed the result back as `@Video 1`; trim **6 frames off the tail** of the
  outgoing clip and **1 frame off the head** of the incoming one at every join.

---
---

# SHARED CRAFT

## S1. The governing principle — visible consequence, never causal setting

Seedance is trained on **captions describing what is visible**, not on metadata describing how
something was captured.

1. **Causal settings — mm, f-stops, ISO, shutter speeds, camera angles in degrees, and a Kelvin
   figure with no named fixture attached — are unsupervised, so they are weak or null** in
   video. (They *do* work in image models; that is not this skill.) A Kelvin number **attached
   to a named source or grade** — "tungsten practicals at 3200K", "teal-and-amber grade, 4000K
   white balance" — is a different thing and does work: the fixture is what the model renders,
   and the temperature rides along with it.
2. **Visible consequences — grain, blur, blown highlights, blurred background, frame size — are
   directly supervised, so they are strong.**
3. **Named aesthetic bundles — iPhone, CCTV, VHS, Super 16, anamorphic, 35mm film — are the
   strongest single tokens available**, because those exact strings sit in captions attached to
   that exact look.

> **Write what the frame looks like, not what the camera was set to.**

When you meet a term this skill doesn't cover, ask: *could someone type this while looking at
the picture?* If yes, use it. If it requires reading the camera's settings, cut it.

**Corollary:** for anything genuinely geometric — a specific camera path, precise blocking —
text is the wrong channel. Block it in 3D or shoot a scrap reference. Better adjectives will not
fix a geometry problem.

⚠️ One live dispute: Higgsfield's own 2.5 prompt library leans on numeric optics ("47° diagonal
field of view", "camera 4 metres from the face", metric travel distances) and claims LENS LOCK
declarations prevent drift. That contradicts the position above and has never been A/B tested
publicly. **Metric distances are plausibly useful; mm and f-stops are probably inert.** Test
before betting a batch on either.

## S2. Camera discipline

Full pick-list, official vocabulary and reliability marks → **`references/camera-t2v.md`**.
The rules:

1. **One primary camera instruction per shot or beat.** Official: don't ask for push + pull +
   pan + track together; it increases instability. Structure as `Main motion: slow push-in.
   Texture: slight handheld feel.`
2. **Compound moves are sequenced, not stacked.** On 2.5 sequence with seconds; on 2.0 with words.
3. **Condition the camera on action — the trigger event.** `The camera holds a locked frame and
   does not pan until the ball leaves both hands; then it pans right to follow the ball.`
   Official case: *make the camera wait for the character to lift their head before tilting up —
   camera movement obeys the performance.*
4. **Separate camera motion from subject motion** into different sentences.
5. **Name shot size AND move together** — "MCU, slow push-in". Shot size is the single most
   reliable camera control there is.
6. **State camera height.** AI defaults to an idealised floating hero height; `camera at chest
   height, eye-level with the subject` removes a strong AI tell in one clause.
7. **Pacing words, not specs**: slow, smooth, gentle, gradual, controlled. Never `dynamic`.
8. **"Fast" is the most quality-degrading keyword.** If the scene needs pace, make exactly ONE
   element fast.
9. **Quantify subject speed** — the model cannot infer it.
10. **Prefer lateral moves over vertical**; translation beats rotation. Tracking lands far more
    reliably than crane.
11. **Describe the destination, not the move.** Strongest single camera-forcing technique:
    ❌ `slow dolly in` → ✅ `the shot ends tight on her hands in the clay, the wheel filling the
    bottom of frame.`
12. **Force a locked-off shot positively** — `static camera shot, locked tripod, fixed framing`.
    Listing moves you don't want reliably produces camera movement. Two structural helpers: give
    the motion somewhere else to go (`steam rising from the cup`), and use the same image as
    both first and last frame.
13. **Niche terms get the bracketed treatment** — official rule: *convert overly niche or
    technical terms into [term + descriptive explanation]*.

## S3. Style, lighting and grade

One paragraph doing four jobs. Lock it at project level and reuse **byte-identically** across
every prompt in the set — that consistency is what holds visual identity together across
separate generations.

1. **Name the genre register** — "Hollywood action register", "Korean revenge-thriller
   register", "近未来 disaster-film warmth". Never bare `cinematic`.
2. **Describe light concretely** — source, direction, intensity, colour temperature. **Mixed
   colour temperatures in one frame are the strongest "this is a real room" signal available.**
   `Tungsten practicals at 3200K from frame left, 6500K daylight through the window behind.`
3. **Note texture and exposure** — "naturalistic exposure, window highlights slightly blown".
4. **Anchor the grade** — ONE directive. For finer control, structure colour in three layers:
   base tone (large-area foundation) · secondary tone (tied to the subject) · accent (small
   recurring highlight).

**The kill list — delete, don't counter-prompt:** `8k` · `4k` · `HDR` · `vibrant` ·
`ultra detailed` · `masterpiece` · `award winning` · `photorealistic` · `hyperrealistic` ·
`realism` · `professional` · `beautiful` · `stunning` · `flawless` · `perfect skin` ·
`airbrushed` · bare `cinematic` · `epic` · `golden hour` · `bloom` · unqualified `fast` ·
`dynamic`. These are strong vectors pointing the wrong way — stacking them produces muddy
output; `cinematic` alone produces flat grey.

**The realism triad:** `soft highlight rolloff` (strongest and most underrated) ·
`slightly desaturated tones` · `halation on highlights` (only with a hot point source in frame).

**Grain matched to output:** 480p → none · 720p → `subtle film grain` · 1080p native →
`subtle` to `35mm film grain` · native 4K (2.0 std) → `heavy film grain` viable · **anything you
will upscale → omit grain entirely and add it in post.**

Full grade/stock/palette detail → `references/camera-t2v.md`.

## S4. Constraints instead of a NEGATIVE block

No Seedance model has a negative-prompt field. Officially, negative control is documented only
for **subtitles and audio** (`no subtitles`, `no BGM`, `no sound`). Everything else is handled
inline:

1. **Per-reference exclusion** — strongest technique, both tracks: `Do not use its background.`
2. **Medium / style exclusions** folded into the style block: `no 3D, no cartoon, no VFX`
   (cheap and strongly positive for creature realism).
3. **Camera behaviour** folded into the shot: `no cuts, no zoom, locked perspective`.
4. **`avoid`-phrased behaviours**: `avoid jitter and bent limbs`, `avoid temporal flicker`.
5. **`[Strictly exclude]` block** at the end for global prohibitions (2.5) / CONSTRAINTS block
   (2.0).

**Avoid artifact-noun negatives** — "no warped faces", "no extra fingers", "no plastic skin"
tend to backfire. Phrase positively: `natural facial proportions` · `clean realistic skin
texture, visible pores` · `hands kept in motion or off-frame`.

**Negation by inversion** is the best trick for anything the model keeps ignoring: instead of
"not wearing a helmet", write `bare-headed, black short hair clearly visible` and note that the
surrounding workers wear yellow helmets.

Rule of thumb: if the thing after "no" is a **physical thing that would be rendered on or near
the subject** — a mark on skin, a garment detail, a prop, an anatomical feature — rephrase
positively. If it is a camera move, a cut, a lighting behaviour, a subtitle or an audio channel,
"no ___" is safe.

**Three carve-outs where a plain "no" is not only safe but standard**, because the thing named is
a whole-frame presence rather than a paintable detail: **graphic overlays** (`no on-screen text,
no logo, no watermark, no subtitles`), **headcount** (`no extra people`, `no duplicate figures`),
and **medium** (`no 3D, no cartoon, no VFX`). These fail loudly and all-or-nothing, which is
exactly why naming them works.

Official discipline worth adopting: **write negatives only for what will actually go wrong in
this specific scene**, never a generic banned-word list.

## S5. Language and explicitness

Tolerance is roughly TV broadcast / theatrical R. Blood, injury, combat impact, underwear and
swimwear as wardrobe detail, smoking and drinking in context — all work when written physically.
Still fails: full nudity and sexual acts, real living people's names and likenesses, copyrighted
characters, any sexualisation of minors, hate speech.

**Write no ages.** The content filter tightens on age descriptors and age adds nothing the model
can render. Write role, build, wardrobe, action: `lean courier in a soaked parka`, never
`22-year-old woman`.

**Real-face photos** appear not to be passable inline as reference URLs; identity work goes
through a moderated authorized-asset path that not every reseller exposes. ⚠ This is the
weakest-evidence claim in the skill — single-source, unconfirmed against primary docs. Verify on
your own surface before promising a client an identity workflow. The three practical routes:
generate the talent upstream (Seedream / Nano Banana / GPT Image) and own it as your asset;
reuse your own account's model outputs; or enterprise-authorized assets.

Moderation is **image-aware and probabilistic** — the same prompt can pass many times then
block. Fixes: label the reference "adult fashion model / editorial fashion content", describe
wardrobe as clothing not body, soften body-motion language, drop age descriptors, space out
high-volume runs. On a 2.5 refusal, stripping stock/format names is a cheap first try (one
uncorroborated report; ByteDance's own examples use "35mm film" and "IMAX" freely).

## S6. Photorealism — de-plasticising faces

When a face reads AI, the biggest lever is **the reference still, not the prompt.**

**The sharpness trap:** an ultra-sharp, perfectly clean reference reads as *digital* to the
denoiser and animates into waxy, morphing skin. A slightly softer, grainier ref is more
in-distribution.

In order of leverage: generate the portrait upstream with `natural skin texture with subtle
imperfections, 35mm film grain, soft subsurface scattering, no digital sharpening` and pick the
most *believable*, not the sharpest → pre-process over-sharp refs (subtle grain + 5–10% blur +
a grade) → match lighting across the whole reference pack → use the softer frontal as hero and
isolate the sharp pore shot as a texture reference with its own role line.

## S7. Iteration and credit workflow

1. **Cheap draft first** at 480p. If the first two seconds look plastic, swap the *reference*,
   not the prompt.
2. **Don't max duration reflexively** — billing is per output second; 30s ≈ 6× a 5s clip.
3. **One variable per retry.** Rewrite only the beat that failed; keep everything that worked
   byte-identical.
4. **Failure routing:** framing wrong → change camera only. Motion wrong → swap
   handheld↔gimbal, add a pacing word. Style drifts → single style anchor, strip adjectives.
   Character mutates → simplify description, add the consistency phrase, `no extra people`.
   Face dead → performance cues. Refused → strip stock names and age words.
5. **Several jobs failing in a row on a prompt that worked before is service-side.** Stop
   rewriting; retry later.
6. **Timeouts / stalls:** trim the prompt structure, downscale reference images to ~2K, cut
   reference count, or split 30s into 15s + `video_extension`.
7. **Save every working prompt** with its model, aspect ratio and reference setup.

## S8. Final checklist (both tracks)

- [ ] Model confirmed and one track used end to end — no mixing 2.5 and 2.0 syntax
- [ ] Register confirmed — cinematic vs UGC, never mixed
- [ ] Delivered in one copy-paste code block, English only
- [ ] Every reference bound to a job with an exclusion for anything that could leak
- [ ] Genre register + ONE grade anchor; medium exclusions folded in
- [ ] One camera instruction per shot/beat; trigger events where camera timing depends on action
- [ ] Camera terms from the official list, or written as `[term + explanation]`
- [ ] Camera written as a destination; dolly disambiguated from zoom
- [ ] No focal lengths, f-stops, ISO or camera bodies in the video prompt
- [ ] Locked-off shots phrased positively
- [ ] Capture medium named AND decomposed into two or three visible traits
- [ ] Kill-list words absent
- [ ] Grain matched to output resolution; omitted if the clip will be upscaled
- [ ] Every character has 2–4 observable cues per beat; liveness line present
- [ ] Constraints inline or per-reference — never a NEGATIVE block
- [ ] Audio specified, or silence explicitly requested
- [ ] Duration, resolution, aspect ratio set in the UI — not in the prompt text
- [ ] If UGC: six ingredients, anchor stack front-loaded and re-anchored, 6–10s

---

## Reference files

| File | What's in it |
|---|---|
| `references/performance-and-emotion.md` | ⭐ Acting, emotion templates, subtext, eyeline, body acting, identity under emotional load |
| `references/camera-t2v.md` | ⭐ Official camera vocabulary, text-to-video pick-list with reliability marks, capture-medium bundles, grade and stock library, what's inert |
| `references/track-b-seedance-2-0.md` | The full Seedance 2.0 / Mini track |
| `references/ugc-mode.md` | Candid UGC / iPhone-selfie mode |
| `references/specs-and-platforms.md` | Hard specs, modes, resolutions, pricing, Higgsfield / fal / BytePlus parameters, what's contested |
