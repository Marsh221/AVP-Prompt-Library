# AGENTS.md — working instructions for AI agents in this repository

## What this is

The **AVP Prompt Library** is a working notebook for prompt engineering applied to cinematic AI art: image generation, image-to-video motion, multi-clip video sequences, and the content strategy behind the art_visionary channels (Instagram `art_visionary`, Pinterest `synthart gallery`). It also carries prepared deliverables, such as the landing-page patch for `Marsh221/AVP-websites`.

Core principle (from `README.md`): **prompt with intention, test the result, identify the failure, then change the relevant variable.** The goal is not to collect the longest prompts — it is to find which instructions actually improve composition, scale, atmosphere, lighting, anatomy, and visual storytelling.

## Repository map

| Path | What lives there |
|---|---|
| `frameworks/` | Reusable prompt frameworks (six-step image prompt, six-step image-to-video motion) |
| `artworks/` | One write-up per artwork collection: concept, frame sequence, art direction, prompt study, social rollout |
| `video/` | Multi-clip video sequence prompts with timing, continuity rules, and editing notes |
| `strategy/` | Dated analytics snapshots, findings, platform roles, and content pillars |
| `landing-page-update/` | Deliverable for `Marsh221/AVP-websites`: ready images, a `git am` patch, and ready-to-copy files |

## Conventions

### Files
- One markdown file per framework / artwork / sequence. Kebab-case filenames, e.g. `ghost-rider-spirit-of-vengeance.md`, `donghua-crimson-dragon-32-second-sequence.md`.
- Artwork image assets (when committed) go in `artworks/<slug>/assets/`. Never link an image that is not committed — record an "Asset status" note instead of a broken link.

### Artwork entry structure (model: `artworks/ghost-rider-spirit-of-vengeance.md`)
1. Title + collection banner — collection name · type · date.
2. One-line concept — the single idea the piece is built around.
3. The sequence — numbered frames, each with a role and suggested alt text.
4. Art direction — palette, lighting, texture, composition, sequence rhythm.
5. Prompt study / prompt kit — recipes in fenced `text` blocks, each with composition controls; optional negative prompt (with a note that some models have no negative-prompt field).
6. Suggested generation workflow + quick troubleshooting table.
7. Social rollout — Instagram caption, Pinterest title + description.
8. Publishing note — IP / fan-art disclaimer when the subject is not original — and asset status.

### Video sequence structure (model: `video/donghua-crimson-dragon-32-second-sequence.md`)
- Format header: aspect ratio, clip count, duration per clip, continuity rules (which reference images/characters repeat across clips).
- One section per clip with timestamp range, the prompt, and an **Avoid** line.
- Editing notes: clip order, transition points, sound design, fallbacks for weak continuity.

### Prompt writing rules
- Build image prompts from the six steps in `frameworks/six-step-image-prompt.md`: Subject → Appearance → Environment → Camera → Lighting/Mood → Avoid.
- Build motion prompts from `frameworks/six-step-image-to-video-motion.md`: Start/Preserve → Character Motion → Secondary Motion → Environment Motion → Camera Motion → Avoid. Principle: **micro-motion + one camera move**.
- Always state aspect ratio / platform format (4:5 feed, 9:16 reel, 16:9 banner, 2:3 pin).
- Always end with what to avoid: morphing, distortion, extra limbs, text, watermark, cuts.
- Keep prompts controlled. Add words only when they address an observed failure.
- Never claim a prompt produced a specific supplied image — label recipes as "prompt study" or starting points.
- Negative prompts are optional and model-dependent; note that exclusions may need to become natural-language instructions.

### Strategy files (model: `strategy/content-strategy.md`)
- Keep the `_Last updated: YYYY-MM-DD_` line current.
- Data snapshots are dated and immutable — add a new snapshot rather than editing old numbers.
- Findings are numbered; each names the action it implies.

## Git workflow
- Small, focused commits. Markdown-only diffs are normal here.
- Branch names describe the work: `collection/<piece-slug>`, `fix/<what>`, or an Arena session branch.
- Work lands in `main` through pull requests (see history: PRs are merged into `main`).
- Keep generated binaries out of git unless they are deliverables (e.g. `landing-page-update/images/`). Optimize images before committing.

## When refining prompts (humans and agents alike)
Follow the practice rule from `frameworks/six-step-image-prompt.md`:
1. Identify what worked.
2. Identify the biggest failure.
3. Determine which section controls that failure.
4. Change only that section.
5. Generate again and compare.
