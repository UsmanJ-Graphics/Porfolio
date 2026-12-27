<p align="center"><img src="assets/banner.svg" alt="Portfolio — Usman Javed" width="100%"></p>

# Portfolio — Usman Javed

**My personal portfolio site: hand-written HTML/CSS/JS, a Three.js WebGL hero, and GSAP scroll animation. No framework, no build step.**

![HTML5](https://img.shields.io/badge/HTML5-informational?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-informational?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-informational?style=flat-square) ![Three.js](https://img.shields.io/badge/Three.js-informational?style=flat-square) ![GSAP](https://img.shields.io/badge/GSAP-informational?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-informational?style=flat-square)

## Overview

A single static `index.html` portfolio — deliberately framework-free. Every line is hand-written and explainable: semantic HTML5, custom CSS with variables (no Tailwind), a Three.js r128 WebGL hero scene, and GSAP ScrollTrigger scroll animation. It deploys as-is on Vercel with zero build configuration.

**Live site:** https://porfolio-2bjc4vpc5-graphics-boy.vercel.app/

## Features

- **WebGL hero** — Three.js scene with a tech-sphere visual (`assets/tech-sphere.js`).
- **Scroll-driven storytelling** — GSAP ScrollTrigger + ScrollToPlugin drive section detection and smooth-scroll navigation.
- **Terminal motif** — a terminal-style UI element (`assets/terminal.js` / `terminal.css`).
- **Project screens & certificates** — screenshots for HeartOS-adjacent work, STATIX, TwinCity3D and the automata visualizer, plus certificate images.
- **Downloadable CV** — `assets/Usman-Javed-CV.pdf`.
- **Two-font system** — Plus Jakarta Sans for text, IBM Plex Mono for technical labels.

## Screenshots

Project screens live in `assets/project-screens/` in this repository.

## Tech stack

- HTML5
- CSS3
- JavaScript
- Three.js
- GSAP
- Vercel

## Build & run

No build step. Open `index.html` directly, or serve the folder:

```bash
npx serve .
```

Deployed as a static site on Vercel: https://porfolio-2bjc4vpc5-graphics-boy.vercel.app/

## Project structure

```text
index.html   the whole site
assets/      CSS/JS modules, CV, avatar, project screens
viva-prep.md tech-stack notes
```

## Status

Live and iterated on. Note: the repository name keeps its original spelling (`Porfolio`).

---

Built by [Usman Javed](https://github.com/UsmanJ-Graphics) · Graphics programmer & systems developer
