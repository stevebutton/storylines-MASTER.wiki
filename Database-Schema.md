# Database Schema

Supabase (PostgreSQL). All tables have Row Level Security enabled.

---

## `stories`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `title` | text | |
| `subtitle` | text | |
| `story_description` | text | |
| `author` | text | |
| `hero_image` | text | URL |
| `hero_video` | text | URL |
| `hero_video_loop` | boolean | |
| `hero_type` | text | `'image'` or `'video'` |
| `thumbnail` | text | URL |
| `coordinates` | float[] | `[lat, lng]` — initial map position |
| `zoom` | float | |
| `bearing` | float | |
| `pitch` | float | |
| `map_style` | text | Key into `MAP_STYLES` (e.g. `'a'`, `'f'`) |

---

## `chapters`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `story_id` | uuid | FK → stories |
| `name` | text | Chapter display name |
| `description` | text | Chapter intro shown on title card |
| `order` | integer | Sort order |
| `alignment` | text | |
| `route_geometry` | jsonb | Computed route coordinates |
| `coordinates` | float[] | `[lat, lng]` — chapter activation map position |
| `zoom` | float | |
| `bearing` | float | |
| `pitch` | float | |
| `fly_duration` | float | Seconds |
| `map_style` | text | Per-chapter style override |
| `is_sample` | boolean | |
| `created_date` | timestamptz | |
| `updated_date` | timestamptz | |

---

## `slides`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `chapter_id` | uuid | FK → chapters |
| `order` | integer | Sort order within chapter |
| `title` | text | |
| `description` | text | ≤ 340 chars (AI-generated) |
| `extended_content` | text | ≤ 1100 chars (AI-generated) |
| `location` | text | Display location name |
| `coordinates` | float[] | `[lat, lng]` — flyTo target + marker position |
| `image` | text | URL (note: `image` not `image_url`) |
| `background_image` | text | URL |
| `video_url` | text | YouTube, Vimeo, or direct URL |
| `video_thumbnail_url` | text | |
| `pdf_url` | text | |
| `capture_date` | timestamptz | EXIF-sourced, read-only |
| `story_date` | date | Editable contextual date for Timeline mode; defaults to `capture_date::date` |
| `zoom` | float | |
| `bearing` | float | |
| `pitch` | float | |
| `fly_duration` | float | |

---

## Migrations

Migration files live in `docs/migrations/`.

| File | Description |
|---|---|
| `002-slide-dates.sql` | Adds `capture_date` (timestamptz) and `story_date` (date) to slides |

Run migrations in the Supabase SQL editor.

---

## Storage

- Media bucket: `media` (images, PDFs, videos)
- RLS INSERT policies added for: `stories`, `chapters`, `slides`, `media` bucket
