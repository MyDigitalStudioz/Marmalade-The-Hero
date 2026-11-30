# Marmalade — The Hero

> Marmalade is orange, like a tiger, like a pumpkin — a charming country bumpkin who is a lover, not a fighter. When a horrific storm brings a shivering stranger to his door, this sweetheart becomes a hero… and, in time, Friday's Pop. A rhyming picture book poem by Carol.

**Branch policy:** work happens on the latest *-vN / project branch. List branches before editing. Never assume the GitHub default is the working line. Working line: `marmalade-the-hero-v1` (GitHub default is `main`).

[![Preview](https://img.shields.io/badge/Preview-Live-brightgreen)](https://mydigitalstudioz.github.io/Marmalade-The-Hero/)
[![Pages](https://github.com/MyDigitalStudioz/Marmalade-The-Hero/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/MyDigitalStudioz/Marmalade-The-Hero/actions/workflows/pages/pages-build-deployment)
[![Last commit](https://img.shields.io/github/last-commit/MyDigitalStudioz/Marmalade-The-Hero)](https://github.com/MyDigitalStudioz/Marmalade-The-Hero/commits)
[![Repo size](https://img.shields.io/github/repo-size/MyDigitalStudioz/Marmalade-The-Hero)](https://github.com/MyDigitalStudioz/Marmalade-The-Hero)
![Site](https://img.shields.io/badge/site-static-blue)
![Version](https://img.shields.io/badge/version-0.1.0-orange)

**Live preview:** https://mydigitalstudioz.github.io/Marmalade-The-Hero/

![Marmalade — The Hero showcase](media/showcase.jpg?v=202611292125)

## What's inside

- **Showcase** (`index.html`) — the story, the cast (Marmalade, Marmie's Misses, Friday), the production roadmap, and the bookshelf links.
- **Spread review** (`spread-options-v2.html`) — V2 carries Lois's Rev. 1 mockup images for all 15 spreads (pages 1–30), labeled placeholder-only. V1 (the starter scaffold) stays frozen and reachable from the version switcher.
- **Bookshelf / 3D flipbook** (`flipbook/`) — BookVizion flipbook. Current edition: **MOCKUP-1** — all 15 spreads composed from Lois's Rev. 1 images + the poem text (placeholder images, never style authority). Front/back covers are plates until the GPT mockup covers land.
- **Docs** (`docs/STORY-VERSIONS.md`) — the story version tracker. Print numbers live in `PRINT-SPECS.md`.

## Status

Rev. 1 received 2026-11-29 (shared by Lois Farrell). Cast art is pending — portraits on the showcase and in the flipbook are labeled placeholders until each character's recipe and portrait lock.

## Design language

Deep charcoal + dark frosted glass, ivory text, gold + soft-red warm aurora. Manrope + IBM Plex Mono. Rounded rectangles, small-caps mono labels — the DigitalStudioz book-project house style, shared with Harlow's Helping Paws.

## Tech stack

| Layer | Tech |
|---|---|
| Pages | Static HTML/CSS/JS, single-purpose pages |
| Flipbook | BookVizion 3D flipbook (vendored, `flipbook/`) |
| Hosting | GitHub Pages from `main` |
| Print | Lulu — specs in `PRINT-SPECS.md` |

## Project structure

```
├── index.html               Showcase
├── spread-options-v1.html   Spread review V1 (frozen snapshot)
├── review-assets/v1/        V1 review plates
├── flipbook/                3D bookshelf + this book's live pages
│   └── images/manifest.js   Book title + page list
├── media/                   Showcase images (hero, cast, boards)
├── docs/STORY-VERSIONS.md   Story version tracker
└── PRINT-SPECS.md           Locked Lulu numbers
```

Scaffolded from the Book Project Kit starter project (v1.2.5) on 2026-11-29.
