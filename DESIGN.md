# DESIGN.md — Школа дрессировки «Клык»

## Visual Theme & Atmosphere
Field-notebook / outdoor training ground. Cool overcast daylight, paper-and-ink calm with one signal of energy. Serious, competent, outdoorsy — not cute-pet-shop.

## Color Palette & Roles
- --bg #eef0ee (cool paper gray-green, sat 4%, L94)
- --surface #ffffff → but shifted: #f7f8f6 (3-8% shift, same hue)
- --fg #14312f (deep pine-teal ink, contrast ≥ 7:1 on bg)
- --muted #5b6b68
- --border #d2d8d4
- --accent #d9531e (signal orange, band 20-35°, content-driven: agility-tunnel orange and hi-vis collar in the photo)
- --accent-on #fff7f2
- Accent used ≤3 times per viewport.

## Typography
Display: Unbounded (Cyrillic, characterful geometric sans, weight 600/700) for headlines.
Body: Onest (Cyrillic, comfortable at 16px), 400/500.
Only two families, loaded from Google Fonts with preconnect.

## Spacing & Layout
8px scale. --space-section 88px. Content max-width 1200px. Asymmetric editorial grid: text column narrower (7fr) vs image (5fr), offsets and full-bleed band. Avoid centered stacks.

## Components & Patterns
- Section headers with a mono-ish kicker line (uppercase, letterspaced, accent bar).
- Programs rendered as a "training log" table: week column + skill + duration — structural, not cards.
- One row-based price list, tabular numbers.
- Buttons: solid accent fill for primary, outline for secondary. 44px+ touch targets.
- Booking form: real Spru Forms endpoint.

## Imagery & Iconography
Three photos in img/ (hero agility field, paw on leather lead, jump over hurdle). Object-fit cover, fixed aspect ratios. No icon family — typography and rules only.

## Motion & Interaction
Two motions: hero image slow 8s scale-in and a short fade-up on the hero copy. Explicit transition properties only. prefers-reduced-motion honored. Scroll-reveal removed after the first build: it hid content when JS was slow, and the page reads fine without it.

## Voice & Tone
Короткие, конкретные фразы кинолога: факты, сроки, поведение собаки. Без сюсюканья, без «мы любим собачек».

## Anti-patterns
No paw emoji, no rounded-blob pet-shop cards, no three-icon-circle grid, no purple gradient, no Inter, no centered-everything hero, no fake testimonials with invented names/photos.

## Ship Report
Refs read: register.md, shape.md, tokens.md, aesthetics.md, anti-slop.md, generation.md, patterns.md, audit.md, checklist.md, pages/references/forms.md
Default kit: pet-care landing (cream + terracotta, terracotta blobs, rounded cards, playful sans) → shipped: cool paper gray-green ground, pine-teal ink, signal-orange accent (band 20-35°), Unbounded/Onest
Counterfactual: terracotta #C96F4A on cream #FAF5EF with Nunito-like rounded sans · differs by: cool ground vs warm cream, teal ink vs brown text, orange-amber vs terracotta-red, display geometric vs rounded
Memorable detail: программы как журнал тренировок — колонка «неделя» и отметки о прогрессе
Audit: 28/32, lowest dimension motion=2 · fingerprints: 0 · accents in first viewport: 2
Viewports: 375/768/1440 — browser CLI screenshots (fixed mobile header CTA wrap, hero crop at 768, lazy image fallbacks)
Ship: yes
