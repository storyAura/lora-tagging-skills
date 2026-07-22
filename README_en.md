# LoRA Tagging Skills

[中文](README.md)

Two Agent Skills (standard `SKILL.md` format) for **character LoRA dataset tagging**:

| Skill | Purpose |
|---|---|
| [`character-tag-auditor`](character-tag-auditor/SKILL.md) | Audits every booru tag of a dataset against one locked trigger word and one visual reference image, returning a `keep / delete / replace / uncertain` decision per tag plus the character's core prompt. Supports single-character and dual-character (merged) datasets. |
| [`prompt-pyramid`](prompt-pyramid/SKILL.md) | Reorders a messy pile of booru tags into **one clean prompt line sorted as a visual-weight pyramid** (trigger → subject count → eyes/hair → head detail → torso outer-to-inner → legs → feet), with dedup and purification (artist strings, fluff descriptors, weights). |

Both files are the production prompts behind the "Character tag audit" feature of [BooruDatasetTagManager+](https://github.com/storyAura/BooruDatasetTagManagerPlus) (BDTM+). This repository is their standalone home: use them inside BDTM+ out of the box, drop them into Claude Code, or embed them in any LLM pipeline that accepts a system prompt.

## Problems they solve

The usual dirty data when cleaning a character LoRA dataset:

- **Generic + fragment duplicates**: `hat` + `white headwear` are the same hat → normalize to `white hat`; `skirt` + `bikini skirt` → `pink skirt`.
- **Color-less garment tags**: the reference clearly shows the color but the tag is bare `jacket` / `boots` → replace with `black jacket` / `black boots`, even when that colored tag never existed in the inventory.
- **Hairstyle fragments**: `twintails`, `twin braids`, `low twintails` all present → keep only the visually confirmed, most specific form.
- **Hair colors swallowed by generic terms**: replacements like `white hair → colored hair / multicolored hair` are forbidden — the concrete color anchors the hair block; structure terms such as `multicolored hair` are kept only when the reference confirms two or more distinct hair colors, always alongside the concrete color tags.
- **Non-core detail in sparse mode**: `bangs`, `hair between eyes`, `ahoge`, `mole under eye`, frills/plaid/material tags — deleted or kept according to sparse/full rules.
- **Deletion protection**: trigger words, actions, poses, expressions, scenes, composition, quality and ordinary objects are protected — the AI may never delete them; only a human reviewer can override.
- **Multi-person contamination**: another character's hair color and subject-count tags (`2girls`, `multiple girls`) stay in the dataset files but never enter the locked character's prompt.
- **Merged multi-character datasets** (dual audit): each image is attributed by trigger word (primary) or repeat folder (fallback); the same `skirt` becomes `pink skirt` in character A's images and `blue skirt` in B's; on shared images conflicting replacements keep the original tag and the caller injects `2girls, multiple girls` (or `1girl, 1boy`) deterministically.

## Usage

### 1. Claude Code

```bash
# personal skills (available everywhere)
cp -r character-tag-auditor prompt-pyramid ~/.claude/skills/

# or project skills
cp -r character-tag-auditor prompt-pyramid <your-project>/.claude/skills/
```

Then just ask: "clean up this tag list into a prompt" (prompt-pyramid), or paste a tag inventory plus a reference image and ask for audit decisions (character-tag-auditor).

### 2. BooruDatasetTagManager+ (native integration)

BDTM+ injects both SKILL.md files into the audit request's system prompt: menu **Test → Character tag audit**, pick the trigger word, reference image and sparse/full style, and run the two-stage text-screening → visual-review pipeline. Dual mode adds a second trigger, genders and repeat-folder attribution.

### 3. Your own LLM pipeline

Concatenate both SKILL.md bodies into the system prompt and require strict JSON:

```json
{"tags":[{"tag":"original tag","decision":"keep|delete|replace|uncertain",
  "replacement_tag":"one target, replace only",
  "category":"identity|hair|eyes|face|body|clothing|footwear|legwear|wearable_accessory|action|pose|expression|scene|composition|quality|object|other",
  "reason":"short evidence","include_in_prompt":true,"prompt_order":3}]}
```

The caller must validate: every input tag appears exactly once, replacement targets are legal (non-empty, differ from source, no commas/linebreaks), no replacement chains/cycles, and AI delete/replace on protected categories is forced back to keep. BDTM+'s `CharacterTagAuditResponseParser` is a reference implementation.

## Examples

Full step-by-step walkthroughs live in [`examples/`](examples/):

- [Single-character sparse audit](examples/single-character-audit.md) — from 26 raw tags to a 12-tag core prompt (normalization, deletion, protection, pyramid ordering).
- [Dual-character dataset audit](examples/dual-character-audit.md) — trigger/folder attribution, per-character replacement of shared tag names, `2girls, multiple girls` injection on shared images, conflict → keep original.
- [prompt-pyramid ordering](examples/prompt-pyramid.md) — before/after of a scattered tag dump.

### Target shape (reference sparse prompts)

```
lynae (peppermint) (wuthering waves), 1girl, solo, purple eyes, blonde hair, very long hair, low twintails, hair flower, earrings, white choker, black necklace, white cropped shirt, blue bikini, blue denim shorts, bracelet, white thigh strap
alf \(silver palace\), 1girl, blue eyes, pink hair, hair ribbon, cable tail, white maid apron, black skirt, red bowtie, bandolier, thigh strap, white pantyhose, high heels
promeia \(zenless zone zero\), 1girl, purple eyes, purple hair, short hair, low ponytail, black leotard, black cape, jewelry, black thighhighs, thigh boots
```

A good sparse prompt is typically 8–16 tags: trigger first, one most-specific visually confirmed tag per feature slot, no quality/pose/scene tags.

## Layout

```
character-tag-auditor/SKILL.md   # audit rules (decisions, category boundary, sparse/full, dual mode, output safety)
prompt-pyramid/SKILL.md          # six-tier pyramid ordering + purification + character-audit mode
prompt-pyramid/evals/evals.json  # regression cases for prompt-pyramid
examples/                        # three full walkthroughs
```

## License

MIT, see [LICENSE](LICENSE). The authoritative copies of both SKILL.md files evolve inside BDTM+ (locked by source-guard tests there); this repository tracks its releases.
