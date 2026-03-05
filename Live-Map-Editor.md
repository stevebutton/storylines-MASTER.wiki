# Live Map Editor

A floating live-edit panel activated while viewing the story. The author sees the story exactly as a reader would, but with access to a control panel that updates the map in real time and saves changes directly to the database.

---

## Problem It Solves

Adjusting map settings previously required:
1. Open Story Editor
2. Navigate to the slide
3. Guess at values while imagining the map relationship
4. Save → go to viewer → scroll to that slide → observe result
5. Repeat until correct

This is slow and disconnected. The map and the slide are never seen together during editing.

---

## Implementation Status: Complete

The Live Map Editor is fully functional and merged to `main`.

### What works

- **Floating panel** renders bottom-right, inside a spring-animated `motion.div` (slides in/out from the right).
- **Active slide tracking** — panel header shows the current slide title and updates automatically as the user scrolls.
- **Sliders** for zoom (1–20), bearing (−180–180°), pitch (0–85°), fly duration (1–20s). Moving any slider calls `map.easeTo()` instantly — live preview with no save needed.
- **Capture View** reads `map.getZoom()`, `map.getBearing()`, `map.getPitch()` from the live Mapbox instance and populates the sliders. Does **not** capture coordinates (see design decision below).
- **Pin Location** enters click-to-pin mode; clicking the map sets the slide's `coordinates` field. Crosshair cursor activates; one click completes and exits pin mode.
- **Save** writes `{ zoom, bearing, pitch, fly_duration }` and, if coordinates were pinned, the updated `coordinates` to the database.
- **In-memory sync** — `onSlideSave` callback updates both the `chapters` array and `activeSlide` in StoryMapView state so changes are immediately visible without a page reload.

### Activation

**SlidersHorizontal icon** in the story footer, gated by `isOwner` prop (currently hardcoded `true`).

Future: gate on `story.user_id === currentUser.id` after auth is in place.

---

## Key Architectural Decisions

### 1. Camera offset `[-200, 0]` is intentional

The `offset: [-200, 0]` in all slide flyTo calls is a core design decision, not a bug.

**Why:** The story card panel occupies the left half of the screen. Without the offset, the EXIF marker lands at exact screen centre — hidden behind the card. The offset shifts the focal point 200px left, so the EXIF point appears in the visible map area beside the card.

**Do not remove this offset.** Doing so causes the marker to land behind the card.

**Trade-off:** At high pitch (45–85°), a horizontal screen-space offset introduces a slight vertical distortion. At low pitch (0–30°) this is imperceptible.

### 2. `slide.coordinates` serves as both marker position and flyTo target

`coordinates` on a Slide is used for:
- Rendering the amber dot marker (geographic point of interest / EXIF location)
- The `center` argument to Mapbox `flyTo` / `easeTo`

**Consequence:** Capture View must NOT capture `map.getCenter()` as coordinates. With the offset active, `map.getCenter()` is geographically offset from the EXIF point.

**Correct workflow:**
- Use **Capture View** to lock in zoom, bearing, pitch
- Use **Pin Location** to set or move the flyTo target
- Do not conflate "where the camera is centred" with "where the slide's point is"

---

## Data Flow

```
Author scrolls to a slide
    ↓
StoryChapter → onSlideChange(slide) → StoryMapView sets activeSlide
    ↓
LiveMapEditor opens — useEffect syncs sliders from activeSlide
    ↓
Author moves slider → map.easeTo() → live preview
    OR
Author clicks Capture View → reads zoom/bearing/pitch → populates sliders
    OR
Author clicks Pin Location → click on map → setCoordinates → amber dot moves
    ↓
Author clicks Save → writes to Supabase → onSlideSave updates in-memory state
```

---

## Files

| File | Role |
|---|---|
| `src/components/storymap/LiveMapEditor.jsx` | The floating editor panel |
| `src/pages/StoryMapView.jsx` | `activeSlide` state, `mapInstanceRef`, `isLiveEditorOpen`, `onSlideSave`, `onMapReady` |
| `src/components/storymap/MapContainer.jsx` | `onMapReady` callback — exposes live Mapbox instance to parent |

---

## Known Issues

| # | Issue | Priority |
|---|---|---|
| 1 | Vertical shift at high pitch (known trade-off) | Low |
| 2 | `isOwner` hardcoded `true` — needs auth gating | Medium |
| 3 | Editor may show stale slide if reopened after chapter change | Low |
| 4 | Capture View amber dot doesn't move (intentional but may confuse) | Low |

---

## Long-term: `camera_center` vs `coordinates`

The cleanest eventual fix is two separate fields on Slide:
- `coordinates` — the geographic EXIF point; drives the marker
- `camera_center` — the explicit flyTo target

This would make `offset` redundant. Requires a Supabase schema addition. Not urgent.
