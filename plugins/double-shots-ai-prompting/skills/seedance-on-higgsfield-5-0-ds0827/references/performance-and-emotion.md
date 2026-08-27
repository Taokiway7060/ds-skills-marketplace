# Character acting and emotion in Seedance 2.5

Research current to 2026-08-27. Marked **[OFFICIAL]** = ByteDance prompt guide, **[TESTED]** =
practitioner source with a worked example, **[FOLKLORE]** = circulates but unverified.

The headline: **ByteDance's official guide has exactly one acting section, §3.4, about 200
characters long — and it is the most load-bearing 200 characters in the whole document.**
Everything else here is built on it.

---

## 1. The official rule

> Writing only emotion words like "tense / warm / oppressive", the model understands the overall
> direction, but the specific manner of performance is left with much more latitude.
>
> If you want stable control of a character's acting, write out things that can be **directly
> seen or heard**: **gaze · brow · mouth corners · breathing · line of sight · hand movement**.

**[OFFICIAL]**

That six-item list is the official performance-control vocabulary. Treat it as a literal
checklist.

**This corrects a widespread piece of folklore.** Practitioners say abstract emotion words are
"noise" to Seedance. Officially they are not — they set direction cheaply and harmlessly. The
error is using an emotion word *instead of* physical cues, not *alongside* them. Write both.

### How many cues — the answer is 2 to 4

> You don't need to enumerate every facial detail. For a single emotional turn, choosing the
> **2 to 4** clearest manifestations is usually enough; only when the emotion contains multiple
> turns do you need to describe it in stages by trigger event. **[OFFICIAL]**

More than four reads as a checklist and flattens the performance.

### The official pre-submission check

> Do abstract emotions and cinematography terms correspond to manifestations that can be
> directly seen or heard? **[OFFICIAL]**

---

## 2. The two official emotion templates

### Template A — a single emotional turn (the default)

```
The overall emotion turns from <start emotion> to <end emotion>.
After <trigger event> occurs, <subject> first shows <immediate observable reaction>.
Then, <gaze / brow / mouth corners / breathing / eyeline / hand movement> gradually
undergoes <change>.
Finally, <subject> expresses <target emotion> through <a restrained or explicit outward
manifestation>.
```

**The transition is driven by an event, not by a clock.** Declare the arc first, then trigger →
immediate reaction → gradual physical change → settled final expression.

### Template B — multi-stage emotion, escalating by trigger

```
On hearing or seeing <first trigger>, <subject's first observable reaction>.
After <second trigger> appears, <change in the subject's expression, eyeline or breathing>.
After confirming <key information>, <the emotion the subject is trying to suppress or conceal>
gradually emerges through <observable manifestation>.
Finally, <the subject's final action, expression or manner of speaking>.
```

Note line three: **the guide explicitly models suppressed emotion leaking out as a writable
beat.** Subtext is an official primitive, not a screenwriting nicety.

### The official worked example — quotable as-is

> Applause for the end of the performance comes from behind the stage. The young actor's fingers
> gripping the programme suddenly stop; her line of sight turns slowly toward the curtain,
> shoulders still tense. After the curtain call is confirmed, she first breathes out lightly, her
> shoulders gradually relax, a restrained smile appears at the corners of her mouth, her eyes
> slowly moisten, but she never turns to leave. **[OFFICIAL]**

Two stages, each carrying its own small cluster of cues. Note the last clause: what she
*doesn't* do is part of the performance. Note also that the 2–4 rule is **per emotional turn**,
not per beat — a beat containing two turns legitimately carries more, and the official example
runs slightly over on its second stage. Stay at 2–4 when a beat holds one turn; if you find
yourself writing six, check whether you have actually written two turns and should split them.

---

## 3. The `Subtext:` line

Append a one-line **why** to each timestamped beat, alongside the physical directions:

```
[start s – end s]  [stage name]
Performance: framing + exact micro-actions
Subtext: why — the emotion or intent behind the directions
```

> Telling the model **why** ("she's not accusing him — she's waiting for an answer she already
> knows") measurably improves how the physical directions land. Strip the subtext lines and the
> same actions play hollow. **[TESTED — asserted, not A/B demonstrated]**

Keep the subtext on its own labelled line. **Never write subtext into an action clause** — 2.5
reads emotional prose in an action clause as a voicing request and speaks it aloud.

### The five-stage micro-acting example

Thirty seconds, one close-up, no action at all. The densest concentration of usable performance
vocabulary anywhere in this research. **[TESTED]** — reproduced here with the timeline closed up
so it obeys the no-gaps rule; the source version left one-second holes between beats, which is a
defect, not a technique.

```
[0-3s]   The question — she looks straight into the lens (his POV), no tears yet, a quiet
         settling. Brow tightens slightly; lips part: "Are you really going?"
         Subtext: she isn't accusing — she's waiting for an answer she already knows.

[3-10s]  Accepting — her eyes drift off his face to the empty air. Lids lower. One short smile
         lifts and drops.
         Subtext: the smile is self-mockery.

[10-17s] Memorising — gaze returns, moving slowly over his face. Eyes now rimmed red, tears
         held. A half-second dead pause; lips press shut.
         Subtext: not saying goodbye — carving his face into memory.

[17-23s] The sigh — eyes drop, and only now one tear falls, landing on her collar. She doesn't
         wipe it. When she looks up, the brow slowly unknots.
         Subtext: reproach has become deep regret.

[23-30s] Letting go — extreme close-up. She builds a light, soft smile; as it reaches her mouth
         a second tear crosses her nose. In a voice barely held steady: "Go." The smile stays,
         her eyes never leave the lens.
         Subtext: no collapse — restraint is the performance.
```

Two things to copy from it, and one not to. Copy the **continuous timeline** and the **one turn
per beat with 2–4 cues**. Do not copy the source's habit of stacking six cues into one beat —
that is where it breaks its own rule, and the trimmed version above reads no weaker for losing
them.

**Vocabulary bank extracted from it:** brow tightens slightly · lips part · eyes drift off his
face to the empty air · lids lower · one short smile lifts and drops · nostrils tighten in a
restrained breath · chest rises once · gaze returns, moving slowly over his face · eyes rimmed
red, tears held · a half-second dead pause · lips move once, press shut · chin tightens · throat
rolls · she doesn't wipe it · the brow slowly unknots · a shake of the head almost too small to
see · she builds a smile · a voice barely held steady.

---

## 4. The global performance block

Put one of these in GLOBAL on every character prompt. Cheap insurance against dead-face beats
you forgot to choreograph.

**The house `Acting:` line** — four ideas in one sentence: **[TESTED]**

```
Acting: micro-pauses before reactions, precise eye-line, living eyes with catch-lights, chest
rise from breathing. Characters never stand, they always react.
```

**The blink lock** — the most specific quantitative instruction found anywhere: **[TESTED]**

```
Eyes are alive and human: they blink naturally and irregularly throughout the take — quick
nervous double-blinks, a hard blink after the down-glance, a slow half-second close on the
reset — moist, catching light. Never more than two seconds without a blink, never a frozen
unblinking stare, never a dry mannequin gaze.
```

**The no-neutral-opening lock** — kills the model's habit of starting on a blank face and
ramping in: **[TESTED]**

```
The first visible frame already contains her mid-emotion — no empty beat, no reveal, no neutral
face.
```

**`Emotional control:` per beat** — note these are *states with a tension in them*, not single
emotion nouns: `Grief held beneath composure.` · `Calm, focused, not afraid.` · `Tired, welling
tears, held tension without release.` · `Understated, self-conscious, no performing.`

**`Performance core:`** — one line in the global block naming the one thing the whole clip must
nail. Works even with no humans: `Performance core: no human subject — the performance is the
landscape, the time-lapse light, and one seamless surface-to-underwater transition.`

---

## 5. Eyeline and gaze

`视线` / line of sight is one of the six official controllables. Rules:

- **State eyeline per character, including the negative.** `Her gaze stays on the cash, then on
  the enemy, never the lens; on the final beat she looks toward the open ramp.`
- **Call out what each character is looking at and how they are blocked**, or reactions don't
  read.
- **Give every non-speaking character an eyeline plus a counted physical reaction.** From the
  official five-person toast example, every listener gets (a) a position relative to the
  speaker, (b) a hand action **with a count** — "claps twice", "punches up once" — and (c) an
  eyeline: "looks toward Man 1".
- Gaze written as metaphor + emotion works for the character-definition block, not the beat:
  *"scattered, dulled eyes, gaze low and unfocused — deep fatigue and numbness toward life."*

---

## 6. Reaction timing, hesitation, and cause-before-effect

**The half-beat rule** — the single most transferable line: **[TESTED]**

```
Her acting is understated and real: she blinks at a natural rate, reactions arrive a half-beat
late, smiles start small and grow, she glances away from the lens and back mid-sentence, and she
keeps her voice down. No wide eyes, no exaggerated faces, no performing.
```

**Cause before reaction — two named failure modes and their fixes:** **[TESTED]**

> "The customer looks surprised" leaves too much open. **The reaction may arrive before its
> cause**, or everyone in the scene may react at the same time. Write cause and effect as
> separate actions: **contact, resulting movement, sound, then reaction.**

- Fix 1 (inversion): order the four elements explicitly in the beat.
- Fix 2 (sync): `The other diners react at slightly different times.`

**Hesitation as biomechanics — the false start:**
`Weight loads forward, torso tips — the abort throws it back through the heels, arms flaring.`

**Anti-NPC direction for background performers:**
`Background passengers are realistic and alive, never NPC-like: each moves subtly and
independently, nobody looks at her or her camera, nobody reacts in sync.`

⚠️ **Official limit on timing precision:** timestamps allocate an event budget, not frame-level
cut points, and must not be used to control frequency. You can direct *that* a reaction lands
late; you cannot pin it to a frame.

---

## 7. Dialogue-linked performance

### The three tiers of a spoken line

```
Tier 1: The woman whispers, "Don't turn around."
Tier 2: The woman whispers, tense and barely audible, "Don't turn around," glancing nervously
        over her shoulder.
Tier 3: The woman freezes mid-step, her voice dropping to a strained whisper, "Don't turn
        around," as her eyes lock on something behind the viewer.
```

Tier 3 gives the model the **physical behaviour that accompanies the speech**, not just the
audio delivery. Write Tier 3.

### Mouth locks and silence

- `Her mouth moves only during her own lines. The man listens, lips closed.`
- `Dialogue is ONLY the two scripted lines in that order — no extra words, no ad-libs, no
  off-screen voices; the laugh and the grunt are wordless.`
- Official multi-character lock: *the four people's appearance, clothing, actions, positions
  **and lines** do not swap between them.* **[OFFICIAL]**
- **Give silence its own time block** and reserve the tail: `All speech ends by 25s. 25-30s:
  quiet outro, no more words.`

### Non-verbal vocalisations — count them

`ONE nervous breathy laugh with a hair-rake` · `one long controlled exhale through pursed lips,
the breath visibly shaking at its tail` · `explosive sprint with ONE effort-grunt` · `a quick
nervous laugh snatched by the wind` · `chest heaving with adrenaline breaths` · `she gives a
small surprised laugh`.

The capitalised `ONE` is deliberate — counting stops the model repeating the vocalisation.

### Dialogue density is a failure vector

Multiple lines in a short clip **overlap unnaturally, interrupt motion continuity, or feel
rushed**. Budget **one clear spoken moment per action beat**. Calibration point: a 15-second
drama scene comfortably carries two lines totalling six words, each pinned to a timestamp inside
its own beat.

### Multi-character scenes

The hardest category. The more faces in a shot, the more reference material each one needs to
avoid drifting into a generic face by the third or fourth cut. Structure a one-speaks-many-react
beat as:

1. Speaker: position, line with delivery, hand action, gaze direction, what they do *after* the
   line.
2. Each listener, individually: position relative to the speaker + a counted hand action +
   an eyeline.
3. Background: a single collective behaviour, desynchronised.

Simultaneous independent sub-scenes work — a clinking pair frame-left and a dance invitation
frame-right, each with its own beat, including written hesitation: *"She pauses for an instant
first, then lifts her eyes to him, breaks into a smile, then places her left hand on his."*

---

## 8. Body acting

**The official meta-rule: write the physics, not the name of the action.** The official
egg-frying example doesn't say "cracks an egg"; it says *"shell contacts pan rim, a lateral
crack appears, the edge lifts slightly."* **[OFFICIAL]**

Official action rule: *summarise the main process first; write concrete detail only for key
actions; avoid describing the same action repeatedly.* And: *prefer slow, gentle, continuous
small movements* — sprints, big jumps and violent tumbling are the documented failure class.

**The gait fragment** — walking reads floaty unless the cycle is spelled out:
```
Walking carries true weight: heel strike, weight transfer, hip shift, toe push-off.
```
Longer forms: *"The backward steps are careful — heel feeling for the gravel, weight
transferring fully, small arm corrections."* · *"The sprint launch is earned: back-foot load,
torso past base, short explosive first stride, lengthening acceleration, arms opposite legs."*
Close with `no floating, no rubbery limbs, no teleporting, no sliding`.

**Posture as an arc** — posture can carry the emotional arc alone: *"rigid upright posture that
slowly cracks under public condemnation"* → *"the controlled mask cracks"* → *"posture still
upright but now visibly broken."*

**Physiology instead of facial description** — the densest available vocabulary bank:
> Everything obeys real-world body mechanics at real rates, and the fear is fully physiological:
> shallow uneven chest rise, a hard swallow with visible throat movement, micro-tremor in the
> fingers and in the exhale, weight shifting foot to foot, elevated blink rate, a faint sheen of
> cold sweat on his temple and upper lip, the nervous lip-lick, the involuntary head-shake — all
> readable, never cartoonish, never a frozen stare.

Hands specifically: `one hand already rubbing its thumb across the fingertips` · `hands opening
and closing at his sides` · `he shakes both hands loose at the wrists, bounces on his toes,
rolls his neck` · `knuckles white on the rail`.

**Amplitude is controlled mostly by negatives** — and this is one of the few places
artifact-style negation earns its place:
`NOT theatrical, NOT wire-fu posing, silent, brutal, breath-driven.` ·
`The performance is restrained, not exaggerated. No screaming, no melodramatic breakdown — the
power is someone holding themselves together on the edge of collapse.` ·
`His fear is human-scale — trembling, hesitating, self-mocking — never sobbing, never screaming,
never frozen panic.` · `No exaggerated influencer gestures.`

**Momentum and termination.** Official long-video rule: one main state change per stage, plus
the directly observable end state. For anything that flows — liquid, cloth, hair, smoke,
particles — **name the direction of force and the state left behind after motion stops.**
"Realistic physics" contains none of that information. And: `the frame's motion decays
gradually, not instantly`.

**Physical comedy** — the one working pattern is a **differential freeze**: everything frozen
mid-motion except one element that is fully alive. Pin it to a timestamp and give it the last
few seconds. The official comic-turn pattern names the *turn*: *"Performance: the lizard is
excited at first, then a second later realises something's wrong — expression goes from
delighted surprise to terror."*

**Structural idea worth stealing:** the official 3D-lizard ad gives **every** time slice exactly
three fields — 画面 / 表演 / 音效 (**picture / performance / SFX**). A dedicated `Performance:`
field per beat is cheap and forces you to direct the acting on every beat.

---

## 9. Identity under emotional load

**Be honest about the evidence: nobody has published a controlled test of emotion intensity vs.
identity retention with a character reference.** This is the thinnest area in the research. What
follows is inference from adjacent, attested practice.

**What is attested:** practitioners writing high-emotion scenes with a character reference add
an explicit clause tying the emotion to *that* face — which is itself evidence they expect
identity to slip under load.

```
@sheet_v2 — HIGHEST IDENTITY PRIORITY. The reference is the single source of truth, never
regenerated, never averaged into a generic face, and EVERY emotional beat — the raw fear, the
trembling breath, the nervous laugh, the set jaw of decision — is performed by this exact face.
Zero drift, zero substitution, through every expression change.
```

**Countervailing evidence that identity is *not* fragile:** the official video-edit capability
ages a character from her twenties to sixty while continuously altering her micro-expression in
one unbroken take, with the explicit instruction *"features changing gradually with age without
drifting"* — and, crucially, *"preserve @Video 1's composition, camera position, lighting and
**performance rhythm**."* **Performance rhythm is a separable channel you can hold constant
while the face changes.** **[OFFICIAL example]**

**Fix order if a strong emotion breaks your likeness:**

1. **Add reference panels at the extreme of the expression you're asking for**, not just
   neutral. The mechanically relevant finding, from a creature workflow: *"generate two
   close-ups — mouth open and mouth closed. That keeps the face from glitching between
   expressions."*
2. **Add 3–4 angles** — front, three-quarter, profile — on a **neutral background with neutral
   lighting** so the model isn't fighting a busy reference. One portrait gives one angle to
   generalise from; three to four cuts drift substantially.
3. **Add the "every emotional beat is performed by this exact face" clause.**
4. **Repair with region edit on the face, not a re-roll.**

Related, not emotion-specific: **pose flip** — hands, dominant side or gaze flipping left-right
between shots — usually happens when the model reinterprets a *neutral* pose prompt. Fix by
tightening the reference count and repeating an anchor line in every shot prompt.

---

## 10. Where the acting hooks actually are

| Hook | Status |
|---|---|
| `{ }` dialogue channel with the **manner-of-expression** slot in the official formula | **[OFFICIAL]** — the closest thing to a first-class acting API |
| §3.4 emotion templates (single-turn + multi-stage) | **[OFFICIAL]** |
| Video reference carrying **performance** as a separable channel — `@Video 1 controls only the performance and motion rhythm` | **[OFFICIAL]** |
| Audio reference binding **voice timbre** to a named character | **[OFFICIAL]** |
| Expression + age editing in one take, preserving performance rhythm | **[OFFICIAL example]** |
| Region edit on a face without re-rendering the clip | **[TESTED]** |
| Recast / motion transfer — performance inheritance frame by frame, down to *"identical mouth aperture and blink timing"* | **[TESTED]** — note Higgsfield's Motion Control tool routes to **Kling 3.0**, not Seedance |

⚠️ **Higgsfield's "Emotional control" selector is not an acting dial.** As documented it shifts
*framing and colour temperature* to match a mood — an atmosphere control with a
performance-sounding name. Its **Genre** and **Physics** selectors have more genuine performance
relevance (pacing and weight/impact scaling respectively). And note that Higgsfield's marketing
claims of Era / Genre / Physics / camera dials for Seedance 2.5 are **contradicted by
Higgsfield's own live API**, which exposes no such parameters on the model — check the UI before
promising them.

---

## 11. Folklore — flagged, not endorsed

- *"Abstract emotion words are noise."* Contradicted by the official guide. They're direction.
- *"Mix Chinese for emotion and English for camera terms."* Plausible given the model's origin,
  no evidence, stated for 2.0.
- *"The 3×3 rule — nine shots of 50–80 words in three acts."* 2.0-era, and it conflicts with
  2.5's documented resistance to rapid cutting.
- *"Set a fixed seed for the character block."* **There is no seed parameter.** The official
  guide says generation parameters don't belong in the prompt at all.
- *"Pure text achieves 60–70% character consistency; references push it above 90%."* Directionally
  right, numbers unsourced.

## 12. The stack, in order of evidence strength

1. Emotion word **plus** 2–4 observable cues from the official six. **[OFFICIAL]**
2. Trigger → immediate reaction → gradual change → settled expression. **[OFFICIAL]**
3. A `Subtext:` line per emotional beat. **[TESTED]**
4. A global `Acting:` / liveness / blink lock. **[TESTED]**
5. Eyeline per character including the negative; counted reactions for non-speakers. **[TESTED]**
6. Cause before reaction, as separate actions; desynchronise crowds. **[TESTED]**
7. Mouth locks; wordless non-verbals counted. **[TESTED]**
8. One short line per action beat; silence gets its own block. **[TESTED]**
9. Extreme-expression reference panels + 3–4 angles for identity under load. **[INFERRED]**
10. Don't over-trust timestamps for reaction timing. **[OFFICIAL]**
