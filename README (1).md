# DeckOS (Dynamic Deck)

**A Dynamic Island for Windows, powered by Hollow AI.**

DeckOS puts a pill at the top of your screen that morphs into live activities: timers, music, calls, downloads, battery alerts and more. Hollow AI is the intelligence inside it.

This repo contains the marketing website (v8.8): a single-page site with a live island demo, feature sections, a Premium flow and a wallpaper gallery.

## What DeckOS does

- **Sub-Orbit Island:** a spring-physics pill that becomes a timer, download progress, battery and charging alerts, a Caps Lock indicator and live weather.
- **Hollow AI:**
  - **Study Buddy:** explains what you are stuck on, quizzes you and keeps you on track.
  - **Agent on your screen:** sees what is on your screen and can read, explain, summarise or act on it.
  - **Chat and voice:** English and Telugu, with voice dictation.
  - **Meeting notes:** Summary, Key Decisions, Action Items and Open Questions when a call ends.
- **Live meeting transcriber:** detects calls on Google Meet, Zoom, Microsoft Teams and Entrar, and only starts after you confirm.
- **Quick Launch and Clipboard:** a launch grid, multi-item clipboard history, quick notes and screenshots.
- **Browser Tab Manager:** finds tabs hidden behind the island and brings them forward.
- **Focus tools:** Lock In Mode, Pomodoro and timers, Google Calendar sync.
- **Pets and wallpapers:** pixel-art pet companions and a wallpaper pack (Premium).

## Project structure

```
index.html                     the whole site (HTML + CSS + JS in one file)
wallpapers/01.jpg ... 10.jpg   full-size wallpapers (2560x1600)
wallpapers/thumb/              960x600 previews used in the page grid
tools/wallpaper-generator/     optional Python scripts that made the wallpapers
```

No build step and no framework.

## Run it

**Locally:** open `index.html` in a browser. It needs internet for the two external assets below.

**GitHub Pages (free):**
1. Push everything in this folder to a public repo, with `index.html` at the root.
2. Go to Settings > Pages > Deploy from a branch > `main` / `/ (root)`.
3. The site goes live at `https://<username>.github.io/<repo>/`.

## External dependencies

- Tailwind Play CDN, pinned: `https://cdn.tailwindcss.com/3.4.17`. Fine for a landing page; for production, compile with the Tailwind CLI instead.
- Google Fonts: Inter.

Everything else (icons, pixel pets, the background ribbon) is inline SVG.

## Configuration

Fill these in the `window.DD_CONFIG` block near the bottom of `index.html`:

| Key | What it does |
|---|---|
| `paymentUrlINR` / `paymentUrlUSD` | Payment links for the Rs 99 / $3 one-time Premium purchase. If empty, "Get Premium" opens a pre-filled email. |
| `eligibilityUrl` | Endpoint for the "first 100 members free" check. Called as `GET <url>?email=...` and must return JSON `{"eligible":true,"position":42,"remaining":58}` with CORS enabled. If empty, the button opens a pre-filled email. |
| `spotsClaimed` | A number from 0 to 100 shows an "N of 100 free spots left" bar. `null` hides it. |
| `wallpapers`, `wallpapersFull`, `wallpaperNames` | Image paths and names for the wallpaper grid. Tapping a tile downloads the full file. |
| `contactEmail` | Used by the mailto fallbacks. |

## Still to do

- Point the Windows download pod (`.pod.win`) at the real release, for example a GitHub Release asset. macOS and ChromeOS say "Coming soon".
- Add a price and checkout for Dynamic Deck Plus (50+ wallpapers).
- Finalise the pet descriptions (cat, dog, dinosaur).
- Extend the Diwali date table (`DW` in the main script), which currently covers 2025 to 2030.
- Review the Hollow AI copy against the real product, and update the FAQ if the data flow changes. The FAQ currently says Ultron chat, voice and transcription send data to Groq with the user's own key.

## Page sections

`nav` > hero (version badge and 3 download pods) > `#preview` (interactive island and orbit) > `#features` > `#hollow` > `#premium` > `#specs` (requirements and FAQ) > footer.

## Editing notes

- **Colours:** cobalt `#1A55FF`, sand `#E6C59E`, navy text `#0b1b3f`, island black `#050505`.
- **Key CSS classes:** `.glass`, `.glowbox`, `.island`, `.orbit`, `.pod`, `.reveal`, `.cta`.
- **Island states:** `idle | music | call | timer | dock`.
- **Version strings:** search for `Version 8.8` and `v8.8`.
- **Reduced motion:** respected throughout via `prefers-reduced-motion`.
- **Background ribbon:** one inline SVG with `viewBox="0 0 1440 3800"`. It scales with page height, so adding a lot of content can shift it.

## Regenerating the wallpapers (optional)

Requires numpy, scipy, opencv-python and Pillow.

```
pip install numpy scipy opencv-python pillow
python tools/wallpaper-generator/scenes.py 0 1 2 3 4 5 6 7 8 9
```

The index is the wallpaper number minus 1. Output goes to `wallpapers/` and `wallpapers/thumb/`. Each render takes about 30 to 40 seconds and a few GB of RAM.

## Contact

DeckOS is in active development. Questions or feedback: [dynamicdeckqueries@gmail.com](mailto:dynamicdeckqueries@gmail.com)
