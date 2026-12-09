# World Art Project — capacity, safety and recursion

Working notes for three questions: how many people and marks the current design can hold, how to add drawing tools without handing anyone a wrecking ball, and what a recursive 2×2 canvas would look like.

Every number below is measured from this project's real data (149 strokes drawn by visitors), not guessed.

---

## 1. How many people can participate?

**Right now: about 100 at the same time, unlimited over time.**

The limit is not the number of people who can ever visit — it is the number connected *simultaneously*. A connection is one open browser tab. Each open tab holds a live WebSocket to watch for other people's marks.

| Plan | Simultaneous connections | Stored data | Downloads |
|---|---|---|---|
| **Spark (free, what you're on)** | **100** | 1 GB | 10 GB/month |
| Blaze (pay as you go) | 200,000 per database | 1 GB free, then $5/GB-month | 10 GB free, then $1/GB |

At 101 concurrent visitors on Spark, the extra connections are refused until someone closes a tab: they see the canvas but their marks stop syncing. Everything already loaded keeps working. Over a whole month this means thousands of different people can each contribute — they just can't all have the page open at once ([Firebase pricing](https://firebase.google.com/pricing), [RTDB FAQ](https://firebase.google.com/docs/database/faq-and-troubleshooting)).

Also worth knowing: writes are capped at roughly **1,000 per second per database**. One completed stroke = one write, so that ceiling is far away; drawing speed is the real limit.

---

## 2. How many strokes can be stored?

**The storage limit is generous. The download limit is the one that will bite.**

Measured from the 149 strokes people actually drew on this canvas:

- mean **6.4 KB** per stroke (median 2 KB, largest single stroke 187 KB — one very long 3,970-point scribble)
- those 149 strokes came to **932 KB**

The weight is all in the point list: every `pointermove` is stored as a point with a 17-digit float, and a slow stroke can record hundreds of points.

### Storage capacity

| Where | Capacity | Strokes (at 6.4 KB mean) |
|---|---|---|
| Spark, 1 GB | 1 GB | **~156,000** |
| Blaze, first 1 GB free | 1 GB | ~156,000 |
| Blaze, 10 GB ($50/month) | 10 GB | ~1.5 million |

### The real ceiling: every visitor downloads the whole canvas

The current code loads the *entire* stroke list on every page view. That traffic, not storage, is what runs out first:

| Canvas size | Downloaded per page load | Free 10 GB/month allows |
|---|---|---|
| 1,000 strokes | 6.4 MB | ~1,560 loads |
| 5,000 strokes | 32 MB | ~312 loads |
| 20,000 strokes | 128 MB | ~78 loads |
| 100,000 strokes | 640 MB | ~16 loads |

**So the honest answer: around 1,000–2,000 marks is where a busy public canvas starts to strain**, long before the database is "full". Past that, each new visitor downloads tens of megabytes, the page takes seconds to appear, and free-tier traffic disappears in days.

### What fixes it (in order of payoff)

1. **Simplify strokes before saving** — round coordinates to 4 decimals and drop points that lie within a pixel of the line between their neighbours (Ramer–Douglas–Peucker). Typical result: **one sixth the size**, so 1,000 strokes become 1.1 MB instead of 6.4 MB. Biggest win, smallest change.
2. **Stop storing every `pointermove`** — thin to one point per ~4 px travelled.
3. **Render to a shared bitmap server-side** — the classic answer: the live canvas becomes one compressed image plus only the recent strokes, so page weight stops growing with history. Needs a server (Cloud Function), so it leaves the free tier.
4. **Start a new canvas per "season"** (e.g. a monthly artwork) with the finished one archived as an image. Keeps every canvas fast forever and gives the project a rhythm.
5. **Load lazily by region** — only fetch strokes for the area someone is looking at. Natural fit with the recursive idea below.

---

## 3. More tools without the wrecking ball

The principle: **give people more ways to add, and make subtracting hard, reversible and attributable.** Never ship a tool whose worst case is "the artwork is gone".

### Safe to add (additive, destructive only if abused slowly)

| Tool | Why it's safe |
|---|---|
| **Line / rectangle / ellipse** | Only draws. Long clean lines are cheap in points, too. |
| **Stamp library** (leaf, star, dot, heart, bird) | One tap, one small mark. Very inviting for people who "can't draw". |
| **Fill inside your own shape** | Flood fill bounded by strokes, so it can't wipe the whole canvas. |
| **Texture brushes** (crayon, spray, marker) | Same data model as now — colour + width + points. |
| **Symmetry / kaleidoscope mode** | One stroke becomes 4 mirrored marks. Doubles the art, none of the risk. |
| **Text labels** | Enormous for participation — but store a short string, not a font file. |

### The dangerous ones, and how to make them safe

| Tempting tool | Risk | Safe version |
|---|---|---|
| **Eraser** | Anything erased is erased for everyone, forever | Keep white-as-cleaner (it *adds* an erase stroke rather than deleting), always undoable; limit how much one visitor can erase per minute |
| **Clear canvas** | One tap destroys the whole artwork | Don't ship it. If you must, make it a "reset vote" that needs many visitors to agree |
| **Delete someone else's stroke** | Vandalism, and impossible to attribute | Never. Undo already reaches only your own marks |
| **Colour picker on other people's marks** | Encourages tracing over others | Harmless, actually — just don't let it copy-erase |

### The guardrails that matter more than the tool list

1. **Undo/redo only ever touch your own marks.** Already true. Keep it that way: it is the single most important rule.
2. **Nothing is ever deleted, only layered.** An "erase" is a stroke that removes ink at draw time. That means every change is append-only: easy to audit, easy to undo, and a bad actor can't actually shrink the artwork.
3. **Rate limit per visitor.** Without accounts you need a cheap identity — Firebase **anonymous auth** gives each visitor a stable UID, and rules can then cap writes per UID (`auth.uid` + timestamps). E.g. 1 stroke/second, 300 strokes/hour.
4. **App Check.** Blocks scripted abuse of the same open endpoint the site uses. This is the difference between "a playful public canvas" and "a bot's playground".
5. **Region-scoped erasing.** If you add a real eraser, let it erase only inside a small brush radius and only ink drawn in the last N minutes — so history is protected.
6. **Soft moderation, not deletion.** Let visitors *flag* a mark; hide flagged marks behind a "show everything" toggle rather than deleting them. Keeps the record honest and avoids policing arguments.
7. **Modest tool set in the UI.** Every visible button is an invitation. Six well-chosen tools beat thirty, and a smaller surface is far easier to keep safe.

**Concrete recommendation for the next release:** line/rect/ellipse + a stamp library + texture brushes + symmetry mode, all append-only, with anonymous auth + App Check + a per-UID write cap. No eraser beyond the white cleaner, and no clear button at all.

---

## 4. What a recursive 2×2 canvas looks like

The canvas is one square. Every square can be split into four, and each quarter can be split again, as deep as you like. A mark belongs to the cell you were standing in.

**A working prototype is in this repo: [`prototype-recursive.html`](prototype-recursive.html)** — open it and try it. It supports five levels, breadcrumbs, per-cell strokes, and an inside-view that shows deeper marks as faint dots.

### The idea in one picture

```
Level 1                 Level 2                Level 3
┌─────┬─────┐          ┌─────┬─────┐          ┌──┬──┬─────┐
│     │     │          │     │┌──┬─┐│          │  │  │     │
│  0  │  1  │   tap    │     ││  │ ││   tap    ├──┼──┼─────┤
│     │     │  cell 1  │     │├──┼─┤│  cell 1  │  │  │     │
├─────┼─────┤   ───►   ├─────┼┴──┴─┘│   ───►   ├──┼──┼─────┤
│     │     │          │     │     │          │  │  │     │
│  2  │  3  │          │  2  │  3  │          │  │  │     │
└─────┴─────┘          └─────┴─────┘          └──┴──┴─────┘
  whole canvas          you are inside 1       inside 1 → 1
```

Address a cell by its path: `""` is the whole canvas, `"1"` is the top-right quarter, `"13"` is the bottom-right quarter of that quarter. Four children per cell, indexes 0–3 reading left-right, top-bottom.

### What it feels like to use

- **Top level** shows the finished artwork, with a faint wash over any cell someone has opened, so you can see where the detail lives.
- **Tap a cell** to go inside. It fills the screen. Now you're drawing at 2× resolution with a canvas that was previously a quarter of the picture.
- **Inside a cell**, you see its own marks at full size, the surrounding context faintly, and small dots where marks exist deeper down — a hint that there's more to find.
- **Breadcrumbs** (`Whole canvas › Cell 1 › Cell 13`) plus a one-level-up button and Escape take you home. Never trap a visitor inside a cell.
- **Drawing scope:** a stroke is stored in the coordinates of the cell it was drawn in. It stays locked to that patch of the picture forever, even as the overall canvas grows deeper.

### Why it's a genuinely good idea for this project

- **Scale without weight.** You don't load everything: a cell loads its own marks, so the canvas can hold vastly more detail than 1,000 top-level strokes while staying fast. This directly solves the download problem in section 2.
- **Everyone gets their own room.** A newcomer can claim a quiet corner nobody has touched — encouraging for people who won't fight for space on a crowded canvas.
- **It invites collaboration.** One cell becomes *your* patch; people can build inside it together.
- **It's beautiful at every scale,** like a fractal or an illuminated manuscript margin. Zoom out for the whole world, zoom in for somebody's tiny drawing of a cat.

### The traps (learn from map software)

1. **Lost in space.** Users lose bearings in zoomable nested canvases. Always show the breadcrumb, the parent outline, and a way home. This is the #1 usability risk.
2. **Empty rooms everywhere.** With 4^n cells most will be blank, and a visitor who lands in an empty cell sees nothing and leaves. Mitigate: start people at the top, mark non-empty cells (dot density or thumbnail), and let them jump straight to the busiest cell.
3. **Uneven depth.** One cell 8 levels deep and its neighbours untouched looks broken. Consider a per-cell depth cap (say 6) or grow the tree only where marks accumulate.
4. **The 187 KB stroke problem, again.** Deep cells invite detailed drawing, which means long point lists. Simplification stops being optional.
5. **Sharing and linking.** You'll want URLs like `canvas.html#c=13` so people can send someone a specific cell.
6. **Comprehension.** "Tap a quadrant to go inside" is less obvious than a plain canvas. The prototype's answer — a **mode switch** between drawing and navigating — is worth keeping, because otherwise every stroke attempt inside a cell turns into an accidental zoom.

### Data model

```
canvas/
  strokes/
    -Nabc123: { cell:"13", color:"#ee5a8a", w:3, shape:"circle",
                pts:[[0.21,0.44],[0.23,0.46], ...], by:"uid", t:1796739556755 }
  cells/
    13: { opened:true, strokes:128, last:1796739556755 }
```

- One flat list of strokes, each tagged with its `cell` path — simple, and one listener per cell gives you exactly the region you need.
- Store points **relative to the cell** (0–1 inside that cell), so a mark keeps its place whatever level you're viewing from.
- Keep a small `cells` index so the top level can paint "has content" markers without loading the strokes.

### Implementation sketch

- `cellOf(path)` walks the path halving width/height — eleven lines, already written in the prototype.
- Rendering: for each visible stroke, map its cell's 0–1 box into the current view's pixels. Nested marks land correctly at any zoom.
- Navigation state is `path` (an array of 0–3 digits). Breadcrumbs, up-button and links all just set it.
- Depth is bounded (5 in the prototype, 6 recommended live) so the tree can't run away.

**Suggested rollout:** ship sections 1–3 first (size limit fixes, safe tools), then add the recursive canvas *as a second mode* on the same data — flat canvas for the first impression, recursive for depth. That way the landing experience stays a single artwork everyone shares, and the recursion becomes a place to explore.
