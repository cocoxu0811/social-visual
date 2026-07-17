---
name: social-visual
description: >-
  Plans and generates social media product visuals from white-background product
  image(s) and reference image(s) for Instagram, Facebook, TikTok, Threads, and
  X. Includes platform-native specs, engagement-format routing, visual DNA,
  composition/framing rules, caption planning, unified approval, and optional
  image generation. Use when the user asks for social media product images,
  Instagram carousel, TikTok cover, feed posts, campaign visuals, or turns
  product photos plus references into platform-ready creative plans or images.
---

# Social Visual

## Overview

Create social-media product visual systems from white-background product image(s), reference image(s), and optional product/campaign facts. Default deliverable: **11 platform-native assets** across Instagram, Facebook, TikTok, Threads, and X — planned together, reviewed once, then prompted or generated.

References supply **visual language**, not copied scenes. Product images are **source of truth** for shape, color, material, and branding. Social goals (stop-scroll, save, share, click) decide format and composition — not e-commerce detail-page logic.

## When To Use

Use when the user asks to:

- Plan or generate **social media product images** for Instagram, Facebook, TikTok, Threads, or X.
- Turn **white-background product photos + reference images** into feed posts, carousels, stories, or vertical stills.
- Build **caption + visual plans** for a product launch or recurring social content.
- Create reusable **social visual prompts** from product facts and references.

If the user requests only one platform or one image, still apply input routing, reference DNA, platform specs, composition, and proof rules for that deliverable.

## Default Deliverable Set (11 Assets)

Plan all assets together unless the user narrows scope.

| # | Asset | Platform | Size | Role |
|---|-------|----------|------|------|
| 01 | Feed hero | Instagram | 1080×1350 (4:5) | Scroll-stopper + primary hook |
| 02–06 | Carousel slides 1–5 | Instagram | 1080×1350 (4:5) | Product story / proof sequence |
| 07 | Story / Reel cover | Instagram | 1080×1920 (9:16) | Vertical discovery surface |
| 08 | Feed post | Facebook | 1080×1080 (1:1) | Feed clarity + shareability |
| 09 | Vertical still | TikTok | 1080×1920 (9:16) | Cover / in-feed stop-scroll |
| 10 | Feed post | Threads | 1080×1350 (4:5) | Conversation-oriented product post |
| 11 | Feed image | X | 1600×900 (16:9) | Timeline impact + thread header option |

Optional expansions (only when requested): IG carousel 8–10 slides, Facebook link preview, X thread cards, paid ad sizes. See `references/platform-specs.md`.

## Workflow

1. **Inspect inputs** — Classify product images, reference images, and documents. Route with `references/input-routing.md`.
2. **Clarify campaign intent** — If no facts provided, ask once for: product name, key benefit, audience, campaign goal (awareness / engagement / traffic / conversion), brand colors, and any mandatory copy or offers.
3. **Map engagement angles** — Build a scroll/save/share angle map: category anxieties, desired outcomes, use moments, objections, and what visual evidence proves each point. See `references/input-routing.md`.
4. **Extract visual DNA** — From strongest reference(s), extract set-level language: light behavior, typography attitude, density rhythm, commercial temperature, motion feel. **Do not inherit reference scene elements by default.** See `references/visual-dna.md`.
5. **Build color system** — User brand colors first; else product identity colors. Reference colors only as organization logic. See `references/color-adaptation.md`.
6. **Route formats per platform** — Assign each asset a content format and engagement job using `references/content-formats.md` and `references/platform-specs.md`.
7. **Plan composition per asset** — For each image, decide intent, fill-vs-breathe, subject placement, and product exposure using `references/composition-framing.md`.
8. **Write Scroll-Stop Statement** — Before any prompt, one sentence per asset: what the image shows and what it makes the viewer feel or do when copy is hidden. Gate with `references/visual-proof-grammar.md`.
9. **Plan captions** — Draft platform-native captions (hook line, body, CTA, hashtag notes) with `references/caption-voice.md`. Captions are planned with visuals, not afterthoughts.
10. **Unified approval gate (mandatory)** — Output ONE table covering all 11 assets: scroll-stop statement, format, platform, size, composition choice, product exposure, scene setting, draft caption hook. User approves or edits before prompts or generation. Skip only if user explicitly says skip review.
11. **Generate (optional)** — Write one prompt per asset; generate, validate, regenerate per `references/production-loop.md`.

## Direct Generation Contract

When the user asks for actual image deliverables:

- **Create a task folder first** at `~/Desktop/YYYYMMDD-HHMM-<产品名或类别>/`. All outputs live only in this folder.
- Save by platform subfolders:
  - `instagram/feed/01-hero.png`
  - `instagram/carousel/01.png` … `05.png`
  - `instagram/story/01.png`
  - `facebook/feed/01.png`
  - `tiktok/vertical/01.png`
  - `threads/feed/01.png`
  - `x/feed/01.png`
- Save planning artifacts to `记录/` and validation to `验证报告.md`.
- Generate each asset as an independent model-native image.
- Do not use local compositing, text overlay, or layout repair on final deliverables.
- Validate each file and the full set before reporting completion.

## Non-Negotiable Rules

### Product & reference
- **Product accuracy outranks reference style.**
- White-background product image is source of truth for product shape, color, material, label, and proportions.
- **Reference is language, not scene** — inherit light, typography attitude, density, temperature, rhythm. Do NOT copy specific locations, fabrics, surfaces, or background textures. Reference scene elements may appear in at most **40%** of outputs (social allows more lifestyle than e-commerce; still enforce variety).
- Do not copy reference brands, people, logos, prices, or claims.

### Social-native hard rules
- **Mobile-first** — Design for small screens: bold legible type, high contrast, vertical priority (4:5 and 9:16).
- **Platform-native specs** — Every asset must match `references/platform-specs.md`. Never mix aspect ratios inside one carousel.
- **Intent before composition** — Every asset answers: why this image, what should the viewer feel, what action follows? See Packshot intent rule in `references/composition-framing.md`.
- **Scroll-Stop Test (hard gate)** — Cover every asset: "At thumbnail size, this image still communicates [promise]." If not, redesign before prompting.
- **One idea per carousel slide** — Flashcard principle; split overloaded slides.
- **Carousel text ≤20% canvas** — Visual dominates; text anchors only.
- **Carousel diversity** — 5 IG slides must use ≥4 distinct main visuals (scene + subject + composition family).
- **Fill vs breathe by role** — Hero/packshot may fill frame; lifestyle/story assets must breathe. See `references/composition-framing.md`.
- **Engagement goal drives format** — Saves → checklist/carousel/tutorial; shares → relatable lifestyle or bold hook; traffic → clear CTA frame.

### Copy & claims
- **Caption voice is social, not spec-sheet** — Write from the audience perspective. Ban manufacturer voice ("采用XX技术", "本产品具有XX功能"). See `references/caption-voice.md`.
- **No decorative icon grids** — No checkmarks, lightning, shield rows, ingredient bubbles, or feature pictogram systems as the main visual proof.
- **No invented claims** — No fake prices, certifications, ratings, medical effects, or unsupported performance.

### Process
- **Unified approval gate** — All 11 assets + caption hooks reviewed together before generation.
- **Task folder isolation** — Fresh folder per task; never write into a previous task folder.
- **Set-level diversity** — 11 assets must use ≥8 distinct main visuals across the set.

## Output Shape

### Plan-only (default when not generating)

1. Input and reference role analysis
2. Campaign intent + engagement angle map
3. Set-level visual DNA + color system
4. Platform format routing summary
5. **Unified approval table** (11 rows: asset, platform, size, scroll-stop statement, composition, product exposure, caption hook)
6. Generation prompts for requested assets
7. Optional: posting notes (best times, hashtag strategy, A/B variants)

### Direct generation

1. Output unified approval table; wait for approval unless skipped
2. Brief planning summary
3. Generate and save independent final images into task folder
4. Validation report + regeneration notes

## References

Read only what the task needs:

| File | Purpose |
|------|---------|
| `references/input-routing.md` | Product facts, campaign goals, engagement angle map |
| `references/reference-analysis.md` | Image roles, reference transfer, product-use plausibility |
| `references/visual-dna.md` | Set consistency, diversity thresholds, reference-as-language |
| `references/color-adaptation.md` | Brand/product-first color system |
| `references/platform-specs.md` | IG / FB / TikTok / Threads / X sizes and constraints |
| `references/content-formats.md` | Format library mapped to Sprinklr + platform behavior |
| `references/composition-framing.md` | Intent, fill/breathe, thirds, movement space (Packshot) |
| `references/visual-proof-grammar.md` | Scroll-Stop Test, product presence, no-icon rule |
| `references/caption-voice.md` | Hook formulas, CTA, hashtag notes per platform |
| `references/instagram-carousel.md` | 5-slide blueprint, cover hook formulas, carousel rules |
| `references/production-loop.md` | Generation, validation, folder structure, iteration |
