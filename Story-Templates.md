# Story Templates

A "template" is a named combination of map style + UI theme that a user selects when creating a story. Switching template changes the whole aesthetic — map, typography, banner, cards — in one action.

---

## What a Template Covers

- **Map style** — Mapbox style URL (implemented via `MAP_STYLES`)
- **Typography** — font family for banner title, chapter cards, description card
- **Banner** — background opacity/colour
- **Cards** — chapter title card overlay darkness, carousel card background
- **Accent colour** — amber is current default; could vary per template
- **Route/marker colour** — currently chapter-indexed; could be template-driven

---

## Proof of Concept: Style C + Righteous

Tested associating **Righteous** (Google Font) with Style C. Applied to: banner story title, chapter number/name on title card, carousel slide title.

**Key insight:** Style C is a darker cartographic map. The gradient route line (amber→white) reads significantly better against this base than Style A — the dark map gives the gradient room to breathe. Typography shift reinforces the visual register change.

**Font note:** Righteous is a strong display choice for C. Raleway suits Style A well.

---

## User-Configurable Fonts

Google Fonts can be loaded dynamically at runtime:

```js
function loadGoogleFont(fontName) {
    const id = `gfont-${fontName.replace(/\s+/g, '-')}`;
    if (document.getElementById(id)) return;
    const link = document.createElement('link');
    link.id = id;
    link.rel = 'stylesheet';
    link.href = `https://fonts.googleapis.com/css2?family=${fontName.replace(/\s+/g, '+')}:wght@300;400;700&display=swap`;
    document.head.appendChild(link);
}
```

Font stored on the story record as `story.theme_font` (text, nullable). Null = inherit style default from `THEME_FONTS`.

**Suggested curated font list:**
`Righteous`, `Playfair Display`, `Cormorant`, `Space Grotesk`, `Raleway`, `Bebas Neue`, `DM Serif Display`

---

## Implementation Approach

```js
const MAP_THEMES = {
    a: {
        font: 'Raleway',
        bannerBg: 'bg-white/95',
        bannerText: 'text-slate-800',
        cardBg: 'bg-white/90',
        accent: '#d97706',
    },
    c: {
        font: 'Righteous',
        bannerBg: 'bg-transparent',
        bannerText: 'text-white',
        cardBg: 'bg-black/40',
        accent: '#ffffff',
    },
}
```

Theme passed via React context from StoryMapView — components read from it rather than hardcoded classes.

---

## Status

Partially prototyped. Map style switching implemented. Font-per-style implemented via `THEME_FONTS`. Full theme system (banner transparency, card bg, accent colour) not yet built.

**Prerequisite:** Upgrade mapbox-gl v2 → v3 to unlock full range of Mapbox Standard styles.
