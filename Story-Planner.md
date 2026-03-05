# Story Planner (Desktop)

> **Status: Deferred** — parked for future development. Active focus is mobile capture workflow.

---

## The Problem It Solves

The current workflow has a gap between "blank story" and "full editor". StoryEditor is a finishing tool — it expects content to exist. Story Planner solves *planned capture* — you know the story arc before you leave.

```
Plan (desktop) → Capture (mobile) → Edit (desktop) → Publish
```

---

## How It Differs from StoryEditor

| | Story Planner | StoryEditor |
|---|---|---|
| Purpose | Define structure | Polish content |
| Primary input | Map clicks, text outline | Media uploads, rich text |
| Media required | No — placeholder-first | Yes |
| Session length | Short (2–5 min) | Long |
| Mental model | "Planning a future story" | "Finishing an existing story" |

---

## Core Capabilities

### Map-first chapter creation
Click points on a Mapbox map to drop chapter anchors. Name each one. The map interaction defines the geographic arc — the route becomes the skeleton.

### Chapter cards with placeholder state
Cards clearly signal "no content yet" — ready for mobile capture or manual upload.

### Drag to reorder
Rearranging chapters is the main creative act at this stage.

### Outline import
Paste a plain text or markdown list of chapter ideas; the tool scaffolds the chapter structure.

### AI scaffolding (optional, later)
Describe the story in a sentence. Get a suggested chapter breakdown.

---

## What It Should NOT Include

Deliberately excluded:
- Media upload or management
- Detailed text / description editing
- Map style choices
- PDF attachments
- Slide-level detail

All of that belongs in StoryEditor.

---

## Architecture: Separate Tool

Story Planner should be a **separate page**, not a responsive variant of anything. Reasons:

1. **Incompatible interaction paradigms** — desktop is map-first, keyboard/mouse, landscape. Mobile is camera-button-first, portrait, short sessions.
2. **Responsive design is for layout, not different workflows**
3. **Different component needs** — map-click interaction layer, drag-and-drop, outline parser

**Shared layer:**
- Supabase CRUD utilities
- `generateId`, GPS utilities
- Same underlying data model

---

## Open Questions

- Does it live as a panel within StoryEditor, or a completely separate entry point?
- Should it import from an existing story (reorder/restructure) or only create new?
- Should there be a "no map" mode for purely narrative stories?
