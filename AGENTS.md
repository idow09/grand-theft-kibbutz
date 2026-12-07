# AGENTS.md

Instructions for coding agents (and humans) working on **Grand Theft Kibbutz** (GTK): a top-down,
GTA2-style browser game set on an Israeli kibbutz. Live at https://gtkibbutz.com. The UI is Hebrew (RTL).
`README.md` (Hebrew) has the player-facing description, controls and a per-file code map.

## Run it

- No build step, no dependencies, no package.json. Plain `<script>` files loaded by `index.html`.
- Dev server: `node tools/serve.js` → http://localhost:8790/ (no-store caching, serves the repo root).
- `tools/mapview.html`: dev view of the generated map (drag to pan, wheel to zoom, `g` shows the road graph).
- `tour.html`: a standalone, self-contained interactive walkthrough of how the game works ("איך זה בנוי?"),
  linked from the title menu and the About page. It re-implements the game's formulas in small demos, so
  when you change a mechanic it describes (camera, vehicle physics, plane altitude, heat, combat, population),
  update the matching chapter too.

## Deploy

- GitHub Pages serves `main` directly (`CNAME` → gtkibbutz.com). **Pushing to `main` is a production deploy.**
  Get the owner's explicit OK before pushing.
- Cache busting: every `<script src="js/...">` in `index.html` carries `?v=YYYYMMDDHHMM`. `tools/bump.js`
  rewrites it; the pre-commit hook in `tools/hooks/pre-commit` runs it whenever `js/` or `index.html` is staged.
  Enable the hook once per clone: `git config core.hooksPath tools/hooks`. Without the stamp, players keep
  running stale cached scripts. The stamp also becomes the version shown in the menu (`GAME_VERSION` in hud.js).
- After pushing, Pages takes ~30-60 s. Verify on the live site (e.g. `curl -s https://gtkibbutz.com/ | grep -o 'hud.js?v=[0-9]*'`).

## Architecture in one screen

- `js/main.js`: boot steps (`BOOT`), state machine (`loading → title → play ⇄ pause / map`), and the
  `requestAnimationFrame` loop. `dt` is clamped to 0.05 s. `update(dt)` runs systems in a fixed order:
  env → intro tips → interact → player → entities → Farm → Combat/FX/Pickups → wanted/garage/Discover →
  Missions/Rampage → camera → UI timers/audio/autosave. Then `draw`, HUD, touch overlay.
- Everything is global (no modules). Files load in the order listed in `index.html`; later files use
  globals from earlier ones. Each file starts with `'use strict'`.
- World: material raster in 8-unit cells (`matAt`, `MINFO` grip/drag/flags), spatial grids for buildings
  and props, a road graph for AI. Map is generated from seed 1910 (`genMap(1910)`), so it is the same every run.
- Collisions: circles vs circles/rotated rects (`shapePush`); vehicles are chains of circles.
- Plane: `alt` 0..1; collisions are skipped above 0.05, so below that the normal vehicle collision applies.
- Rendering: pseudo-3D buildings via a perspective projection plus painter's-order sorting; the ground is
  baked into cached 256-unit chunks with mipmaps (budgeted per frame).
- Analytics: `track(name)` in core.js sends an anonymous GoatCounter event. No cookies, no personal data.
- Saves: `localStorage` only (`Save` in gameplay.js), autosave every 60 s.

## Conventions

- Keep it dependency-free and build-free. Code, graphics (canvas-drawn sprites) and audio (Web Audio
  synthesis) are all generated in code; only `img/` holds bitmaps (logo, not MIT-licensed).
- Player-facing text is Hebrew and drawn on canvas with the `T(...)` helper; pass `{dir:'ltr'}` for Latin/URLs.
- Never break desktop (Windows/Mac/Linux) or Android while fixing iOS, and vice versa. Phones play in
  landscape; portrait shows a "rotate" screen. Check short landscape screens (~667×340): menus are tight there.
- Menus run inside the game loop, so there is no user gesture: `window.open` may be blocked. `openLink`
  falls back to same-tab navigation.
- Comments explain *why* (the non-obvious constraint), not what.
- Commit messages: one descriptive line summarising the user-visible change(s).

## Testing tips

- There is no test suite. Verify in a real browser against `tools/serve.js`, at desktop and phone sizes,
  and watch the console for errors.
- In a hidden/background tab, rAF does not fire, so the game appears stuck on "loading". When automating,
  drive frames manually from the console: `for (let i=0;i<40 && G.state==='loading';i++) frame(performance.now())`.
- Useful globals for poking at state: `G` (game state), `Player`, `CAM`, `MENU`, `menuItems()`, `menuNav(r)`.
