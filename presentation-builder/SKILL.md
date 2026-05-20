---
name: presentation-builder
description: Build a 16:9 HTML slide deck in Jerah Reeves's personal design system — soft blue→yellow gradient background, white "floating stage" card, Inter + Cormorant Garamond italic accents, keyboard navigation. Use whenever the user asks to create a presentation, slide deck, talk, lecture slides, or pitch deck and hasn't specified a different tool (PowerPoint, Google Slides, Keynote).
---

# Presentation Builder

Build a single self-contained HTML file that renders a 16:9 slide deck in the Reeves design system.

## When to use

Trigger on: "build a deck", "make a presentation", "create slides", "lecture deck", "pitch deck", "talk slides" — anything where the user wants a presentation and hasn't explicitly asked for a different format. If they ask for `.pptx`, `.key`, or Google Slides, don't use this skill.

## Workflow

1. **Gather inputs from the user** (only ask for what isn't obvious):
   - **Topic / title**
   - **Raw content** — bullets, talking points, or prose per slide
   - **Slide count** (default 5 if unspecified)
   - **Term override** (optional) — e.g. `"March 2026"`, `"v2.1"`, or `"none"` to hide. If omitted, the deck auto-fills the current season+year.
   - **Output directory** — default to the current working directory; filename `deck.html` unless the user names it.

2. **Copy the template** — use `template.html` from this skill's directory as the starting point. Copy the `assets/headshot.png` next to the output file so the `<img src="headshot.png">` reference resolves.

3. **Plan slide layouts** — don't use the same layout twice in a row. The template ships with five layout classes (see "Layouts" below). Pick the one whose structure matches the content of each slide.

4. **Fill the content** — replace placeholder text with real content from the user. Keep each slide to one idea. Be ruthless about trimming filler; this is a teaching/editorial system, not a wall-of-text system.

5. **Apply accent italics** — wrap one or two keywords per slide in `<span class="accent">…</span>`. Use Cormorant italic for the *one word* that carries the emotional or editorial weight of the slide (never more than ~15% of the visible text). Good candidates: the noun the slide hinges on, a verb like "harness" or "reframe", a pull-quote keyword.

6. **Set the term** — if the user gave an override, add `<script>window.DECK_TERM = "…"</script>` *before* the closing `</body>` tag. Otherwise leave the auto-date logic alone.

7. **Verify** — open the file, tab through with the arrow keys, check that no card overflows and no line gets orphaned badly.

## Design system (authoritative)

Do not deviate from these. They're the brand.

### Canvas
- **Aspect**: 16:9, rendered on a fixed 1920×1080 stage scaled to viewport via JS.
- **Background**: soft tinted 135° gradient, `linear-gradient(135deg, #b7d3ef 0%, #eef0f0 50%, #f6e4b4 100%)`. Do not use the vivid `#007bff → #ffc107` version here — that's the brand's raw gradient, not the slide-backdrop variant.
- **Floating card**: white, `border-radius: 32px`, `box-shadow: 0 10px 30px rgba(0,0,0,0.1)`, 40px outer margin, 96px/112px inner padding. One card per slide, no exceptions.

### Typography
- **Primary**: Inter. H1 700/120px (156px on title slide). H2 700/76px. H3 600/40px. Body 300/26px.
- **Accent**: Cormorant Garamond italic 500. For emphasis keywords, pull quotes, example quotes under steps, and numbered step indices.
- **Tracking**: Inter `-0.042em`, Cormorant `-0.049em`. These are defined as `--track-inter` and `--track-cormorant` CSS variables and applied globally. Don't change them.
- **Eyebrow label**: Inter 600/14px, `letter-spacing: 0.18em`, uppercase, colored `--blue`. Every slide gets one.

### Color
- **Blue** `#007bff` — primary, eyebrow color, "bug/accuracy" column accent, step numbers.
- **Yellow** `#ffc107` — accent, "muse/exploration" column accent, bullet highlights.
- **Ink** `#2b2b2b` — all primary text.
- **Ink-soft** `#6b6b6b` — subheads, captions, attribution.
- **Background surfaces** — cards inside cards (comparison columns, step cards) use `#fafbfc` with a 1px `rgba(0,0,0,0.06)` border.

### Persistent elements
- **Bottom-right attribution** on every slide: circular headshot (40px) + `@jerahreeves` text. Don't omit.
- **Nav pill** (fixed, bottom-center): prev · `1 / N` · next · fullscreen. Auto-hides after 2.5s idle. Keyboard: `←` `→` `Space` `Home` `End` `F`.

### What's banned
- **No hand-drawn marks**, circles, arrows, doodles, or scribble overlays. Removed deliberately.
- **No hover animations or card lifts** — the deck is a presentation surface, not a web page.
- **No fade-in or word-by-word text animations in the default output.** The template ships static. The user can add motion on the backend if they want.
- **No gradient bars/strips across the card edge** (e.g. a colored top border spanning the width). The card is pure white — color only appears via the `border-top` on interior cards (bug/muse columns).
- **No photos on the title slide.** Text is the focus.

## Layouts

The template provides these slide classes — use them in whatever mix the content demands.

| Class | Use for | Structure |
| --- | --- | --- |
| `.slide-title` | Opening slide | Oversized H1 (156px), eyebrow top, "Name · Term" bottom. No photo. |
| `.slide-def` | Single large idea, definition, or framing | Eyebrow + large H1 + optional `<p class="sub">` subtext. Left-aligned. |
| `.slide-quote` | Pull quote, reframe, one-liner | Centered Cormorant italic blockquote at 136px. Use sparingly — one per deck max. |
| `.slide-compare` | Two-column comparison | Header + two `.col` cards. Use `.col.bug` (blue) for "don't / when X" and `.col.muse` (yellow) for "do / when Y". 3 bullets per side, one `.kicker` line with a Cormorant accent. |
| `.slide-steps` | 3-step walkthrough | Header + three `.step` cards in a row. Each has a Cormorant-italic number (`01`, `02`, `03`), a statement h3, a short `<p>` explanation, and a Cormorant-italic example quote. |

Extend these if a slide needs something different, but keep the typography scale, spacing, and color tokens consistent.

## Auto-date logic

The title footer includes a `<span data-date></span>`. On load, a tiny script:

- Fills in `"Spring 2026"`-style text from today's date (Dec–Feb: Winter, Mar–May: Spring, Jun–Aug: Summer, Sep–Nov: Fall; December rolls to next year).
- If the user sets `window.DECK_TERM = "March 2026"` before the script runs, that wins.
- If they set `window.DECK_TERM = "none"`, the element is removed entirely.

## Content rules

- **One idea per slide.** If you're writing more than one sentence of body copy, ask whether it should be split.
- **Cut filler.** "In this section we will discuss" → delete. Go straight to the idea.
- **Sentence case** for everything except the eyebrow (which is uppercase with wide tracking).
- **Prefer concrete examples** over abstractions. The step-card example quotes are deliberately specific ("Give me five plausible-but-fake names for this startup") — mimic that specificity elsewhere.
- **Audience**: default is college students / non-technical learners. Tone is clear, modern, educator-led, not hype-driven. Never use "Elevate", "Unleash", "Seamless", "Next-Gen".
- **Title case on every header is banned.** Sentence case only.

## Verification checklist before handing back

- [ ] File opens and renders the first slide (title) on load.
- [ ] Arrow keys and `Space` navigate forward; `←` and `Home`/`End` work.
- [ ] Every slide has the bottom-right `@jerahreeves` attribution.
- [ ] Term in the title footer reflects either the current season/year or the user's override.
- [ ] No text overflows the card; no list item breaks awkwardly.
- [ ] At least one Cormorant italic accent appears per slide, but never dominates.
- [ ] `headshot.png` is sitting next to the HTML file.

## Files in this skill

- `template.html` — the base HTML with five placeholder slides. Copy, fill, save.
- `assets/headshot.png` — circular avatar for the attribution. Copy to the output directory.
- `brand-rules.md` — the raw brand guidelines and layout rules (reference only; SKILL.md above is the source of truth).
