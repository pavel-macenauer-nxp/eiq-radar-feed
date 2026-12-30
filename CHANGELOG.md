# Changelog

The prompt and the schema are versioned separately, both with [semantic versioning](https://semver.org/).

## Prompt

### 1.0.0 (2026-12-30)

Initial release.

- One issue per week, Monday to Sunday in UTC. `WEEK` selects the last full week or the week of a given date. A week that is not over yet gives a partial issue up to the time of the run.
- Edge AI is the main focus and general AI the second, for engineers at a semiconductor company focused on edge AI.
- Sources are grouped and linked, with rules for original sources, newsletters and stories found elsewhere.
- Four relevance levels, eight categories and a fixed list of tags.
- Each run writes `eiq-radar-[start date]-[end date].json` and a log with the same name ending in `.log.md`.

## Schema

### 1.0.0 (2026-12-30)

Initial release.

- An issue has `schema_version`, `prompt_version`, `summary`, `generated`, `date_from`, `date_to`, `story_count` and `stories`.
- A story has `id`, `title`, `content`, `url`, `source`, `category`, `relevance`, `timestamp` and `tags`.
- `category` and `relevance` hold fixed keys. `categories.json` and `relevance.json` have the names to display, and `tags.json` has the list of tags.
- Unknown fields are allowed, so that later 1.x versions can add fields.
