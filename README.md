# World Art Project

A mobile-friendly, static canvas for a shared global drawing. The site is plain HTML/CSS/JS and can be hosted on GitHub Pages. Firebase Realtime Database provides the shared, persistent canvas; GitHub Pages by itself cannot store or broadcast visitors' drawings.

## Deploy with Firebase Hosting

Firebase Hosting serves the static site, and Realtime Database handles shared strokes. You can also use GitHub Pages for the site with the same Firebase database.

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com/).
2. In **Build → Realtime Database**, create a database. Choose a nearby region. Copy its database URL.
3. In **Project settings → Your apps**, create a **Web app** and copy its Firebase config.
4. Paste the config values into `firebase-config.js`. Set `databaseURL` to the exact URL shown for your database (it may end in `firebasedatabase.app` rather than `firebaseio.com`).
5. In Realtime Database → **Rules**, paste the contents of `database.rules.json` and publish the rules.
6. For Firebase Hosting, install the Firebase CLI, then from this project folder run:
   ```sh
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy --only hosting,database
   ```
   Choose your project when prompted by `firebase use --add`. The CLI writes the project selection to `.firebaserc` (do not commit that file if you don't want to share the project ID). Firebase will print the public Hosting URL after deployment.
7. Alternatively, for GitHub Pages, put `index.html`, `firebase-config.js`, and `database.rules.json` in the root of a GitHub repository. Commit and push. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select your default branch and `/ (root)`, then save.

The config's placeholder API key prevents global sync until you replace it. Without Firebase configured, drawing still works locally in that browser and the status line tells you it isn't shared.

## Limits, safety and the recursive idea

- [`DESIGN-NOTES.md`](DESIGN-NOTES.md) — measured capacity (100 simultaneous visitors on Spark, ~156k strokes stored, but ~1,000–2,000 marks before page weight becomes the real ceiling), a plan for adding tools without letting anyone destroy the artwork, and the maths of a recursive 2×2 canvas.
- [`prototype-recursive.html`](prototype-recursive.html) — the standalone prototype the live canvas grew out of (no sync). Kept for reference; the real thing is `canvas.html`.

## Counters

Above the canvas, two numbers sit side by side: **marks on this canvas** (how many strokes exist) and **hands behind them** (how many unique contributors). The contributor count is derived by counting distinct `clientId` values across the strokes already on screen — no extra records, no writes, and nothing is ever removed in order to compute it. Remote additions and removals both live-sync, so the two numbers agree for every visitor.

## Important launch note

The included database rules intentionally allow anyone to read and write strokes, so a visitor can join without an account. This is appropriate for a frictionless public experiment, **not** a vandalism-resistant production service. Anyone who finds the database endpoint could flood or alter data. Firebase quotas and billing controls apply. Before a high-traffic launch, add Firebase App Check and a small authenticated/rate-limited write service, and set budget alerts. Never put private service credentials in this static site.

The canvas stores normalized stroke points so marks remain in place across screen sizes. Each finished stroke is saved as one database record.

## Pages

The About page is the landing page — the project's idea comes first, the canvas is one tap away.

- `index.html` — landing page: the argument for one shared artwork and a call to add your mark. The **Add your mark** button and the **Canvas** tab both lead to the shared canvas.
- `canvas.html` — **the shared canvas**: one flat canvas for everyone, 12 colours, zoom, and undo/redo.
- `prototype-recursive.html` — **the recursive experiment**, an optional side page (not in the tabs). Double-tap a quadrant to step inside it; a cell opens full screen and splits into four, six levels deep, with map-style pinch zoom and breadcrumbs. It writes to the same database, tagged `mode: 'recursive'`, and each page filters out the other's records so both can share one list without drawing each other's geometry.
- `about.html` — a redirect to `index.html`, kept so older links still work.

Both pages share an identical header: brand mark on the left, a two-tab pill switcher (About / Canvas) on the right. The header CSS block is byte-identical in both files (look for the `SHARED HEADER` comment) and the page boxes match, so the brand, pills and their offsets are pixel-identical at every width — verified at 320, 360, 390, 414, 768, 1024, 1280 and 1600 px. Tab pills are a fixed width (92 px desktop, 72 px under 760 px, 64 px under 380 px) and the current tab is highlighted from the URL. Below 380 px the brand and pills shrink slightly instead of wrapping. There is no connection indicator in the header — sync state is reported by a single plain line under the controls.

The headline on both pages is **One artwork for everyone**, set to fit on one line at every width (down to a 320 px phone).

## Controls

### Recursive experiment (`prototype-recursive.html`)

- **Enter a quadrant** — double-tap (or double-click) any quadrant. It opens full size and splits into four. Six levels deep; the badge above the canvas always says where you are (`LEVEL 3 · cell 11`).
- **Zoom** — map-style pinch: spreading two fingers zooms **in**, closing them zooms **out**, and the view follows your fingers continuously rather than jumping. Pinching never leaves a mark.
- **Out** — the **↑ Up a level** button, any breadcrumb chip, or `Esc` (or `Backspace`).
- **Draw** — drag anywhere. A single tap leaves one dot, and the two dots of a double-tap are taken back so entering a cell never leaves stray marks.
- Everything sits outside the drawing surface: the level badge, any message, and the hint chip are all in normal flow above and below it, so nothing ever covers the canvas.
- The level badge and the transient messages share one fixed-height slot, so a message appearing can never shift the canvas.

### Shared canvas (`canvas.html`)

- **Colour** — 12 round swatches in a single row that scales with the screen, with no heading and no colour name on the page (each swatch carries its name as an accessible label and tooltip) (Midnight, Tomato, Sunshine, Leaf, Ocean, Lilac, Rose, Tangerine, Sky, Cloud, Cocoa, White). **White** acts as a cleaner: it rubs marks out of your own view by making canvas pixels transparent rather than painting over them. White strokes sync like any other stroke, so a cleaned area stays clean on other screens and after a reload.
- **Brush** — fixed: one fine 3 px round brush for everyone, no shape or size selector. The line scales with the canvas width (with a 1.25 px floor so it stays visible on small phones). Strokes recorded earlier with the old square brush still render with their blocky edges.
- **Zoom** — on-screen `−` / `+` buttons with a percentage chip that resets to 100%, sitting on the same row as Undo and Redo. Also `Ctrl`/`Cmd` + scroll wheel on desktop, and two-finger pinch on touch screens. Zoom is a local view only; pointer positions are mapped through the current zoom and pan, so drawing stays accurate while zoomed in.
- **Undo / redo (this session only)** — both sit on the same row as the zoom controls. They act silently: no confirmation message appears. Undo removes your own most recent mark and deletes that record from the shared canvas; redo puts it back. Both reach only marks you made in this browser session, other visitors' strokes can never be undone from your browser, and the stacks are cleared when you reload. Drawing a new mark clears the redo stack. Keyboard: `Ctrl`/`Cmd` + `Z`, `Ctrl`/`Cmd` + `Shift` + `Z` or `Ctrl`/`Cmd` + `Y`, plus `+` / `-` for zoom.

The canvas stores normalized stroke points so marks remain in place across screen sizes. Each finished stroke is saved as one database record.

Colour is applied per stroke in `drawStroke()`: `strokeStyle`, `fillStyle` and `lineWidth` are set before any path is drawn (white switches to `destination-out` to erase). When editing that function keep it multi-line — a `//` comment at the end of a packed line will comment out the statements that follow it and every stroke will quietly fall back to black.

## Important launch note

The included database rules intentionally allow anyone to read and write strokes, so a visitor can join without an account. This is appropriate for a frictionless public experiment, **not** a vandalism-resistant production service. Anyone who finds the database endpoint could flood or alter data. Firebase quotas and billing controls apply. Before a high-traffic launch, add Firebase App Check and a small authenticated/rate-limited write service, and set budget alerts. Never put private service credentials in this static site.
