# Library — Vision & Architecture

## The Core Insight

The story is not the product. It is the entry point.

Storylines is not a storytelling tool with document attachments. It is a **spatial knowledge platform** where a narrative map orients stakeholders to a subject, and a shared library accumulates the living evidence around it over time.

The story sets the scene quickly and authoritatively. The library is where the ongoing value lives — contributed to, built upon, and shared by multiple stakeholders as the subject evolves.

---

## The Reference Case: Gulf of Guinea

A project for the EU on Maritime Security in the Gulf of Guinea. Seven African nations as stakeholders. The story narrates the themes — geography, actors, incidents, policy context. But the value to the stakeholders is the ability to access and contribute documents, reports, data, and media as the situation evolves. The narrative stays relatively constant. The library grows continuously.

The architect equivalent: a story documents the project journey — site, concept, design evolution. The library accumulates drawings, reports, decisions, site photos, correspondence, planning documents — contributed by architect, client, consultants, contractors over the life of the project.

**In both cases:** the story orients, the library substantiates.

---

## What This Means for the Application

The current three views — Map, Story, Timeline — are three ways to read authored content. The Library is a fourth dimension of a different type:

| View | Nature | Who controls it |
|---|---|---|
| **Map** | Geographic orientation | Author |
| **Story** | Narrative arc | Author |
| **Timeline** | Temporal arc | Author |
| **Library** | Living knowledge base | Author + Stakeholders |

The first three are authored and relatively stable. The Library grows beyond the author. It is the collaboration layer.

---

## Core Capabilities (Target State)

### 1. Project-level, not slide-level
The library belongs to the story/project as a whole, not to individual slides. A document may be relevant to multiple chapters, or to no specific chapter — it belongs to the project.

Slides can still reference specific documents (the current PDF-per-slide attachment), but the library is the canonical home for all project documents.

### 2. Organised, not just listed
Documents need structure. Organisation options (not mutually exclusive):
- **By chapter/theme** — mirrors the story structure
- **By contributor/country/organisation** — mirrors the stakeholder structure
- **By document type** — reports, drawings, data, media, correspondence
- **By date** — chronological accumulation, most recent first
- **By tag** — flexible, author-defined

### 3. Contribution flow
Stakeholders can upload. This is the defining capability. The library is not a static repository managed only by the author — it is a shared space.

Contribution model options:
- **Open** — any stakeholder with access can upload
- **Curated** — author approves before documents appear
- **Structured** — contributors upload to specific sections (e.g. each country uploads to their own section)

### 4. Discovery — living, not static
When new content is added, stakeholders should know. Options:
- "Recently added" section at the top of the library
- Visual indicator on the library entry point ("3 new documents")
- Optional email notification to stakeholders

### 5. First-class navigation
The library is not buried inside a slide. It is accessible at any point in the story experience — from Map View, Story View, Timeline View. It is a persistent entry point in the navigation.

---

## Identity & Access

This is the foundational question. Contributors need to be someone.

### Options

**Option A — Invited users (accounts)**
Stakeholders are invited by the story author and create accounts. Access is controlled per story. Contributors are identified by name/organisation. Most powerful, most friction.

**Option B — Link-based access**
The author generates a shareable link (with optional password). Anyone with the link can access the library. Contributors identify themselves on upload (name, organisation — no account required). Low friction, less control.

**Option C — Hybrid**
Public read access via link. Contribution requires an account (invited). Balances openness with accountability.

**Recommended first version:** Option B or C. The friction of account creation is a significant barrier for NGO/government stakeholders in diverse contexts. Link-based read access with a simple self-identification on upload is more realistic for the target use case.

---

## Relationship to Current PDF Implementation

The current system: slides have an optional `pdf_url` field. A PDF viewer opens within the fullscreen slide view.

This is a **slide-level attachment**, not a library. It should coexist with the library, not be replaced by it:

- **Slide PDF** — a specific document directly relevant to this slide's content. Appears inline in the slide experience.
- **Library document** — a project resource that exists independently of any specific slide. Accessible from anywhere.

Documents can be both — a library document can also be attached to a relevant slide.

---

## Navigation Integration

The library needs a persistent entry point in the story experience. Current navigation structure:

```
StoryMapBanner (top)
StoryViewPill (bottom-left) → Map / Story
```

The library needs to live at this level — not deeper. Options:

- **Third segment in StoryViewPill** — Map / Story / Library
- **Dedicated icon in StoryMapBanner** — persistent across all views
- **Floating library button** — always accessible, doesn't compete with view switching

The right answer depends on how frequently stakeholders move between the story and library within a session. If the library is the destination (you arrive at the story, go straight to the library), it needs to be prominent. If it's secondary (you read the story, then dip into the library), it can be less prominent.

---

## First Version — Realistic Scope

A first version that delivers the core value without building everything:

### Must have
- Project-level document library (not per-slide)
- Upload by author and invited contributors (link-based)
- Basic organisation — by date, with optional chapter/theme tag
- "Recently added" prominence
- Accessible from all three story views
- Simple contributor identification on upload (name, organisation — no account)

### Defer to v2
- Approval/curation workflow
- Email notifications
- Fine-grained permissions per section
- Full account/identity system
- Cross-story library (documents shared across multiple projects)

---

## Open Questions

1. **Storage** — documents go into Supabase storage (existing `media` bucket) or a separate bucket with different access rules?
2. **File types** — PDF only (current), or any file type (Word, Excel, shapefiles, images)?
3. **Size limits** — Supabase storage has limits; large CAD/GIS files may need external storage (S3, Dropbox link)
4. **Versioning** — if a document is updated, do we keep previous versions?
5. **Search** — full-text search within the library? Critical at scale, complex to implement.

---

## Map → Story → Library Journey

The intended user journey for a first-time stakeholder:

```
Receive link → Land on Map View (orientation)
    ↓
Story View (narrative — what this is about)
    ↓
Library (the living resource — what's here, what's new, contribute)
```

The story builds context and credibility. The library delivers ongoing value. The map provides the geographic anchor throughout.

This journey should feel designed, not accidental. The transition points — map to story, story to library — are where the experience either coheres or falls apart.

---

## Media Expansion — Architecture Decision

### The question
Should photos and videos uploaded during story creation auto-populate the Library, or should the Library be a separately curated media store?

### Decision: Curated (Option B)
**The Library is an explicit, curated asset store — not a mirror of slide content.**

Auto-populating from slides creates noise (every background image, every draft video appears), breaks the intentional nature of the library ("things worth keeping and sharing"), and muddies the metadata model (slide captions are not library descriptions).

### Implementation approach
- Add `media_type` column to the `documents` table: `pdf` | `image` | `video`
- Upload images and videos directly to the Library, or use "Save to Library" from within the slide editor
- Library assets can be independently titled, described, tagged, and shared
- Attaching a library asset to a slide remains optional (slide PDF attachment model continues to work as-is)
- Schema change: one migration, one new column — no table rename or data migration needed

### What this means for the UI
- Library grid gains a media-type filter: **All | Documents | Photos | Videos**
- Thumbnail component adapts per type: `PdfThumbnail` for PDFs, `<img>` for images, video poster frame for videos
- Upload dialog gains a file-type selector (or auto-detects from MIME type)

---

## Share Pack — Concept

A "Share Pack" lets an author select specific library items and generate a shareable URL that requires no login.

### User flow
1. Author enters share mode → cards become selectable (checkbox on hover)
2. Author selects the items they want to share
3. Author clicks "Create Share Link" → a `share_packs` record is created with selected item IDs
4. A public URL `/share/:packId` is generated — recipient sees a clean, read-only gallery with view/download

### Schema
```sql
CREATE TABLE share_packs (
    id          text PRIMARY KEY,
    story_id    text REFERENCES stories(id),
    title       text,
    created_at  timestamptz DEFAULT now()
);

CREATE TABLE share_pack_items (
    pack_id     text REFERENCES share_packs(id) ON DELETE CASCADE,
    document_id text REFERENCES documents(id) ON DELETE CASCADE,
    PRIMARY KEY (pack_id, document_id)
);
```

### Access model
Share pack URLs are public (no auth required) — read/download only. Supabase RLS policy: `SELECT` on `share_packs` and `share_pack_items` allowed for `anon` role; storage bucket URLs are already public.

---

## Build Roadmap

| Phase | What | Status |
|---|---|---|
| **1** | Edit title/description/category on existing docs | ✅ Done |
| **2** | `media_type` column; image + video upload in Library | Pending |
| **3** | Filter/sort by media type | Pending (blocked by Phase 2) |
| **4** | Share Pack — select items, generate shareable link | Pending |
| **5** | Stakeholder contribution (link-based upload, self-ID) | Future |

---

*Established March 2026. Media architecture and Share Pack sections added March 2026.*
