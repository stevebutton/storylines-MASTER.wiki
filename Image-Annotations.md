# Image Annotations (Slide Tooltips)

**Status:** Concept — under consideration

---

## Idea

In Story View, a user can click any point on a slide image and place a labelled tooltip pin at that location. Pins persist with the slide and are visible to readers in the published story.

---

## How It Would Work

**Authoring (editor)**
- Click on a slide image to place a pin
- A small input appears to enter the tooltip text
- Pins can be repositioned (drag) or deleted
- Multiple pins per image supported

**Viewing (published story)**
- Pins appear as small icons overlaid on the image
- Hover or tap a pin to reveal the tooltip text
- Framer Motion entrance animation on tooltip open

---

## Data Model

One database migration required — add an `annotations` JSONB column to the `slides` table:

```sql
ALTER TABLE slides ADD COLUMN annotations jsonb DEFAULT '[]'::jsonb;
```

Each annotation object:
```json
{ "x": 42.5, "y": 31.0, "text": "Lake Victoria" }
```

`x` and `y` are percentages of the image container (0–100), so pins scale with the displayed image size.

---

## Technical Considerations

**Coordinate system**
Clicks are recorded as percentages of the image container dimensions using `getBoundingClientRect()`. This makes pins resolution-independent.

**Object-fit: cover caveat**
Images displayed with `object-fit: cover` are cropped differently at different viewport widths. A pin placed at the editor's screen size may drift slightly on narrower screens. Two mitigations:
1. Switch annotated slides to `object-fit: contain` — full image always visible, coordinates always exact
2. Accept minor drift for decorative labels (usually imperceptible)

**Rendering**
Pins rendered as `position: absolute` children of a relative wrapper over the image:
```jsx
<div style={{ position: 'absolute', left: `${ann.x}%`, top: `${ann.y}%` }}>
  <PinIcon />
  <Tooltip>{ann.text}</Tooltip>
</div>
```

---

## Effort Estimate

Medium — approximately one day of focused work:
- DB migration
- Editor click-to-place UI (place, edit, delete)
- Viewer pin + tooltip component
- Animation polish

---

## Potential Use Cases

- Label geographic features in field photography
- Annotate diagrams or infographics embedded as slides
- Highlight people, equipment, or locations in documentary images
- Interactive "spot the detail" moments in educational content
