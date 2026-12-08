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

## Controls

- **Colour** — 10 paint colours plus **White**, which works as a local cleaner: it rubs marks out of your own view (canvas pixels are made transparent rather than painted over). White strokes are synced like any other stroke, so the cleaned area also stays clean on other screens and after a reload.
- **Brush size** — 2–28 px, scaled to the canvas width so it looks the same on phones and desktops.
- **Undo (this session only)** — removes your own most recent mark, one press at a time, and also deletes it from the shared canvas. It never touches anyone else's marks, other visitors' strokes cannot be undone from your browser, and the stack is cleared when you reload. Keyboard: `Ctrl`/`Cmd` + `Z`.
- **Zoom** — on-screen `−` / `+` buttons, the percentage chip in the middle to reset to 100%, `Ctrl`/`Cmd` + scroll wheel on desktop, and two-finger pinch on touch screens. Zoom is purely a local view: it does not change what other visitors see, and zoomed-in drawing stays accurate because pointer positions are mapped through the current zoom and pan.

