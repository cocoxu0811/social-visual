# Production Loop

## Task Folder Isolation (hard)

Every task creates a fresh folder:

```
~/Desktop/YYYYMMDD-HHMM-<产品名或类别>/
├── instagram/
│   ├── feed/
│   ├── carousel/
│   └── story/
├── facebook/feed/
├── tiktok/vertical/
├── threads/feed/
├── x/feed/
├── 记录/
│   ├── approval-table.md
│   ├── prompts.md
│   └── contact-sheets/
└── 验证报告.md
```

Never write new outputs into a folder containing files from a previous task.

## Generation Rules

- One prompt per final image
- Independent model-native generation per asset
- No local text overlay, compositing, or layout repair on finals
- Contact sheets are review artifacts only — not deliverables

## Prompt Structure (per asset)

Each prompt must include:

1. Platform + exact pixel size
2. Scroll-Stop or Picture Solo statement
3. Visual DNA tokens (light, temperature, density)
4. Color palette hex values
5. Composition (fill/breathe, subject placement)
6. Product exposure rule
7. Product accuracy lock from white-bg reference
8. Negative: no icons, no copied reference scene, no off-brand colors
9. On-image text (if any) — exact words, placement, ≤20% rule

## Validation Checklist (per asset)

- [ ] Correct platform size and ratio
- [ ] Scroll-Stop / Picture Solo pass
- [ ] Product shape/color matches source
- [ ] No icon-grid selling points
- [ ] sRGB-safe colors
- [ ] Mobile thumbnail legibility (heroes)
- [ ] Text ≤20% (carousel slides)

## Set-Level Validation

- [ ] ≥8 distinct main visuals across 11 assets
- [ ] ≥4 distinct visuals in IG carousel
- [ ] ≤40% share same reference scene family
- [ ] Caption hooks drafted for all feed posts
- [ ] No invented claims

## Regeneration

If validation fails:

1. Identify failing gate
2. Revise prompt (one variable at a time when A/B learning)
3. Regenerate only failed assets
4. Log change in `验证报告.md`

## Approval Table Template

| # | Asset | Platform | Size | Format | Scroll-Stop Statement | Composition | Product | Scene | Caption Hook |
|---|-------|----------|------|--------|---------------------|-------------|---------|-------|--------------|
| 01 | Feed hero | IG | 1080×1350 | Static hero | ... | Fill | Full | Studio/lifestyle | ... |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Output this table and wait for user approval before prompts or generation.
