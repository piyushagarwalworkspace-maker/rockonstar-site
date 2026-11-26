# rockonstar.com

Static site for RockOnStar — indie mobile game studio.

## Files
- `index.html` — landing page. Starfield canvas, 3D-tilt cards, filter tabs, roadmap,
  animated counters, and a fully playable **Neon Dash** canvas game (no dependencies).
- `privacy.html` — privacy policy (required for Google Play listings)
- `favicon.svg` — app icon: lime star on black rounded square (Play Store icon source)
- `mark.svg` — star mark alone, transparent background
- `brand/lockup-dark.png`, `brand/lockup-light.png` — full wordmark lockups (2800px wide)
- `brand/app-icon-512.png` — 512×512 PNG app icon, ready for Play Console
- `CNAME` — custom domain for GitHub Pages
- `.nojekyll` — skip Jekyll processing

No build step, no npm, no dependencies. Open `index.html` and it runs.

## Deploy (GitHub Pages)
1. Create a public repo and push these files to `main`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. Custom domain: `rockonstar.com` → Save → tick **Enforce HTTPS** (after DNS resolves).

## DNS (Namecheap → Advanced DNS)
Delete the default "Parking Page" URL Redirect record first, then:

| Type  | Host | Value                      |
|-------|------|----------------------------|
| A     | @    | 185.199.108.153            |
| A     | @    | 185.199.109.153            |
| A     | @    | 185.199.110.153            |
| A     | @    | 185.199.111.153            |
| CNAME | www  | `<username>.github.io.`    |

## Brand
- Background `#0B0B0C` · Primary `#CCFF00` (acid lime) · Accent `#FF5A1F` (hot orange) · Text `#FFFFFF`
- Display type: **Archivo Black** · Body: **Inter** · Labels/HUD: **JetBrains Mono** (all Google Fonts)
- Wordmark: ROCK + **ON** (lime) + STAR, Archivo Black, letter-spacing -0.035em

## Tweaking the game
All game code is in the last `<script>` of `index.html`, marked `NEON DASH`.
Useful knobs:
- `sp=Math.min(15.5, 5.6 + dist/900)` — speed curve (lower divisor = ramps faster)
- `P.vy = P.jumps===0 ? -13.4 : -11.4` — jump strength (first / double jump)
- `P.vy+=0.72` — gravity
- `nextGap = Math.max(176, 310 + Math.random()*170 - sp*11)` — obstacle spacing
- `spawn()` — obstacle mix: spikes (68%), floating blocks (20%), tall pillars (12%)

High score key in localStorage: `ros_dash_best`. Sound toggle: `ros_sound`.

## Adding a game to the grid
Copy an `<article class="game" data-cat="...">` block, set `data-cat` to one of
`arcade | puzzle | casual | lab` so the filter tabs pick it up, swap the emoji/title/copy,
change `status soon` to `status live`, and point the `play` link at your Play Store URL
(remove the `off` class to enable it).

## Easter egg
Konami code (↑ ↑ ↓ ↓ ← → ← → B A) toggles party mode.
