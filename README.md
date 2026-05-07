# Halcyon — Vulnerability Assessment Landing Page

A fully animated, single-page marketing website for **Halcyon**, a continuous vulnerability assessment platform built for engineering teams.

Live site → **[kishore37sk.github.io/halcyon-landing](https://kishore37sk.github.io/halcyon-landing/)**

---

## Preview

![Halcyon Landing Page](https://kishore37sk.github.io/halcyon-landing/)

---

## Features

- **Zero build tools** — pure HTML, CSS, and vanilla JS. Open `index.html` directly in any browser.
- **GSAP ScrollTrigger animations** — every section animates in as you scroll.
- **Animated SVG chart** — noise vs. triaged findings line chart draws on scroll entry.
- **Horizontal card scroller** — capabilities cards with drag-to-scroll, scroll snap, arrow navigation, and a live progress bar.
- **Count-up stats** — numbers animate from zero when scrolled into view.
- **Terminal typing effect** — character-by-character CLI output animation in the contact section.
- **Sticky glassmorphism nav** — nav bar gains blur + transparency after scrolling past the hero.
- **Live clocks** — real-time Berlin and SF timestamps in the utility bar.
- **Ambient grid background** — slowly drifting CSS grid with parallax on scroll.
- **Fully responsive** — adapts from desktop down to mobile.

---

## Tech Stack

| Layer | What's used |
|-------|-------------|
| Markup | Semantic HTML5 |
| Styles | CSS custom properties, CSS Grid, Flexbox, keyframe animations |
| Animations | [GSAP 3](https://gsap.com/) + ScrollTrigger plugin |
| Fonts | Inter, JetBrains Mono (Google Fonts) |
| Hosting | GitHub Pages |

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/Kishore37sk/halcyon-landing.git

# Open in browser — no install step needed
open index.html
```

---

## Project Structure

```
halcyon-landing/
├── index.html      # Complete single-page website
└── README.md
```

The original design system prototypes (React JSX artboards) that this site was built from live in the `/src` branch of this repo.

---

## Design

Dark monochrome aesthetic with a single **amber accent** (`#e8b54a`). Inspired by data-dense developer tooling UIs — architectural hairlines, monospace typography (JetBrains Mono), and a CRT-flavoured chart component.

**Color palette**

| Token | Value | Usage |
|-------|-------|-------|
| `--ink` | `#eaeaea` | Primary text |
| `--dim` | `rgba(234,234,234,.55)` | Secondary text |
| `--faint` | `rgba(234,234,234,.28)` | Labels, metadata |
| `--surface` | `#0a0c0d` | Page background |
| `--accent` | `#e8b54a` | Warning amber — used sparingly |

---

## License

MIT © 2026 Halcyon Security, Ltd.
