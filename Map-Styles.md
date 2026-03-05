# Map Styles

## Available Styles

| Key | Name | Mapbox URL |
|---|---|---|
| `a` | Style A | `mapbox://styles/stevebutton/clummsfw1002701mpbiw3exg7` |
| `b` | Style B | `mapbox://styles/stevebutton/cktf8ygms085117nnzm4a97d0` |
| `c` | Style C | `mapbox://styles/stevebutton/ckn1s2y342eq018tidycnavti` |
| `d` | Style D | `mapbox://styles/stevebutton/cmm9edvor004m01sc0wyug8vz` |
| `e` | Style E | `mapbox://styles/stevebutton/cmmanazrf000f01qvaghi0jhv` |
| `f` | Plouer | `mapbox://styles/stevebutton/cmmd2lwzp001m01s24puoahpd` |
| `g` | Sauri | `mapbox://styles/stevebutton/cmmd3clf0001o01s2biib8ju2` |

Styles are defined in `src/components/storymap/MapContainer.jsx` and mirrored in `src/components/editor/TabbedContentEditor.jsx` and `src/components/editor/EmbeddedLocationPicker.jsx`.

---

## Where Map Style is Set

- **Story level** — `stories.map_style` column; applies globally unless overridden per chapter
- **Chapter level** — `chapters.map_style` column; overrides the story-level style for that chapter
- **Editor** — Map Style selector in Story Settings tab (TabbedContentEditor) and Chapter editor

---

## Designing Custom Styles

Use the Mapbox Cartogram tool to create or modify styles:
[apps.mapbox.com/cartogram](https://apps.mapbox.com/cartogram/#13.01/40.7251/-74.0051)

Once published in Mapbox Studio, add the new style URL to the `MAP_STYLES` objects in:
- `src/components/storymap/MapContainer.jsx`
- `src/components/editor/TabbedContentEditor.jsx` (`MAP_STYLES_CONFIG`)
- `src/components/editor/EmbeddedLocationPicker.jsx`
- `src/components/editor/ChapterEditor.jsx` (dropdown `SelectItem`)

---

## Theme System

Style C (dark cartographic) pairs with **Righteous** font. Style A (light) pairs with **Raleway**. This is handled via `THEME_FONTS` in `StoryChapter.jsx` and `StoryMapBanner.jsx`.

See [[Story Templates]] for the full theme concept and planned per-story font selection.
