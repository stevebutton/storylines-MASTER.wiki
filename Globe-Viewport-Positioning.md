# Globe Viewport Positioning

Reference for the `InteractiveStoryMap` globe's camera configuration on the homepage. Several non-obvious interactions between Mapbox GL JS features caused hard-to-debug positioning problems.

---

## The Problem Stack

### 1. `fitBounds` silently resets pitch to 0

`map.fitBounds()` resets `pitch` to 0 unless you explicitly pass `pitch` in its options. This meant:

- Map initialised at pitch 30°
- `fitBounds` ran on load → pitch snapped to 0
- Globe **appeared** at pitch 0 (the view the user actually saw)
- `resetGlobe` flew back to pitch 30 → content dropped ~140 px

**Fix:** pass `pitch` explicitly in `fitBounds` options, or remove `fitBounds` entirely (see below).

---

### 2. `fitBounds` + pitch shifts the computed centre south

Even with `pitch` passed through, `fitBounds` with a non-zero pitch produces a different computed centre than with pitch 0. The perspective tilt causes Mapbox to place the geographic centre lower in the frame to fit the bounds, resulting in the content appearing visually too low.

**Fix:** remove `fitBounds` from the `map.on('load')` callback. At zoom ≈ 1.8 the entire world is visible anyway, so fitting to story bounds adds no value and creates positioning unpredictability.

---

### 3. Pitch displaces visual content downward

With `bearing: 0` (north up) and `pitch: 30`, the camera tilts toward the north. This perspective tilt pulls near (southern) content into the foreground, making the overall geographic content appear lower in the viewport than the geographic centre coordinate suggests. Moving the `initialCenter` latitude to compensate changes the geographic focus — you cannot fix the vertical offset by adjusting latitude alone without also shifting which part of the world is in frame.

**Fix:** use Mapbox's `setPadding` to shift the effective viewport centre upward without touching the geographic focus.

---

## Solution: `setPadding` for Vertical Offset

`map.setPadding({ top: 0, bottom: 280, left: 0, right: 0 })` excludes 280 px from the bottom of the canvas when Mapbox computes the camera's effective centre. On a ~1000 px tall viewport:

```
Effective centre = (viewport_height - bottom_padding) / 2
                = (1000 - 280) / 2 = 360 px from top
```

The geographic centre (40°N) now renders at 360 px instead of 500 px — 140 px higher — while the geographic focus is completely unchanged.

Called via `easeTo` with `duration: 0` so it applies instantly on load:

```js
map.current.easeTo({
  padding: { top: 0, bottom: 280, left: 0, right: 0 },
  duration: 0,
});
```

The padding persists through rotation, pan, zoom, and `flyTo` (unless explicitly overridden). Include it in `resetGlobe`'s `flyTo` call to guarantee consistency:

```js
map.current.flyTo({
  center: initialCenter,
  zoom: initialZoom,
  pitch: initialPitch,
  padding: { top: 0, bottom: 280, left: 0, right: 0 },
  duration: 2000,
  easing: (t) => t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2,
});
```

**Rule of thumb:** `bottom padding = 2 × desired upward shift in pixels`.

---

## Final Camera Configuration (`InteractiveStoryMap` defaults)

| Parameter | Value | Notes |
|---|---|---|
| `initialCenter` | `[8, 40]` | 8°E, 40°N — Mediterranean pivot |
| `initialZoom` | `1.80` | Full-world view |
| `initialPitch` | `30` | Tilts toward northern hemisphere |
| `bearing` | `0` (default) | North up |
| `padding.bottom` | `280` | Shifts content 140 px upward |

---

## Key Principles

- **Never rely on `fitBounds` for a designed starting position.** Use explicit `center` / `zoom` / `pitch` defaults instead.
- **`fitBounds` always resets pitch to 0 unless told otherwise** — pass `pitch` in its options if you must use it.
- **Use `setPadding` for vertical offset, not latitude adjustment.** Adjusting latitude to compensate for pitch displacement moves the geographic focus in unwanted ways.
- **`setPadding` persists** across all camera movements until explicitly changed. Include it in any `flyTo`/`easeTo` call that resets the camera to a known state.
