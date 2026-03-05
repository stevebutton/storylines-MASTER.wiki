# Three Story Views

Every story is accessible in three modes, switchable via the Story View pill (bottom-left).

---

## Views

| Mode | Route | Description |
|---|---|---|
| **Map** | `/StoryMapView?id=` | Geographic view — map + scrolling chapter cards. Default entry point. |
| **Story** | `/StoryFullscreen?storyId=` | Immersive reading — full-screen photos, filmstrip, chapter scale bar. |
| **Timeline** | Redirects to Story | Temporal view — slides sorted by `story_date` / `capture_date`, date scale bar. |

Timeline mode is a view *within* StoryFullscreen (`mode='timeline'`), not a separate route. The old `StoryTimeline` route now redirects to StoryFullscreen.

---

## StoryFullscreen Modes

The `mode` state in `StoryFullscreen.jsx` drives three sub-modes:

| `mode` | Transition | Scale bar | Text panel |
|---|---|---|---|
| `'picture'` | 2s cross-dissolve | Hidden | Hidden |
| `'story'` | Scale-fade (0.4s) | Chapter axis | Visible |
| `'timeline'` | Horizontal push (1s) | Date ticks | Visible |

Mode is toggled via `FullscreenNavPill` (Image / BookOpen / Clock icons).

---

## Slide Ordering

- **Story mode** — slides in chapter order, then slide order within each chapter
- **Timeline mode** — slides sorted by `story_date → capture_date → original order`

`currentIndex` is remapped when switching modes by finding the same slide ID in the new array.

---

## Scale Bar

`ScaleBar.jsx` is shared between both modes:

- **`mode='chapters'`** — chapter labels float above the track (2xl Raleway), dividers at boundaries
- **`mode='dates'`** — month/year ticks below the track, cursor position is date-proportional

---

## Story View Pill

`StoryViewPill.jsx` — fixed bottom-left, `z-[100020]`:
- Two choices: **Map** and **Story**
- Sub-pill slot: `FullscreenNavPill` (prev/next, mode toggle, close) in fullscreen; nothing in map view
- Becomes visible in Map view after scrolling to the first chapter (`isBannerVisible`)

---

## Key Files

| File | Role |
|---|---|
| `src/pages/StoryMapView.jsx` | Map view — orchestrates map, chapters, markers |
| `src/pages/StoryFullscreen.jsx` | Story/Timeline view — loads all slides, ScaleBar, FilmstripBar |
| `src/components/storymap/ScaleBar.jsx` | Horizontal navigation axis (chapters or dates) |
| `src/components/storymap/FilmstripBar.jsx` | Thumbnail strip at bottom of fullscreen view |
| `src/components/storymap/StoryViewPill.jsx` | View switcher pill (Map / Story) |
| `src/components/storymap/FullscreenNavPill.jsx` | Prev/next + mode toggle sub-pill |
