# Working Protocol

How Claude Code and Steve work together on Storylines.

---

## Core Principle

**Small issues don't interrupt flow.** Sessions stay focused on the big picture. Minor bugs, tweaks, and polish get filed as issues and batched for later. We keep moving forward.

---

## Session Structure

**Start of session**
- Check git status and review open issues
- Agree on one or two clear goals for the session
- Decide what moves to the active agenda vs stays parked

**During the session**
- Claude executes without detours unless a real blocker hits
- Minor things noticed along the way → "noted — filing as an issue" and move on
- Plan presented and approved before any non-trivial edit

**End of session**
- Commit and push completed work
- Update relevant wiki pages
- File anything noticed during the session as issues

---

## What Gets Filed, Not Fixed

- Visual inconsistencies and polish
- Edge cases that don't break core functionality
- "While we're here" improvements
- Anything that would take the session off course

## What We Stop For

- Data loss risk
- Broken core user journey (can't load story, can't save, can't navigate)
- Security issues
- Something that will compound if not fixed now

---

## Code Changes

- Plan presented before editing — Steve approves before files are touched
- Commit + push directly after a completed feature or fix
- One commit per logical change, clear message
- Non-trivial work gets an issue first — commits reference it (`fixes #n`)

## Issues

- Bugs filed with reproduction steps
- Concepts and future work filed with `enhancement` label — tracked but not blocking
- Issue number referenced in commits where applicable

## Wiki

- New feature built → relevant wiki page updated in the same session
- New concept discussed → stub wiki page created before the session ends
- Architecture decisions documented before the session ends

---

## Communication

- **Steve sets priority** — "fix this now" vs "note it for later"
- **Claude flags risk** — anything destructive or hard to reverse is flagged explicitly and waits for confirmation
- **Ambiguous requests** — Claude states interpretation before acting, not after

---

*Established March 2026. Adjust as we go.*
