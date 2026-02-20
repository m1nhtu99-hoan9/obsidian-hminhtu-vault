# Vault Conventions

## Structure
- Keep notes in the vault root whenever possible (flat structure).
- Keep supporting files in folders like `Templates/` and `Attachments/`.

## Reference Notes
- Use `Templates/Reference Template.md` for generic sources.
- Use `Templates/Book Template.md`.
- Required frontmatter:
  - `categories: [[References]]`
  - `reference_type` (for example: `Book`, `Blog`, `Paper`, `Note`)
  - `status` must be one of: `reading`, `read`, `abandoned`, `to-read`
- Optional frontmatter:
  - `via` for source/discovery links (Goodreads, blog, recommendation list, etc.).
  - `plan` to link a reference to a plan note, e.g. `[[Reading Plan Tech 2026]]`.
- Prefer one file per source named with the source title.

## Concept Cluster Notes
- Use `Templates/Concept Cluster Template.md`.
- `Templates/Book Chapter Template.md` is kept as a compatible alias, but now uses concept-cluster fields.
- Required frontmatter:
  - `categories: [[Concept Clusters]]`
  - `cluster: <topic name>`
  - `references: [ [[Reference A]], [[Reference B]], ... ]`
- Concept-cluster notes are where cross-source synthesis and contemplation happen.

## Linking
- Link each concept-cluster note to all relevant references.
- Reference notes should include a concept-cluster index when useful.

## Topic Indexes
- Keep domain index notes in `Indexes/`.
- Use `Indexes/Software Architecture and Distributed Systems.md` as the main hub for this topic.

## Journal Notes
- Journal entries live in `Journaling`.
- Use command: `Daily notes: Open today's daily note`.
- Daily note format is set to `YYYYMMDD HHmm`, so new files are titled like `20260220 1125`.
- Daily note template: `Templates/Journal Template.md`.
- Use `Bases/Journal.base` to view entries and filter by the `month` property (format `YYYY-MM`).

## Nested Categorisation (Optional)
- Backward compatibility: keep storing notes in the root unless a workflow needs folders; nested categorisation here refers to the `categories` frontmatter value.
- New templates:
  - `Templates/Project Idea Template.md` uses `categories: [[projects/ideas]]`
  - `Templates/Project Decision Log Template.md` uses `categories: [[projects/decision_logs]]`
  - `Templates/Writing Idea Template.md` uses `categories: [[writings/ideas]]`
  - `Templates/Writing Draft Template.md` uses `categories: [[writings/drafts]]`
