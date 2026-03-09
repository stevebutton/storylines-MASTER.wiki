# Localisation — Per-Story Language Settings

## Overview

Storylines supports projects in multiple languages. Language is set **per story**, not globally — a user may run entirely French projects alongside entirely English ones. The system stores a base language choice plus a JSON blob of customisable string overrides, both on the `stories` table.

---

## Database Changes

Two new columns on `stories`:

| Column | Type | Default | Purpose |
|---|---|---|---|
| `story_language` | `text` | `'en'` | Base language code (`'en'`, `'fr'`, `'es'`) |
| `translations` | `jsonb` | `'{}'` | User-edited overrides for viewer-facing strings |

Migration: `docs/migrations/007-story-language.sql`

---

## Translatable Strings (Viewer-Facing Only)

The editor interface stays in English. Only strings the **reader/viewer** sees are translated.

| Key | English | French | Spanish |
|---|---|---|---|
| `chapter_prefix` | Chapter | Chapitre | Capítulo |
| `map_view` | Map View | Vue carte | Vista mapa |
| `story_view` | Story View | Vue récit | Vista relato |
| `library_view` | Library View | Médiathèque | Biblioteca |
| `end_label` | End | Fin | Fin |
| `back_to_beginning` | Back to Beginning | Retour au début | Volver al inicio |
| `follow_the_story` | Follow the Story | Suivre le récit | Sigue el relato |
| `project_timeline` | Project Timeline | Chronologie du projet | Cronología del proyecto |
| `thank_you` | Thank you for exploring this story | Merci d'avoir exploré cette histoire | Gracias por explorar esta historia |
| `more_stories` | More Stories | Plus d'histoires | Más historias |

---

## Architecture

### Translation Context

A lightweight React context (`StoryTranslationContext`) wraps `StoryMapView`. It exposes a `t(key)` helper that returns the translation override if present, falls back to the language default, then falls back to English.

```js
// Usage in any component
const { t } = useTranslation();
<span>{t('chapter_prefix')} 01</span>  // → "Chapitre 01" in French
```

No prop drilling. Components import `useTranslation()` directly.

### Language Defaults

A single config file (`src/utils/translationDefaults.js`) holds the pre-built defaults for all supported languages. When a user picks a language in Story Settings, the translation form auto-populates from this file. They can then edit any field to personalise.

---

## Story Settings — "Language Settings" Tab

Located in the Story Editor, as a new tab alongside other story settings.

**UI sections:**

1. **Base Language** — dropdown: English / Français / Español
   - Selecting a language pre-populates all translation fields with the built-in defaults for that language
   - Changing language re-populates (with a confirmation if fields have been edited)

2. **Translation Overrides** — a labelled form field for each key in the table above
   - Placeholder shows the default for the selected language
   - Empty field = use the default (no need to fill everything in)
   - Save button commits to the `translations` column on `stories`

---

## ZIP Import

The import panel (`MapDataImportPanel.jsx`) shows a **Language** selector that:
- Defaults to the story's current `story_language`
- Can be overridden for that import batch only (affects caption generation language for that run, does not change the story's permanent language setting)

---

## Caption Generation

`netlify/functions/generate-captions.js` reads `story_language` (or the per-import override) and injects:

```
Write all output in [French / Spanish / English].
```

into the Claude prompt. All three voice styles (Berger, Jobey, Fulton) carry across cleanly.

---

## Components Updated

| Component | Change |
|---|---|
| `StoryViewPill.jsx` | `t('map_view')`, `t('story_view')`, `t('library_view')` |
| `ScaleBar.jsx` | `t('chapter_prefix')`, `t('end_label')` |
| `StoryFooter.jsx` | `t('end_label')`, `t('back_to_beginning')`, `t('thank_you')`, `t('more_stories')` |
| `FullScreenImageViewer.jsx` | `t('follow_the_story')`, `t('project_timeline')` |
| `TextPanelCarousel.jsx` | `t('chapter_prefix')` in chapter title format |
| `StoryMapView.jsx` | Provides `StoryTranslationContext` with story translations |

---

## Files to Create / Modify

| File | Action |
|---|---|
| `docs/migrations/007-story-language.sql` | New — adds `story_language` + `translations` columns |
| `src/utils/translationDefaults.js` | New — built-in defaults for en / fr / es |
| `src/contexts/StoryTranslationContext.jsx` | New — context + `useTranslation()` hook |
| `src/components/editor/LanguageSettingsTab.jsx` | New — the settings UI |
| `src/pages/StoryMapView.jsx` | Add context provider wrapping render |
| `src/components/storymap/StoryViewPill.jsx` | Use `t()` for view labels |
| `src/components/storymap/ScaleBar.jsx` | Use `t()` for chapter prefix + end |
| `src/components/storymap/StoryFooter.jsx` | Use `t()` for footer strings |
| `src/components/storymap/FullScreenImageViewer.jsx` | Use `t()` for mode labels |
| `src/components/storymap/TextPanelCarousel.jsx` | Use `t()` for chapter prefix |
| `src/components/editor/MapDataImportPanel.jsx` | Add language selector to import UI |
| `netlify/functions/generate-captions.js` | Read language, inject into prompt |

---

## Adding More Languages

The system is language-agnostic. Adding a new language requires only:
1. Adding a row of ~10 default strings to `translationDefaults.js`
2. Adding the option to the language dropdown

No architectural changes needed.

---

## Status

**Planned** — design approved, not yet implemented.
