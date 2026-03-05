# Navigation Architecture

## The Design Principle

The map is not a view. It is the permanent foundation.

Everything in Storylines exists in relation to a geographic context. The map should never be destroyed, reloaded, or replaced — it is the substrate that all layers sit above. Navigating between Story, Library, and Map is not moving between destinations. It is adjusting how much of the map is visible and what layer of content is foregrounded.

---

## The Three Layers

```
┌─────────────────────────────────────┐
│           LIBRARY LAYER             │  ← contributed knowledge, documents
├─────────────────────────────────────┤
│            STORY LAYER              │  ← authored narrative, slides
├─────────────────────────────────────┤
│             MAP LAYER               │  ← always alive, always behind
└─────────────────────────────────────┘
```

| Layer | Nature | Who controls it | Entry point |
|---|---|---|---|
| **Map** | Geographic orientation | Author | Always present |
| **Story** | Narrative arc | Author | Story View pill |
| **Library** | Living knowledge base | Author + Stakeholders | Library button (persistent) |

The Map layer is never dismissed — it is always rendered. Story and Library are panels that slide over it, independently or in combination.

---

## Layer Relationships

### Map ↔ Story
These are the two reading modes of the same content. Story slides over the map — the map remains visible at the edges or fully behind the story panel, maintaining geographic grounding. Dismissing Story reveals the map in its current state, exactly as the user left it.

### Map ↔ Library
Library is a different kind of layer — less about the narrative journey, more about direct resource access. It can be accessed from any state (while on the map, while in Story View) without disrupting the current view state.

### Story ↔ Library
A reader in Story View should be able to open the Library without losing their place in the story. The Library could slide in alongside Story (panel-within-panel), or replace it temporarily with a clear path back. The story position is preserved.

### The key rule
**Layers are additive, not exclusive.** Opening Library doesn't close Story. Closing Library returns you to exactly where you were — Story or Map — not to a generic home state.

---

## Navigation Model

### Single persistent shell
All three layers live within a single route and a single persistent shell component. The map is always mounted. Layers are rendered conditionally above it — never via full route navigation.

```
/StoryMapView?id=[storyId]              ← the only URL needed for the reading experience
/StoryMapView?id=[storyId]&view=story   ← deep-linkable story entry
/StoryMapView?id=[storyId]&view=library ← deep-linkable library entry (stakeholder link)
```

URL query params reflect the active layer state so deep links work (a stakeholder link can land directly in the Library), but navigation within the experience is state-driven, not route-driven.

### What persists across all layers
- The Mapbox instance (never remounted)
- The StoryMapBanner (top bar — story title, navigation)
- The map camera position (where the map is pointing when you switch layers)
- The story position in Story View when Library opens over it

### What changes per layer
- Which panel/overlay is visible
- The sub-navigation controls (StoryViewPill sub-pill content)
- The bottom filmstrip and ScaleBar (Story layer only)

---

## Transition Design

### Map → Story
Story panel slides up from the bottom or in from the right. The map remains visible, potentially dimmed slightly. The transition is an animation, not a page load. Duration: ~400ms.

### Story → Map
Story panel slides away. Map is revealed in its current camera state — exactly where it was. Instant reorientation.

### Any layer → Library
Library panel slides in from the right (or bottom on a future mobile implementation). Does not disturb the current layer beneath it. A close button on the Library returns to the previous state.

### Deep link to Library
Stakeholder arrives via `/StoryMapView?id=X&view=library`. Map loads, Library panel opens immediately. Map is alive behind it — the geographic context is always present even if the user never consciously looks at it.

---

## Navigation Controls

### StoryViewPill (bottom-left)
Currently: Map / Story toggle.
Becomes: Map / Story — unchanged. Library gets its own entry point.

**Rationale:** Library is a different type of action from switching reading modes. Mixing it into the view switcher risks hiding it (small pill) or making the pill too complex. Library access should be prominent and always available.

### Library Entry Point
A persistent **Library button** — visible in the StoryMapBanner across all layers. This gives it top-level prominence appropriate to its importance as the collaboration layer.

```
StoryMapBanner:  [Story Title]  ···  [Library 📁]  [Edit]  [Share]
```

The Library icon shows a badge count when new documents have been added since the user's last visit.

### FullscreenNavPill (Story layer)
Unchanged — prev/next, mode toggle (Picture/Story/Timeline), close. Close returns to Map.

---

## URL & Deep Linking Strategy

| URL | Landing state | Use case |
|---|---|---|
| `/StoryMapView?id=X` | Map layer | Default story entry |
| `/StoryMapView?id=X&view=story` | Story layer | Direct story link |
| `/StoryMapView?id=X&view=story&slideId=Y` | Story layer, specific slide | Share a specific slide |
| `/StoryMapView?id=X&view=library` | Library layer over map | Stakeholder collaboration link |

The `view` param is read on mount and sets the initial layer state. After that, navigation is purely state-driven.

---

## Implementation Approach

### Phase 1 — Story as overlay (no Library yet)
Restructure StoryFullscreen from a separate route into an overlay panel within StoryMapView. This restores the original smooth map→story transition and is the prerequisite for everything else.

**Scope:** Medium. See assessment in git history / issue tracker.

**What changes:**
- StoryFullscreen.jsx retired as a route — its UI becomes `<StoryOverlay>` rendered inside StoryMapView
- Data loading consolidated — StoryMapView already loads all required data
- StoryViewPill: replace `<Link>` navigation with state callback
- ScaleBar, FilmstripBar, mode switching: wired to overlay state in StoryMapView
- `?view=story` query param sets initial state on load

### Phase 2 — Library panel
Add the Library layer within the same shell. Library has its own data (documents, contributors) but shares the story context already loaded.

**What this requires Phase 1 to have established:**
- The persistent shell pattern (map + layers)
- The layer state management system
- The StoryMapBanner with extensible action slots
- The principle that layers don't destroy each other

### Phase 3 — Deep linking & stakeholder flow
- `?view=library` lands stakeholders directly in Library
- Contribution flow (upload, identify)
- New document badge on Library entry point

---

## What This Means for Current Work

**Do not refactor Story View in isolation.** The correct scope is Phase 1 above — Story as overlay — designed from the start to accommodate Library as Phase 2. The additional cost over a Story-only refactor is minimal (mostly naming conventions and leaving the right hooks in place). The cost of doing it wrong and restructuring again is high.

**The StoryFullscreen route** can remain as a legacy redirect for any existing links, pointing to `/StoryMapView?id=X&view=story`.

---

## Open Questions

1. **Mobile** — this architecture is designed desktop-first. The layer model may need different transitions on mobile (full-screen takeover rather than overlay).
2. **Library alongside Story** — can Library and Story be open simultaneously? Or does opening Library pause/hide Story? Needs UX decision before implementation.
3. **Map visibility in Story layer** — how much of the map is visible behind Story content? Original implementation had the map visible at the sides. Worth defining precisely.
4. **StoryMapBanner in Story layer** — does the banner persist visually when Story is open, or does Story cover it? Currently Story covers everything.

---

*Established March 2026.*
