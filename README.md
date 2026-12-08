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

## Important launch note

The included database rules intentionally allow anyone to read and write strokes, so a visitor can join without an account. This is appropriate for a frictionless public experiment, **not** a vandalism-resistant production service. Anyone who finds the database endpoint could flood or alter data. Firebase quotas and billing controls apply. Before a high-traffic launch, add Firebase App Check and a small authenticated/rate-limited write service, and set budget alerts. Never put private service credentials in this static site.

The canvas stores normalized stroke points so marks remain in place across screen sizes. Each finished stroke is saved as one database record.

## Pages

The About page is the landing page — the project's idea comes first, the canvas is one tap away.

- `index.html` — landing page: the argument for one shared artwork and a call to add your mark. The **Add your mark** button and the **Canvas** tab both lead to the canvas.
- `canvas.html` — the shared canvas and drawing controls.
- `about.html` — a redirect to `index.html`, kept so older links still work.

Both pages share an identical header: brand mark on the left, a two-tab pill switcher (About / Canvas) on the right. The tab pills are a fixed width, so the pair never changes size between pages, and the current tab is highlighted automatically from the URL. There is no connection indicator in the header — sync state is reported by a single plain line under the controls.

## Controls

- **Colour** — 12 swatches (Midnight, Tomato, Sunshine, Leaf, Ocean, Lilac, Rose, Tangerine, Sky, Cloud, Cocoa, White). **White** acts as a cleaner: it rubs marks out of your own view by making canvas pixels transparent rather than painting over them. White strokes sync like any other stroke, so a cleaned area stays clean on other screens and after a reload.
- **Brush** — fixed: one fine 3 px round brush for everyone, no shape or size selector. The line scales with the canvas width (with a 1.25 px floor so it stays visible on small phones). Strokes recorded earlier with the old square brush still render with their blocky edges.
- **Zoom** — on-screen `−` / `+` buttons, the percentage chip to reset to 100%, `Ctrl`/`Cmd` + scroll wheel on desktop, and two-finger pinch on touch screens. Zoom is a local view only; pointer positions are mapped through the current zoom and pan, so drawing stays accurate while zoomed in.
- **Undo / redo (this session only)** — the pair of buttons sits below the colour panel. Undo removes your own most recent mark and deletes that record from the shared canvas; redo puts it back. Both reach only marks you made in this browser session, other visitors' strokes can never be undone from your browser, and the stacks are cleared when you reload. Drawing a new mark clears the redo stack. Keyboard: `Ctrl`/`Cmd` + `Z`, `Ctrl`/`Cmd` + `Shift` + `Z` or `Ctrl`/`Cmd` + `Y`, plus `+` / `-` for zoom.

The canvas stores normalized stroke points so marks remain in place across screen sizes. Each finished stroke is saved as one database record.

## Important launch note

The included database rules intentionally allow anyone to read and write strokes, so a visitor can join without an account. This is appropriate for a frictionless public experiment, **not** a vandalism-resistant production service. Anyone who finds the database endpoint could flood or alter data. Firebase quotas and billing controls apply. Before a high-traffic launch, add Firebase App Check and a small authenticated/rate-limited write service, and set budget alerts. Never put private service credentials in this static site.
