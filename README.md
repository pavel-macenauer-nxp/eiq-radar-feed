# Maci Radar Feed

Weekly AI and software news

This repository holds the prompt that generates the feed and the JSON format of its issues.

| Path | Contents |
| --- | --- |
| `prompt/maci-radar.md` | The prompt. Its version is in the front matter. |
| `schema/v1/news-feed.schema.json` | The JSON structure of a feed, as JSON Schema. |
| `schema/v1/categories.json` | The category keys and the names to display for them. |
| `schema/v1/relevance.json` | The relevance keys and the names to display for them. |
| `schema/v1/tags.json` | The tags that stories can use. |
| `schema/v1/example.json` | A minimal valid feed. |
| `CHANGELOG.md` | Changes to the prompt and the schema. |

## Using the schema

Applications can read the schema from this repository or by URL:

    https://raw.githubusercontent.com/pavel-macenauer-nxp/maci-radar-feed/main/schema/v1/news-feed.schema.json

The `v1` path only receives compatible changes. These can add fields, so applications should ignore fields they do not know. The `stories` list and the `tags` of a story can be empty. An issue made before its week was over is partial: `generated` then falls on or before the `date_to` day, in UTC. The next run for that week replaces the file, so applications should reload it. To pin an exact version, replace `main` with a commit hash.

The texts are based on third-party web pages. Show every field as plain text, never as HTML. `summary` is Markdown, so sanitize the HTML that comes out of rendering it.

The schema's own version is in its `version` field. JSON Schema has no such keyword, so strict validators need to be told about it, e.g. `ajv.addKeyword("version")` in Ajv.

## Changing something

- **Prompt:** edit it and raise `version` in its front matter.
- **Schema, compatible change** (such as a new optional field): edit `schema/v1` and raise `version` in the schema and `schema_version` in `example.json`.
- **Schema, breaking change** (a field removed, renamed or newly required): copy it to `schema/v2`, point the prompt there, and leave `v1` in place for applications that still use it.
- **Tags:** add them to `schema/v1/tags.json`. Never rename or remove one, because filters in applications and older issues use it.
- **Name of a category or relevance level:** edit it in `schema/v1/categories.json` or `schema/v1/relevance.json`, and in the prompt. The key stays the same, so feeds and filters keep working.
- **Category and relevance keys:** adding, removing or renaming one is a breaking change. They appear in the prompt, the schema and `categories.json` or `relevance.json`, so change them together.

Record every change in `CHANGELOG.md`.
