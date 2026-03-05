# Video Auto-Advance

When a fullscreen video slide finishes playing, automatically advance to the next slide without requiring the user to click.

---

## Status

| Video type | Status | Notes |
|---|---|---|
| Uploaded / native (mp4, mov, etc.) | **Implemented** | `onEnded` event on `<video>` element |
| YouTube embed | Pending | Requires YouTube IFrame Player API |
| Vimeo embed | Pending | Requires Vimeo Player SDK |

---

## Implemented: Native Video

```
video finishes
    ↓
onEnded fires on <video> element
    ↓
onVideoEnded() called (= handleNext in FullScreenImageViewer)
    ↓
onNavigate(nextIndex) — advances to next slide
    ↓
TextPanelCarousel remounts — panel opens if next slide is an image
```

**Edge case — last slide:** `handleNext` wraps to index 0. Add a guard (`currentIndex < slides.length - 1`) if looping is undesirable for auto-advance.

---

## Pending: YouTube

YouTube iframes do not fire DOM events. Requires the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference).

**Implementation outline:**
1. Load the YT script once: `<script src="https://www.youtube.com/iframe_api">`
2. Replace the bare `<iframe>` with a `<div id>` and instantiate `new YT.Player(id, {...})`
3. In `onStateChange`: when `event.data === YT.PlayerState.ENDED`, call `onVideoEnded()`
4. Embed URL must include `enablejsapi=1`

Complexity: ~40 lines.

---

## Pending: Vimeo

Vimeo uses `postMessage` via the [Vimeo Player SDK](https://github.com/vimeo/player.js).

**Implementation outline:**
1. `npm install @vimeo/player`
2. Instantiate `new Vimeo.Player(iframeRef.current)`
3. `player.on('ended', onVideoEnded)`
4. Destroy player on unmount

Complexity: ~20 lines with the SDK.

---

## Future Considerations

- **Per-slide `auto_advance` boolean** — for long-form videos where auto-advance is unwanted
- **Seek / replay** — `onEnded` fires again if user seeks back; unlikely in practice
- **Pause then navigate** — `<video>` is keyed by `currentIndex` so it remounts cleanly on return
