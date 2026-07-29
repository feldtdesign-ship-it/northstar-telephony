# NorthStar Telephony

Interactive procurement dashboard for the North Star Grand Lodge vanity toll-free number
(target: **855-NTH-STAR**) and the voice platform behind it.

`index.html` is the whole thing — one self-contained page, no build step.

## What's in it

- **Selection Lab** — live keypad translator (type letters, get digits) plus a catalog of
  hospitality mnemonics.
- **Provider Intelligence** — filterable comparison of vanity brokers, UCaaS platforms,
  infrastructure carriers, and the Somos registry.
- **Procurement Blueprint** — the five phases from keyword ideation to live deployment.
- **Market Analysis** — dial-accuracy chart by toll-free prefix.
- **Compliance** — TCR SMS vetting requirements and standard fee ranges.

## Editing

All the content lives in the `<script>` block at the bottom of `index.html`:
`providers`, `mnemonics`, and `blueprintSteps` are plain arrays. Add or change entries there
and the page re-renders on load.

## Dependencies

Loaded from CDNs at runtime — the page needs an internet connection:
Tailwind CSS, Chart.js, Google Fonts (Inter).

## Deploy

Served by GitHub Pages from the `main` branch root. Push to `main` and it goes live.
