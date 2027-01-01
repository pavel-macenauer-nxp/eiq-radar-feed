# Changelog

The prompt and the schema are versioned separately, both with [semantic versioning](https://semver.org/).

## Prompt

### 1.3.0 (2027-01-02)

- The feed is now called Maci Radar Feed, and the prompt moved to `prompt/maci-radar.md`.
- File names now start with `maci-radar`. Earlier issues were renamed too, so applications that load feeds by name need the new prefix.

### 1.2.0 (2026-12-30)

- A run can use additional sources supplied from outside the prompt, such as websites, files or saved newsletters. Private ones are never linked or quoted, and the log names them only in general terms.

### 1.1.0 (2026-12-30)

- When dates disagree, the date on the article's own page counts. For a reprint, the date of the original counts.
- `source` of a site that is not listed in the prompt is spelled as in earlier issues in `feeds/`. New names are noted in the log.

### 1.0.0 (2026-12-30)

Initial release.

- One issue per week, Monday to Sunday in UTC. `WEEK` selects the last full week or the week of a given date. A week that is not over yet gives a partial issue up to the time of the run.
- Edge AI is the main focus and general AI the second, for engineers at a semiconductor company focused on edge AI.
- Sources are grouped and linked, with rules for original sources, newsletters and stories found elsewhere.
- Four relevance levels, eight categories and a fixed list of tags.
- Each run writes `maci-radar-[start date]-[end date].json` and a log with the same name ending in `.log.md`.

## Schema

### 1.0.1 (2027-01-02)

- The title is now Maci Radar Feed. The `$id` and the URL follow the repository's new name. The structure is unchanged.

### 1.0.0 (2026-12-30)

Initial release.

- An issue has `schema_version`, `prompt_version`, `summary`, `generated`, `date_from`, `date_to`, `story_count` and `stories`.
- A story has `id`, `title`, `content`, `url`, `source`, `category`, `relevance`, `timestamp` and `tags`.
- `category` and `relevance` hold fixed keys. `categories.json` and `relevance.json` have the names to display, and `tags.json` has the list of tags.
- Unknown fields are allowed, so that later 1.x versions can add fields.
