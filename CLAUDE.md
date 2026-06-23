# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Modellbuch — Maternar en TikTok**: A single-page web tool for academic research documenting TikTok videos about motherhood. Built for a master's thesis at PUJ (Pontificia Universidad Javeriana) 2026. All UI text is in Spanish.

## Architecture

The entire application is a single `index.html` file — no build step, no dependencies, no framework. It uses vanilla HTML/CSS/JS with Google Fonts loaded via CDN.

### Key external APIs
- **TikWM API** (`tikwm.com/api/`): Extracts TikTok video metadata (author, metrics, hashtags, thumbnail, duration, date). Free, no auth required. Called client-side via `fetch`.
- Data is persisted in **localStorage** (table data under key `modellbuch_tabla`).

### Design system
- CSS custom properties in `:root`: `--negro`, `--crema`, `--rojo`, `--gris`, `--gris-claro`, `--ancho`
- Fonts: Playfair Display (headings), IBM Plex Mono (labels/UI), IBM Plex Sans (body)
- Max width: 960px, centered layout

### Application structure within the single file
- **Entries system**: Multiple research entries switchable via tabs (`datos[]` array, `entradaActual` index)
- **Three panels** (aristas): Superficie (video surface data), Afectación (researcher affect), Teoría (theoretical dialogue)
- **Data table**: Collects extracted TikTok data into rows, downloadable as CSV
- **Tag system**: Hashtags and emotions as inline editable tag chips

## Development

No build or install step. Open `index.html` in a browser. For GitHub Pages deployment, push to `main` and enable Pages from Settings → Pages → Deploy from branch → main / root.

## Conventions

- All function and variable names are in Spanish
- The `leer()` function syncs DOM → `datos[]`; `escribir()` syncs `datos[]` → DOM — always call `leer()` before switching entries
- CSV export includes UTF-8 BOM (`﻿`) for Excel compatibility
