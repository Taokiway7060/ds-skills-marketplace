# Double Shots — Claude plugin marketplace

House skills for the Double Shots AI production pipeline, distributed as a Claude plugin so the
whole team stays on the same version.

## Install (one time)

In Claude Code or Cowork:

```
/plugin marketplace add <OWNER>/<REPO>
/plugin install double-shots-ai-prompting@double-shots
```

That's it. The skills load automatically when you ask for the thing they cover — you don't need
to name them.

## Update

```
/plugin marketplace update double-shots
```

Run it whenever someone announces a push. Your Claude picks up the new version; nothing to
re-download by hand.

## What's in it

**`double-shots-ai-prompting`** — three prompting skills, research current to **2026-08-27**.

| Skill | Covers |
|---|---|
| `seedance-on-higgsfield-5-0-ds0827` | Seedance 2.5 / 2.0 / Mini video prompts. Timed one-take structure, reference binding, **character acting and emotion control**, a text-to-video camera pick-list, UGC/selfie register |
| `nano-banana-on-higgsfield-2-0-ds0827` | Nano Banana Pro / 2 image prompts. **Photoreal character sheets**, identity lock, the no-negative-field doctrine, photo editing |
| `seedream-2-0-ds0827` | Seedream 5.0 Pro / Lite stills. **Ultra-real location plates and multi-angle scene sheets for video**, camera-style library, in-image text |

Each skill is a lean `SKILL.md` plus `references/` that load only when needed, so they cost
almost nothing until they're actually used.

## Three things worth knowing before you prompt

- **Seedance 2.5 has no native 4K.** `4k` is an upscale from 1080p. Native 4K is Seedance **2.0**.
  Several vendor pages say otherwise; they're wrong.
- **Seedream 5.0 Pro caps at 2K** (2816×1584 at 16:9) — below Lite. Fine for a 1080p video plate,
  but it cannot produce a true 4K plate.
- **None of these models has a negative-prompt field.** Each skill has its own rules for handling
  "what to avoid" inline; they differ per model, so don't carry one model's habits to another.

## Contributing

Skills live in `plugins/double-shots-ai-prompting/skills/`. To change one:

1. Edit the `SKILL.md` or a file under its `references/`.
2. Bump `version` in `plugins/double-shots-ai-prompting/.claude-plugin/plugin.json`.
3. Note what changed in the skill's own "What changed" section, with a date.
4. Commit and push to `main`.

Keep the research date in the skill name (`_dsMMDD`) accurate — these models move fast, and a
skill that silently goes stale is worse than one that says when it was last checked.
