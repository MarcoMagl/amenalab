# DESIGN.md — Amena'lab

> **Domain: TBD.** A dedicated domain will be bought for Amena'lab (it will
> *not* be `amenalab.eu`, which is the mother company's site). Until then the
> canonical / OG / structured-data URLs in `index.html` point at the GitHub
> Pages placeholder — update them when the domain is purchased.

**Amena'lab** is the rentable face of the Amena'gym showroom (Mexy, FR): a
premium, fully-equipped training studio that coaches, personal trainers and
performance specialists rent by the session. It is a *separate* brand from
Amena'gym, but stays in the family.

Where Amena'gym (the parent) is bright, airy and B2B — it *sells and installs*
equipment — Amena'lab is the *experience* of that equipment in use. So the
direction inverts the parent's mood: **dark, focused, private-studio.** Think a
boutique strength studio at night, not a retail floor. Same bones as the parent
(Fraunces + DM Sans, warm-stone neutrals, hairlines not heavy shadows), but a
distinct palette and a warmer, more energetic accent so it never reads as a
duplicate.

Method: follows the `web-design-system` skill. UXKIN was **not** connected, so
the direction is chosen from the parent brand and design judgment, not live
site comparisons.

---

## Colour

Amena'lab is **dark-forward**: the near-black base comes straight from the
space's black rubber flooring and black/bronze equipment. Brass replaces green
as the *action* colour so the two sites stay clearly different, while the family
green survives as the "an Amena'gym space" signature — the visual link back to
the parent.

| Token | Light | Dark | Role |
|---|---|---|---|
| `--primary` | `#B79A5B` | `#CBB387` | primary: buttons, CTAs, key accents (brass) |
| `--primary-strong` | `#9C8248` | `#D9C39A` | hover / pressed brass |
| `--brand` | `#286955` | `#4C9B80` | family link: "an Amena'gym space" signature, subtle accents (green) |
| `--ink` | `#181A16` | `#F2F1EA` | headings / main text |
| `--text` | `#4A4D45` | `#BEBFB6` | body text |
| `--muted` | `#76796F` | `#8E9188` | secondary text |
| `--line` | `#E2DFD6` | `#2B2E28` | hairlines, dividers |
| `--bg` | `#F5F4EE` | `#121412` | page background (dark is the signature look) |
| `--surface` | `#EBE9E0` | `#171916` | alt sections, cards |

Neutrals stay warm stone (shared DNA), never grey. Text contrast ≥ 4.5:1.
Brass is the only warm spark; green appears sparingly so the family link reads
without competing.

## Typography

Same pairing as the parent, reused deliberately:

- **Display: Fraunces** (serif) — headings only, used with restraint.
- **Body / UI: DM Sans** — clean, warm, 16px+.

Scale (fluid via `clamp` on the large sizes):

| Name | Size | Use |
|---|---|---|
| `xs` | 0.8125rem | kickers, labels, uppercase microcopy |
| `sm` | 0.9375rem | nav, footer, captions |
| `base` | 1.0625rem | body (lines 60–72 chars) |
| `md` | 1.25rem | lead paragraphs, card text |
| `lg` | 1.5rem | card titles |
| `xl` | 1.875rem | H3 |
| `2xl` | 2.5rem | section H2 |
| `3xl` | 3.25rem | feature display |
| `4xl` | clamp(2.6rem, 6vw, 4rem) | hero H1 |

Headings Fraunces 400/500 (calm, not shouty), 600 for emphasis. Body DM Sans
400, 600 for emphasis.

## Spacing

8-based scale: `0.5 / 1 / 1.5 / 2 / 3 / 4.5 / 7.5rem`. Generous section padding
(`clamp(5rem, 10vw, 8rem)`) keeps it calm. Content width `1040px` — a touch
narrower than the parent for a more contained, single-offer landing feel.

## Shape & depth

One radius scale: `6px` (buttons, cards). No heavy shadows — premium reads as
hairlines and space. One very soft shadow, hover only.

## Components

- **Buttons**: primary (brass fill), outline (brass hairline), ghost (stone
  hairline on dark). No hover lift — colour change only, for calm.
- **Kicker**: uppercase, letter-spaced, brass, with a short brass rule.
- **Cards**: minimal — brass number or icon, title, text, hairline.
- **Nav / footer**: quiet, plenty of space; footer carries the "an Amena'gym
  space" signature in family green.

## Imagery

Real showroom photography only. Hero is the one dark, dramatic shot; the rest
are calm and composed. No invented imagery, no stock.
