# AI Slide Editor

Refine AI-generated title, description, and extended content from within the slide editor.

---

## Recommended Approach: AI Tab + Preset Buttons

**Option 2 (AI tab) + Option 4 (preset buttons).**

The tab keeps the UI clean within the existing pattern. Presets cover 80% of use cases without typing. A free-text instruction field handles anything custom.

---

## Options Considered

### Option 1 — Per-field "Regenerate" buttons
Small AI wand button next to each field. Click opens a mini popover: optional instruction + Generate button. Calls a Netlify function with the current content + instruction, returns a revised version.

- **Effort:** Low
- **Best for:** Quick spot fixes ("make it shorter")

### Option 2 — AI tab ★ Recommended
Add a 4th tab "AI" alongside Content / Location / Media. Shows all three fields, an instruction input, and a Generate button. User reviews and clicks Accept to overwrite.

- **Effort:** Medium
- **Best for:** Reviewing and rewriting all three fields together

### Option 3 — Contextual side panel (chat-style)
Collapsible panel with conversation history. Iterative refinement over several turns.

- **Effort:** Higher
- **Best for:** Multi-turn refinement

### Option 4 — Quick-action preset buttons ★ Recommended (combine with Option 2)
Pre-wired: **Shorten** / **Expand** / **Change voice** / **Focus on location** / **Make more poetic**. Fixed system instructions, no typing needed.

- **Effort:** Low-medium

---

## Technical Notes

New Netlify function `netlify/functions/refine-slide.js`:

```js
// POST body:
{
  slide_id,
  field,               // 'title' | 'description' | 'extended_content' | 'all'
  instruction,         // e.g. "make it shorter"
  current_content,
  voice_style,         // optional
  story_context        // optional — title, chapter name, GPS coords
}
// Returns: { title, description, extended_content }
// User approves before save — does NOT auto-write to DB
```

- The existing `generate-captions` function is bulk/write-only — refinement needs a **read-modify-return** pattern
- **Streaming** possible with Netlify Functions — user sees text in real time
- Character limits: description ≤ 340 chars, extended_content ≤ 1100 chars

---

## Status

Not yet implemented. Concept only.
