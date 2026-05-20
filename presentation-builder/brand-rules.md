---
name: brand-rules
description: Raw brand and layout guidelines behind the presentation-builder skill — typography scale, color tokens, gradient specs, and the "floating stage" layout metaphor. Reference only; SKILL.md is the source of truth.
---

# Brand & Layout Rules (Reference)

SKILL.md is authoritative. This file keeps the underlying brand guidelines intact for future edits to the skill itself.

## Tone

Clear, modern, direct, useful, educator-led, not hype-driven.

## Visual personality

- Clean
- Bold
- Practical
- Slightly editorial
- High signal
- Designed for teaching slides

## Audience

- Primary: college students
- Secondary: non-technical learners

## Typography

### Primary — Inter
| Use | Weight | Size | Logic |
| --- | --- | --- | --- |
| H1–H3 | 700 / 600 | 32px+ | High contrast hierarchy |
| Subheads (H4+) | 500 | 20px+ | Balanced readability |
| Body | 400 / 300 | 16px | Optimized for long-form |

### Accent — Cormorant Garamond
- Role: emphasis, pull quotes, decorative phrases.
- Weight: 500 / 400, usually italic.
- Pair with Inter to create editorial contrast.

### Tracking
- Inter: `-0.042em`
- Cormorant: `-0.049em`

### CSS variables
```
--font-primary: 'Inter', sans-serif;
--font-accent: 'Cormorant Garamond', serif;
--weight-heading: 700;
--weight-body: 300;
--weight-accent: 500;
```

Apply `--font-primary` to all headings and body. Apply `--font-accent` to `<em>`, `span.accent`, and brand callouts.

## Color

| Token | Hex | Use |
| --- | --- | --- |
| Blue | `#007bff` | Primary, links, buttons, "bug/accuracy" accent |
| Yellow | `#ffc107` | Accent, highlights, "muse/exploration" accent |
| Ink | `#2b2b2b` | Primary text |
| Ink-soft | `#6b6b6b` | Subheads, captions |
| White | `#ffffff` | Card fill, negative space |

### Gradients
- Raw brand gradient (logos, hero surfaces): `linear-gradient(135deg, #007bff 0%, #ffc107 100%)`.
- Slide backdrop variant (softer, for the deck): `linear-gradient(135deg, #b7d3ef 0%, #eef0f0 50%, #f6e4b4 100%)`.

## Layout — "The Floating Stage"

### Environment (background)
- 135° linear gradient, soft tinted version on slide decks.
- Full viewport (`100vw` / `100vh` — on the deck, stage scales to viewport).

### Platform (the lifted white card)
| Attribute | Spec |
| --- | --- |
| Fill | `#ffffff` |
| Corner radius | 24px–40px (deck uses 32px) |
| Outer margin | 40px uniform |
| Shadow | `0 10px 30px rgba(0,0,0,0.1)` |
| Inner padding | 60px (deck uses 96px/112px for stage) |

One platform per slide — the "stage" metaphor is non-negotiable.

## Layout principles

- Strong hierarchy.
- One main idea per slide.
- Large headlines.
- Short body copy.
- Generous margins.
- 2-column layouts for comparisons.
- Step-by-step layouts for tutorials.

## Content

- Each slide has one clear job.
- Remove filler.
- Prefer concrete examples over abstractions.
- Sentence case (never title case on headers).
- Eyebrow label is the only uppercase element.
