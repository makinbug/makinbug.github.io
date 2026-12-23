# Makin'Bug style guide

Stage 5, 30 Oct 2026. The styles live in `assets/css/custom.css`. This page says why they look the way they do.

The home page has a new look since Stage 11. See "Home page" below. The other sections still describe the other pages, until Stage 12 brings them in line.

## Home page (Stage 11, 23 Dec 2026)

Adi's choice: warm, soft and quiet, with large photos of real work. No outlines, no coloured blocks and no red buttons.

| Part | Style |
| --- | --- |
| Page | Paper `#faf9f5` |
| Buttons and boxes | `#e6e3da`. Buttons go to `#d6d3c9` when you point at them |
| Text | `#2b2521`. Quiet text uses `#5e554c` |
| Logo red `#8d0100` | The logo, the current page in the menu, links you point at, and the keyboard focus ring |
| Headings | Gelasio, regular weight. 40px to 76px for the headline, 34px to 52px for sections |
| Other text | MB Text, 20px |
| Round corners | 24px for photos and boxes, 16px for buttons |
| Space between sections | 88px on the phone, 128px on the laptop |

- Links have no underline. The three services have no arrow or button: the whole block, with its photo, is the link.
- **MB Text** is Carlito, cut down to the letters we use so it loads fast. Its licence keeps the name "Carlito" for unchanged files, so our copy has its own name. Both fonts are open source (SIL Open Font License). The licence files are in `static/fonts/`.
- The words and photo names are in `content/_index.md`.
- Text contrast passes WCAG 2.2 level AA. The lowest is quiet text on a box, 5.7 to 1.
- "Skip to content" is on every page. It shows only when a keyboard user reaches it.

## What Adi asked for

- A calm, warm look like claude.ai: off-white page, serif headings, plain sans text, lots of space.
- A bit of colour on some things, like mistral.ai, but in softer shades.
- One dark red only, for the logo, buttons, links and small marks (30 Oct 2026).
- The same colours and fonts on the phone and the laptop.
- Light theme only. No dark theme.
- The old Duda look does not matter.

We take the mood from those sites, not their logos, artwork or layouts.

## Colours

| Name | Hex | Use |
| --- | --- | --- |
| Paper | `#faf9f5` | Page background |
| Sand | `#f0eee6` | Header line, cards, alternate bands, footer |
| Ink | `#1f1e1d` | Headings and main text. Muted text uses `#5e5d59` |
| Logo red | `#8d0100` | From Adi's long logo. The logo, icons, buttons, links and small marks. Hover `#6e0100` |
| Soft amber | `#f4c96b` | Colour blocks and accents |
| Soft coral | `#ee9b80` | Colour blocks and accents |

Card tints (the same colours, much lighter): amber `#fbeccb`, coral `#f9dfd3`, red `#eddbd8`.

The site uses one red only. Don't bring back the brighter red from the square logo.

All text and background pairs pass WCAG AA contrast (4.5 to 1 or better). Logo red on Paper is 9.3 to 1. White on Logo red is 9.8 to 1. Muted text on the red tint is 4.9 to 1. Never put text on Soft amber or Soft coral at full strength; use the tints.

## Fonts

Both are free, under the SIL Open Font License, and served from `static/fonts/`. Nothing loads from Google Fonts.

- **Source Serif 4** for headings, weight 500 to 600. Close to the serif on claude.ai.
- **Inter** for all other text, weight 400, and 600 for bold.

Sizes (phone, then laptop):

| Text | Size | Line height |
| --- | --- | --- |
| Home headline | 40px, 64px | 1.1 |
| Page title | 34px, 48px | 1.15 |
| Section heading (h2) | 26px, 32px | 1.25 |
| Card heading (h3) | 20px | 1.3 |
| Body | 17px, 18px | 1.6 |
| Small text | 15px | 1.5 |

## Spacing

- Base step is 8px. Use 8, 16, 24, 32, 48, 64, 96.
- Text column: at most 42rem (about 70 characters a line).
- Wide content (cards, products, gallery): at most 72rem.
- Side margin: 20px on the phone, 32px on the laptop.
- Space between page sections: 64px on the phone, 96px on the laptop.

## Buttons

- Main button: Logo red, white text, 8px round corners, 12px by 20px padding, weight 600. Hover goes to `#6e0100`.
- Second button: no fill, Ink text, 1px line in `#d6d3c9`, same shape. Hover fills with Sand.
- The eBay button is always the main button. On the Made to Order page its text is always "Buy on eBay".
- Every link and button shows a 2px Logo red focus ring for keyboard users.

## Cards

- Background: a tint or white, 12px round corners, 24px padding, no shadow.
- Service cards and section cards take a tint in turn: amber, coral, red.
- Review cards: Sand, with a 4px Soft coral or Soft amber line at the top.
- Product rows: white with a 1px line in `#e6e3da`.

## Colour blocks

A row of stepped soft blocks (amber, coral, a small red one) sits above the footer on every page except the home page. They are pure CSS, so they cost nothing to load. This is the one bold touch. Don't add more.

## Logo and icons

- `static/img/logo.png`: the long logo in Logo red, 96px tall, on a clear background. Shown 40px tall on the laptop, 32px on the phone.
- `static/favicon.ico`, `static/favicon-32.png`: browser tab icon, in Logo red.
- `static/apple-touch-icon.png`: icon for a phone home screen, in Logo red on Paper.
- `static/img/icon.png`: the icon alone in Logo red, 160px, on a clear background. Used in the footer.
