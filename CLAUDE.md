# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page wedding invitation for Castiel & Nina (May 3, 2026, Coast Chapel, Sydney). No build system — open `index.html` directly in a browser or serve with any static file server (e.g. `npx serve .`).

## Architecture

All logic lives in two files:

- **`index.html`** — markup + all JavaScript (inline `<script>` at the bottom)
- **`style.css`** — all styles, imported via `<link>`

### Page sections (in order)
1. Entry overlay (splash screen, triggers BGM on click)
2. Hero (full-viewport photo)
3. Intro (names + WEDDING title)
4. Full photo + caption
5. Invite text
6. Music player (`#music-player`)
7. MY LOVER portraits
8. Poem
9. Film strip carousel (`#film-strip`)
10. Countdown timer
11. Quote 1
12. Collage (3 overlapping photos)
13. SAVE THE DATE + mini calendar
14. Quote 2 + photo
15. ADDRESS + RSVP form + Google Maps embed
16. Footer

### JavaScript modules (all inline, self-contained IIFEs or functions)

| Block | Purpose |
|---|---|
| `PHOTO_MAP` + `autoApply()` | Auto-detects and applies background images by probing filename variants (jpg/JPG/jpeg/png/webp) |
| `initFilmStrip()` | Film carousel with double-buffer animation; probes `images/films/1.jpg`, `2.jpg`, … sequentially |
| `initMusicPlayer()` | Audio player; song list in `BGM[]` array; starts on entry-overlay button click |
| `setLang()` | Toggles `body.lang-zh` / `body.lang-en`; persists to `localStorage` |
| `updateCountdown()` | Counts down to `2026-05-03T11:00:00+10:00` |
| `IntersectionObserver` | Triggers `.reveal → .visible` fade-up on scroll |

### Language system

Bilingual (Chinese/English). Elements with `data-lang="zh"` or `data-lang="en"` are shown/hidden via CSS:
```css
body.lang-en [data-lang="zh"] { display: none; }
body.lang-zh [data-lang="en"] { display: none; }
```

### Adding/replacing photos

Drop files into `images/` with the correct name — no code changes needed:

| Filename | Section |
|---|---|
| `hero.jpg` | Hero background + entry overlay |
| `photo-main.jpg` | Full-width photo (section 3) |
| `nina.jpg` / `castiel.jpg` | Portrait section |
| `collage-a.jpg`, `collage-b.jpg`, `collage-c.jpg` | Collage (also accepts `collage1/2/3`) |
| `savedate.jpg` | SAVE THE DATE background |
| `quote.jpg` | Quote 2 photo |
| `images/films/1.jpg`, `2.jpg`, … | Film strip (sequential, auto-probed) |

### Adding BGM

Add filenames to the `BGM[]` array in `initMusicPlayer()` and place audio files in `bgm/`. Song display name is derived from the filename (extension stripped, underscores → spaces).

## Design tokens (CSS variables)

```
--white, --off, --light   backgrounds
--ink                     primary text
--muted, --soft           secondary text
--gold  (#A8906C)         accents, hover states
--line                    borders/dividers
--film-bg                 film strip dark background
```

## Fonts

Loaded from Google Fonts:
- `Great Vibes` — script headings
- `Cinzel` — section display titles (`WEDDING`, `MY LOVER`, etc.)
- `Cormorant Garamond` — dates, captions, italic English
- `Noto Serif SC` — Chinese body text

## Deployment

GitHub Pages: `https://castrelandnina.github.io/wedding-inv/`
