<div align="center">
  <img src="./public/images/valtor-crest.svg" alt="VALTOR Heritage Crest" width="128" />
  <br />
  <img src="./public/images/valtor-wordmark.svg" alt="VALTOR Wordmark" width="210" />

  <h1>VALTOR — V9 Aquila Luxury Automotive Flagship</h1>

  <p>
    <strong>An editorial Swiss coachbuilding showcase powered by pure ES Modules, GSAP ScrollTrigger choreography, Lenis inertial scrolling, a custom SplitText engine, and 3-layer spatial parallax at 60 FPS.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/valtor/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fvaltor-0F2B28?style=for-the-badge&labelColor=000000" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/valtor">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fvaltor-B8BDC0?style=for-the-badge&labelColor=000000" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Vite-8-000000?style=for-the-badge&logo=vite&logoColor=B8BDC0" alt="Vite 8" />
    <img src="https://img.shields.io/badge/GSAP-3.15%20ScrollTrigger-0F2B28?style=for-the-badge&logo=greensock&logoColor=FFFFFF" alt="GSAP 3.15" />
    <img src="https://img.shields.io/badge/Lenis-1.3%20Smooth%20Scroll-8C4A27?style=for-the-badge&logoColor=FFFFFF" alt="Lenis 1.3" />
    <img src="https://img.shields.io/badge/Architecture-Zero%20UI%20Framework-000000?style=for-the-badge&logoColor=B8BDC0" alt="Zero UI Framework" />
    <img src="https://img.shields.io/badge/Performance-60%20FPS-0F2B28?style=for-the-badge&labelColor=000000" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/valtor/">
    <img src="./docs/valtor-live-showcase.gif" alt="VALTOR V9 Aquila live 60 FPS scroll walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live flagship capture at 60 FPS — <a href="https://annorisfdez.github.io/valtor/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**VALTOR — V9 Aquila** is a digital flagship experience for a bespoke Geneva coachbuilder and aviation-inspired engineering house. Built with modular vanilla ES Modules, **GSAP 3.15 ScrollTrigger**, **Lenis 1.3**, and a custom zero-dependency **`SplitText`** engine, it guides visitors through an SVG stroke-drawn preloader, a full-bleed hero stage, a 3-layer parallax craft gallery, a clip-path dark cinema reveal with an interactive inline film player, a dual-axis heritage collage, a split-screen boutique carousel with a live shopping bag drawer, and a cockpit newsletter stage.

---

## What Problem It Solves

Luxury automotive and high-craft product sites often sacrifice frame rate to heavy frontend frameworks, bulky video embeds, and rigid templates that look interchangeable. **VALTOR** solves this by delivering Swiss editorial typography, multi-plane spatial depth, and interactive commerce flows inside a lightweight, framework-free motion architecture locked to **60 FPS**.

---

## Who It's For

- **Automotive brands, design ateliers, and luxury houses** seeking an editorial flagship experience that communicates precision craft.
- **Creative agencies and frontend engineers** studying practical **GSAP ScrollTrigger**, **Lenis**, **clip-path reveals**, and **zero-framework ES Module** patterns.
- **Small and medium boutique brands** looking to pair rich visual storytelling with a clean, responsive shopping bag drawer.

---

## Key Features

- **SVG Stroke Preloader & Adaptive Header:** Draws the calligraphic VALTOR wordmark with `stroke-dashoffset` before revealing an oversized parallax hero stage and an adaptive light/dark header bar.
- **Custom Zero-Dependency `SplitText` Engine:** Splits display headlines into masked lines, words, and characters for choreographed cascades and scroll-scrubbed opacity transitions.
- **3-Layer Nested Parallax Craft Gallery:** Separates outer card shift, middle frame clipping, and inner image counter-translation (`scale: 1.12 -> 1.0`) across aerospace metalwork photography.
- **Clip-Path Cinema Stage & Inline Player:** Expands `#v9-aquila` from an inset frame to a full-bleed obsidian stage housing a custom HTML5 `<canvas>` kinetic film player with timeline scrubbing, mute, and fullscreen controls.
- **Dual-Axis Heritage Collage (1896–1962):** Isolates vertical scroll transforms (`ScrollTrigger`) from 2D pointer parallax (`gsap.quickTo`) across seven archival photo tiles.
- **Split-Screen Boutique Carousel & Cart Drawer:** Cycles through four collector editions synced to a live progress bar and right-hand shopping bag drawer with quantity controls and subtotal calculation.
- **Reduced-Motion & Graceful Fallbacks:** Respects `prefers-reduced-motion` and preserves layout readability even if JavaScript animations are disabled.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Core Runtime** | Pure Vanilla ES Modules (zero UI framework overhead) |
| **Bundler & Dev Server** | Vite 8 with relative `./` base path portability |
| **Motion & Scroll** | GSAP 3.15 (`ScrollTrigger`, `quickTo`) + Lenis 1.3 locked to `gsap.ticker` |
| **Typography Engine** | Custom dependency-free `SplitText` + `Barlow Condensed`, `Inter`, `PT Serif` |
| **Interactive Media** | Inline HTML5 `<canvas>` kinetic film sequence + custom SVG brand marks |
| **Hosting** | GitHub Pages (`gh-pages` branch, zero-backend static deployment) |

---

## Live Demo

Explore the live interactive flagship here: **[https://annorisfdez.github.io/valtor/](https://annorisfdez.github.io/valtor/)**

**What to try:**
1. Watch the **SVG wordmark preloader** lift into the **V9 Aquila hero stage**, then scroll slowly to feel Lenis inertia and the 3-layer craft gallery parallax.
2. Scroll into the **dark `#v9-aquila` cinema section** and click **Play video** to test the inline HTML5 canvas film player and scrub controls.
3. Move your cursor across the **Heritage collage** to trigger dual-axis pointer depth, then browse the **Boutique carousel** and click **ADD TO BAG** to open the shopping bag drawer.

---

## How to Install & Run Locally

### Option 1 — Serve the deployed static preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/valtor.git
cd valtor
npx serve .
```

Open the local URL printed in your terminal (typically `http://localhost:3000`).

### Option 2 — Inspect the public showcase repository

```bash
git clone https://github.com/annorisfdez/valtor.git
cd valtor
```

The `main` branch hosts this documentation, the live walkthrough GIF, and all high-resolution photography and SVG assets inside `public/images/`.

---

## Key Screenshots

### Flagship Hero & Cinema Reveal

| V9 Aquila Hero Stage | Dark Feature Film Stage (`ULTRA FINES INGENII`) |
| :---: | :---: |
| <img src="./public/images/hero-v9-aquila.jpg" alt="VALTOR V9 Aquila Hero Stage" width="420" /> | <img src="./public/images/feature-obsidian-profile.jpg" alt="VALTOR Obsidian Profile Cinema Stage" width="420" /> |

### 3-Layer Parallax Craft Gallery

| Bespoke Honeycomb Mesh | Billet Turbine Tail-Lights | Milled Titanium Exhausts |
| :---: | :---: | :---: |
| <img src="./public/images/craft-intake-mesh.jpg" alt="Bespoke Honeycomb Intake Mesh" width="270" /> | <img src="./public/images/craft-turbine-lamp.jpg" alt="Billet Turbine LED Tail-Lights" width="270" /> | <img src="./public/images/craft-billet-exhaust.jpg" alt="Milled Titanium Exhausts" width="270" /> |

### Cockpit Interior & Heritage Collage

| Hand-Stitched Cognac Cockpit | Alpine Endurance Archive (1962) |
| :---: | :---: |
| <img src="./public/images/newsletter-cockpit.jpg" alt="VALTOR V9 Aquila Cockpit Interior" width="420" /> | <img src="./public/images/heritage-1962-alpine.jpg" alt="1962 Alpine Endurance Grand Tourer" width="420" /> |

---

## What I Learned Building It

- **Locking scroll and animation loops:** Running **Lenis 1.3** on `gsap.ticker` with `lagSmoothing(0)` eliminated micro-stutter between smooth scrolling and `ScrollTrigger` scrubbing.
- **Separating orthogonal transforms:** Wrapping parallax cards in nested DOM layers prevented scroll velocity transforms and mouse-driven `gsap.quickTo` coordinates from overwriting each other.
- **Building a lightweight `SplitText` utility:** Writing a small dependency-free line/word/character splitter kept the runtime footprint lean while maintaining crisp masked reveals.
- **Subpath-safe asset delivery:** Configuring relative `./` paths ensured high-resolution photography and SVG marks load cleanly on GitHub Pages subpaths.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages (`gh-pages`) with all 13 curated photographs, 2 bespoke SVG marks, interactive cinema player, and reactive shopping bag drawer.

**Planned improvements:**
- Interactive **WebGL coachwork paint and leather configurator** for the V9 Aquila.
- Multilingual **Swiss localization** (`EN`, `FR`, `DE`, `IT`) with persistent locale selection.
- Extended **boutique product detail modals** with collector edition specifications.
- Expanded **keyboard navigation** and screen-reader announcements across carousel transitions.
