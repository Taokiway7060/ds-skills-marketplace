# Track B — Seedance 2.0 and 2.0 Mini

Use this track when you need **native 4K**, short cinematic beats, or **fast cutting** (which
2.5 resists). Mini has full feature parity with 2.0 — same reference system, same syntax — and
differs only in the 720p ceiling and generation quality. Draft on Mini, finish on 2.0 `std`.

**Never port a 2.0 prompt to 2.5 or vice versa.** Ported prompts produce glitchy output.

## B1. Hard rules

| Rule | Value |
|---|---|
| Duration | 4–15s, set in the UI. Default 5. |
| Resolution | 2.0: 480p / 720p / 1080p / **native 4K**. 4K and 1080p require `mode = std`; `fast` is 480p/720p only. Mini: 480p / 720p. |
| 4K note | Native, 10-bit HEVC. Heavily rate-limited; needs a capable player (Safari / VLC / mpv). |
| Image refs | Up to 9 — but **use 4–5 assets total**. |
| Video / audio refs | Up to 3 each, 15s total each. |
| Reference syntax | `@Image 1`, `@Video 1`, `@Audio 1`. Never `<<<image_n>>>`. |
| Shots per generation | 3–5 typical, 2–3 safest, hard cap ~6. |
| Shot syntax | Numbered — `Shot 1:` / `Shot 2:`. |
| **Timestamps** | **Do not use.** Officially unstable on 2.0 — the docs warn they may produce abnormal results. |
| Higgsfield params | `mode` std/fast · `bitrate_mode` standard/high · `genre` auto/action/horror/comedy/noir/drama/epic · `generate_audio` |
| Prompt length | **150–300 words** across 3–5 numbered shots. |

## B2. Template

```
REFERENCES
@Image 1: [hero identity — "Lucy, character face/wardrobe"]
@Image 2: [environment]

STYLE & LIGHTING
[Genre register + light source, direction, intensity, colour temperature + texture/grain
+ ONE colour-grade anchor. One paragraph. Fold medium exclusions in here: "...photoreal,
no animated style." Lock at project level and reuse identically.]

SHOT BLOCKS
Shot 1: [framing + ONE camera move]. [One action, beat-shaped]. [Expression cues]. [Audio cue].
Shot 2: [framing + ONE camera move]. [One action]. [Expression cues].
Shot 3: [framing + ONE camera move]. [One action]. [Expression cues].

AUDIO
[Sparse ambient + specific SFX. Skip this block entirely if sound doesn't matter.]

CONSTRAINTS
[Twins prohibition, medium exclusions, "no on-screen text."]
```

**Single continuous take:** replace the numbered shots with `Single continuous shot: ...` and
order actions with "First… then… finally…".

## B3. Multi-shot control

- **Numbered shot labels are the mechanism** — each label reads as a hard cut.
- **Each shot carries, in order:** camera move → subject action and expression → subject
  position → audio.
- **Optionally precede the list** with a one-line global summary of the sequence.
- **Transition logic between shots:** a short connective line — `slow push-in begins`, `rack
  focus from background to subject` — tells the model the change is deliberate, not noise.
- **Front-load priorities.** The model honours the first 2–3 instructions best.
- **Going past 15s:** generate the first 15s, feed the result back as `@Video 1`, and trim
  **6 frames off the tail** of the outgoing clip and **1 frame off the head** of the incoming
  one at every join — or the seam reads as a jump cut. Better still, end each clip *on* a cut.
- **Chained continuations degrade.** Cap the chain. If quality collapses, convert the source
  clip to a white 3D model pass first — `convert the video into a white 3D model, no colour, no
  texture, no shadows, pure white background` — and continue from that.

## B4. References — 2.0 is a fidelity engine, not a fixer

References are conditioning signals baked into every frame; their artifacts get amplified.

1. **4–5 assets total.** The recommended pack: 1–2 character images + 1 scene + 1 camera-move
   video + 1 audio. Filling the 9/3/3 limit causes priority confusion and style conflict.
2. **Positional weighting.** The hero identity reference is always `@Image 1`; environment and
   style refs go last. Prompt order mirrors upload order.
3. **Bind subjects explicitly, then use the name:**
   `Define the woman's face, red scarf and cropped denim jacket in @Image 1 as Lucy.` Then just
   write "Lucy" — don't re-tag or re-describe.
4. **Character pack: headshot + full body. NOT a turnaround.** Three-view / model-sheet reference
   packs are a documented cause of identity drift *and* duplicate-character "twin" artifacts on
   2.0. Same session, same lighting, same outfit.
5. **Always add the twins constraint** with more than one person:
   `Characters with completely identical appearance, clothing and accessories are prohibited; do
   not generate duplicate avatars or a twin effect.`
6. **Cap reference people at 4.** More than four across your reference images produces the wrong
   headcount. For a bigger group, generate a grouped still first, then image-to-video from it.
7. **Isolate close-range detail into its own slot** with a role line: `@Image 4 = skin texture
   reference only, natural pores, no plastic sheen.` Rule: if the detail is *what something is*,
   keep it in the character reference; if it's *how it looks at close range*, isolate it.
8. **Assign every video/audio ref a role:** `@Video 1 for camera movement, not appearance.`
9. **The consistency phrase that measurably helps:** `Same character as references: one
   consistent identity. Maintain 100% appearance consistency across all shots.`
10. **Anime / stylised work:** restyle the *reference image* first. Style words in the prompt
    lose to a photoreal reference and the render drifts back to live-action.

**Location naming:** when a real place is supplied as an environment reference, describe what is
physically in the frame and let the image carry it. Naming a specific place pulls toward the
model's generic cliché of it and mangles signage. Broad region words ("Tokyo street at night")
are fine.

## B5. Dialogue and audio

Symbol channels, the documented 2.0 convention:

| Channel | Symbol | Example |
|---|---|---|
| Music | `( )` | `(soft rhythmic piano)` |
| SFX | `< >` | `<a bell rings in the distance>` |
| Dialogue | `{ }` | `{Order's up, table six.}` |
| Subtitle | `【 】` | `【Chapter One】` |

Plain double quotes also parse. Use the symbols when a shot has layered audio.

- **Non-English dialogue must be language-tagged:** `says in Japanese {こんにちは}`. Don't mix
  languages in one line.
- **Voice cloning:** `"Lucy" says: "{line}", voice timbre references @Audio 1.`
- **Split dialogue across shots** rather than stacking it — the model needs the gap to render
  movement between lines.
- **Silence must be explicit.** `No music.`
- Subtitle suppression is **probabilistic** — `No subtitles.` reduces but does not eliminate
  spurious text. If subtitles keep appearing, generate landscape and crop to vertical in post;
  the spurious-subtitle rate is meaningfully lower in landscape.

## B6. Known 2.0 weaknesses

| Failure | Workaround |
|---|---|
| Text/logos on objects glitch | Partial occlusion + shallow DOF + motion blur. Never ask for crisp legible text. |
| Mirrored / reversed text on wardrobe | The text weakness plus any selfie/mirror/front-camera cue. State the text positively on the reference line ("text printed forward-facing, reading left-to-right"), remove mirror framing, let hair or motion partly occlude the print. Never write "not mirrored." |
| **Duplicate characters / twins** | Bind every role to a numbered image + the twins constraint. |
| **Wrong headcount with >4 reference people** | ≤4 people per image; generate a grouped still first, then i2v. |
| Hand rendering fails | Hands in motion, at frame edges, or off-screen. |
| Complex multi-character contact (~10% fail) | Hard cut at the moment of impact, not through it. |
| Fast choreography → extra limbs | One named action per shot. Don't stack moves. |
| 15s ceiling / seam jump cuts | Chain with `@Video 1`, trim 6 frames tail / 1 frame head. |
| Reflective surfaces (mirrors, blades, puddles) | Risky — use the 4-point mirror recipe in `ugc-mode.md`, or avoid. |
| Creatures default oversized | Add an explicit size anchor ("around 7–8 feet tall"). |
| Jittery motion | One camera instruction + a pacing word + `avoid jitter`. |
| Face morphing across shots | 2K+ refs, hero first, the consistency phrase. |
| Effect doesn't match the description | Stop describing it — supply a reference *video* of the effect. |
| Frame stretch/squash in i2v | Input image ratio doesn't match output. Crop the input, or set aspect to auto. |
| Audio click at clip end | Regenerate, or fade the tail in the edit. |

## B7. Beat shapes — structure within a shot

Pick the shape, then write the shot's prose in that order. Don't print the labels.

| Shape | Use case |
|---|---|
| **Setup → Action → Result** | Default character beat |
| **Setup → Action** | Cliffhanger; result lives in the next shot |
| **Action → Result** | Fast pacing, context already set |
| **Pure Action** | Snap beat, one verb. Impacts, combat hits |
| **Compound Action → Result** | Chained actions. Riskier — compounds fail ~10% of the time |
| **Static / atmosphere** | Held space. Establishing, breathing, silence after impact |
| **Camera-as-action** | The camera move IS the action. Push-in reveals, orbits, transformations |

## B8. Track B checklist

- [ ] Model confirmed 2.0 or Mini; duration ≤15s; `mode = std` if you need 1080p/4K
- [ ] Hero identity as `@Image 1`; **4–5 assets total**; roles assigned; prompt order mirrors upload order
- [ ] Character pack is headshot + full body, not a turnaround
- [ ] Subjects bound with `Define … in @Image N as [Name]`, then referred to by name
- [ ] Twins constraint present with more than one person; ≤4 reference people
- [ ] STYLE & LIGHTING block with register + ONE grade anchor; medium exclusions folded in
- [ ] Numbered `Shot N:` labels — **no timestamps**
- [ ] 3–5 shots; each carries camera → action and expression → position → audio
- [ ] One camera instruction per shot; camera and subject motion in separate sentences
- [ ] Dialogue channel-tagged or quoted, language declared, split across shots
- [ ] Silence/music explicit; `No subtitles.` if needed
- [ ] 150–300 words for multi-shot work
- [ ] No Chinese (or other-language) duplicate
