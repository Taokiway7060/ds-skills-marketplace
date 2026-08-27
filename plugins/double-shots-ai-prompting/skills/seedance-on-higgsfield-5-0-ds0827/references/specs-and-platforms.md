# Seedance specs and platforms — verified 2026-08-27

Figures differ between surfaces (Volcengine mainland, BytePlus international, Higgsfield, fal,
Replicate, kie.ai, Atlas Cloud, WaveSpeed, Dreamina). **Trust the provider dashboard over any
published table, including this one.** Dated so you know when to re-check.

---

## 1. Seedance 2.5 — model surface

| | Value |
|---|---|
| Announced | 2026-07-31 (Jimeng + Doubao); API live ~2026-08-07 |
| Duration | **4–30s**, or `auto` / `-1`. Official: 30s **plus two extensions ≈ 90s** |
| Native resolutions | **480p · 720p · 1080p.** Everything else in the enum is upscaling |
| Frame rate | **24 fps** base. One exception: a bundled `1080p-esr & 60fps` enhancement tier. No standalone framerate parameter |
| References | **30 images · 10 video · 10 audio** (the widely-quoted "50 references" is just the sum) |
| Per-file caps | Images ≤30MB, aspect 0.4–2.5, 300–6000px · Video ≤200MB each, ~1.8–30.2s per clip, **≤30s combined** · Audio ≤15MB each, **≤30s combined** |
| Quality recommendation | **≤8 images, ≤5 video, ≤5 audio** — the API cap is not the useful cap |
| Timestamps | Yes, 1-second granularity, three legal forms |
| Audio | Native generation, on by default |
| Subject count | 1–5 stable, 6–8 workable, 9+ degrades |
| Storyboard panels | ≤15 |
| Seed | **None exposed anywhere** |

### The resolution enum, decoded

`480p · 720p · 720p-sr · 720p-esr · 1080p · 1080p-sr · 1080p-esr · 1080p-esr & 60fps ·
1440p-sr · 1440p-esr · 4k-esr`

480p, 720p and 1080p are **native**. All the rest upscale or enhance: 720p variants from 480p,
1080p variants from 720p, **`4k-esr` from 1080p**.

> ⚠️ **There is no native 4K on Seedance 2.5.** Native 4K (and 4K 10-bit) is a **Seedance 2.0**
> capability. Higgsfield's own marketing page says "native 4K", Dreamina says "4K cinematic
> clips", and a well-known cinematographer's course claims 30s in 4K on Higgsfield — all
> contradicted by Higgsfield's live API, which caps at 1080p. Do not let anyone plan a 4K
> deliverable on 2.5.

### 1080p status — provider- and region-gated, not one global state

| Surface | 1080p as of 2026-08-27 |
|---|---|
| Volcengine (mainland) | **GA since 2026-08-17**, native 10-bit colour depth, improved facial contour / hair / material detail and light scattering. Promo pricing through **2026-09-17** |
| fal | Added ~2026-08-17; **fal's own docs still serve a 480p/720p enum** — docs and capability are out of sync, verify with a live call |
| BytePlus ModelArk (international) | **Still not offering 1080p** as of 2026-08-22. Not available in US/CA/UK/AU/NZ |
| Higgsfield | Still labelled **"Early access"**, Plus plans and above. Onboarding grant: five 1080p generations, **≤20s each** — tighter than the 30s model max |

### Modes

| Mode | Behaviour | Constraints |
|---|---|---|
| t2v / i2v / r2v | standard | first frame locks aspect ratio |
| **video_edit** | region repaint, subject swap/add/remove, audio replacement | **inherits source aspect ratio AND duration**; output may drift **±0.3s** |
| **video_extension** | append / prepend / bridge | inherits aspect ratio; duration settable; **extension segment volume may differ slightly** |
| First+last frame | anchor images | mismatched first/last ratios stretch the last frame |
| Clay-render / white-model control | camera and blocking control via `@Clay Render` | official |
| Seamless transition / one-click assembly | multi-image assembly | state image order and character mapping explicitly |

**On `omni_reference`:** Higgsfield exposes `mode: omni_reference` on its `seedance_2_5` model —
it is a **Higgsfield mode name**, not a ByteDance API mode. Separately, "Omni Reference" is also
**DomoAI's** own product feature, which added Seedance 2.5 into its workflow on 2026-08-19.
Don't conflate the three.

**Container tip:** `mov` with **yuv444p** is offered for multi-round editing, to avoid chroma
degradation across edit passes.

### The official nine capability boundaries

Worth reading before promising a client anything:

1. Timestamps allocate pacing, **not frame-level cut points**.
2. Edit prompts raise the probability that key events align with the source; frame-perfect match
   is **not guaranteed**.
3. Multi-asset work is about **selecting and combining** references, not making everything appear
   at once.
4. Anything requiring exact subtitles, formulas, signage, product specs or frame-level timing
   should be **pre-composited + generated + finished in post**.
5. Edit locks source aspect and duration; output may drift up to ~0.3s.
6. First-frame locks ratio; mismatched first/last ratios stretch the last frame.
7. Extension locks ratio; extended-segment volume may differ — plan a normalisation pass.
8. One-click assembly: state image order and character mapping explicitly.
9. Seamless transition ≠ pixel-preserving.

---

## 2. Higgsfield — live parameter set for `seedance_2_5`

Verified against the live API, 2026-08-27:

| Parameter | Values |
|---|---|
| `mode` | `t2v` · `omni_reference` · `video_edit` · `video_extension` (default `t2v`) |
| `duration` | 4–30s (default 5) |
| `resolution` | `480p` · `720p` · `1080p` (default 720p) |
| `generate_audio` | bool, default **true** |
| `bitrate_mode` | `standard` · `high` — high gives better quality at the same credit cost |
| `extension_mode` | `backward` · `forward` (only with `video_extension`) |
| `aspect_ratio` | auto · 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 |
| media roles | `start_image`, `end_image`, `image_references`, `video_references`, `audio_references` |

**No genre parameter, no camera preset, no motion strength, no CFG, no seed.**

⚠️ **Contested:** a Higgsfield marketing post claims Seedance 2.5 there has an Era selector
(1960s–2020s), a Genre selector, a Soul Hex colour lock, a lighting selector, camera settings
(lens choice, body type, depth of field), emotional control and a physics selector. **None of
these appear on the Seedance 2.5 model in Higgsfield's live API.** They most likely belong to
Cinema Studio, or are web-UI widgets that compile down to prompt text. Verify in the UI before
promising them.

The genre / speed-ramp / preset dials that do exist belong to Higgsfield's own
`cinematic_studio_video_v2`: `genre` (auto/action/horror/comedy/western/suspense/intimate/
spectacle) · `speedramp` (auto/custom/linear/slowmo/speedup/impact) · `cfg_scale` · `multi_shots`
· `preset_id`.

**Camera Controls presets** (60+: Bullet Time, Crane Up/Down, Crash Zoom, Dolly Zoom, Snorricam,
Robo Arm, Through Object, 360 Orbit, Whip Pan, Hero Cam, FPV Drone, Hyperlapse…) are
**image-to-video only** and take no prompt. **Not selectable on a Seedance text-to-video job.**

**Unlimited tier** is web-only — not available via MCP, CLI, Canvas or scripted runs. If the
project is automated, price it as paid credits.

---

## 3. Pricing snapshot (2026-08-22 survey, USD per output second)

| Provider | 480p | 720p | 1080p |
|---|---|---|---|
| BytePlus ModelArk (official rate) | $0.1028 | $0.2312 | not offered |
| Replicate | $0.1028 | $0.2312 | — |
| kie.ai | $0.14 | $0.315 | yes |
| Atlas Cloud | $0.14 | $0.30 | ~$0.59 |
| EvoLink | $0.136 | $0.293 | $0.528 (promo) |
| fal | $0.2205 | $0.4730 | ~$1.14 |
| WaveSpeed Turbo | — | $0.20 | $0.21 |

- **fal billing:** `$0.0214 / 1000 tokens`, tokens = `(h × w × (input_video_duration +
  output_duration) × 24) / 1024`. **Supplying video references multiplies the base price** —
  a real cost lever.
- **Higgsfield credits per 10s generation:** 480p = 30 credits ($1.50) · 720p = 65 ($3.25) ·
  1080p = 90 ($4.50).
- **Three promos expire 2026-09-17** (Volcengine 1080p, EvoLink, Atlas Cloud). Re-check pricing
  after that date.
- **480p ≈ half the price of 720p** for the same length. Block at 480p.

---

## 4. Seedance 2.0 — surface

- Duration 4–15s. Resolution 480p / 720p / 1080p / **native 4K** (`mode = std`; `fast` is
  480p/720p only). 4K is 10-bit HEVC, heavily rate-limited.
- 9 image / 3 video / 3 audio refs, 15s total each.
- Higgsfield params: `mode` std/fast · `bitrate_mode` · `genre`
  (auto/action/horror/comedy/noir/drama/epic) · `generate_audio`.
- Mini: full feature parity, 720p ceiling.

---

## 5. Real faces and moderation

**The mechanism, corrected:** real-face photos cannot be passed **inline as reference URLs**.
This is an **upload-path restriction with a sanctioned bypass**, not a model-layer refusal:
a portrait can be uploaded once into an Asset Library, pass moderation and preprocessing,
transition to Active, and then be reused as a subject reference. Not every reseller exposes that
path; some market 2.5 explicitly as "Portrait Reference Support". fal's schema carries
`end_user_id` marked "required for B2B access" — an accountability gate consistent with a
licensed-identity route.

⚠️ **This is the weakest-evidence item in the research.** It rests on a single reseller's
documentation and could not be confirmed against ByteDance primary docs (which are JS-rendered
and resist extraction). Most face-policy literature in circulation is Seedance **2.0**-era.
Verify with a live API probe before building a workflow on it.

Practical routes for likeness work, in order of reliability:

1. **Generate the talent upstream** (Seedream / Nano Banana / GPT Image) and own it as your
   reference asset. The default path.
2. **Reuse your own account's model outputs** — approved model, same account, recent, unedited.
3. **Preset digital characters or authorized real-person assets** (enterprise).

Blocking triggers: real persons without permission, impersonation or false endorsement, sensitive
context changes, private-image misuse, and evasion attempts. Don't attempt spelling tricks, coded
wording or cropping tricks — that is itself a listed trigger.

---

## 6. Open questions as of 2026-08-27

- The BytePlus/Volcengine tutorial page updated **2026-08-18** and could not be diffed. That is
  the most likely place a real change hides.
- The `-sr` / `-esr` resolution enum strings rest on one reseller mirror. Treat the exact strings
  as provisional.
- **Mono audio** — the previous version of this skill claimed 2.5 outputs mono. **No source
  anywhere states channel count, sample rate or format.** Treat as unknown.
- **Seedance 3.0** — no official announcement, no product page, no date. The circulating
  "closed-door sprint / feature-film era" story traces to a single Chinese-language social post
  relayed onward. **Rumour. Do not plan against it.**
- Higgsfield adjacent, Aug 19–25 2026: Enterprise tier on dedicated US GPUs; Relight and HEX for
  video as standalone products (a post-hoc alternative to burning lighting into the prompt);
  Higgsfield in Blender; **Wan 3.0 / 3.0 Prime at up to 30s, 480p/720p/1080p** — now a direct
  spec-parity competitor to Seedance 2.5 on the same platform.
