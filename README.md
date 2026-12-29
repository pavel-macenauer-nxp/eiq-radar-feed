# eiq-radar-feed

Prompt and data format for eIQ Radar, a weekly AI news feed in JSON.

| Path | Contents |
| --- | --- |
| `prompt/eiq-radar.md` | The prompt. Its version is in the front matter. |
| `schema/v1/news-feed.schema.json` | The JSON structure of a feed, as JSON Schema. |
| `schema/v1/example.json` | A minimal valid feed. |
| `CHANGELOG.md` | Changes to the prompt and the schema. |

## Using the schema

Applications can read the schema from this repository or by URL:

    https://raw.githubusercontent.com/pavel-macenauer-nxp/eiq-radar-feed/main/schema/v1/news-feed.schema.json

To pin an exact version, replace `main` with a tag such as `schema-v1.0.0`.

## Changing something

- **Prompt:** edit it, raise `version` in its front matter, and tag the commit `prompt-vX.Y.Z`.
- **Schema, compatible change** (such as a new optional field): edit `schema/v1`, raise the version in `$comment`, and tag `schema-v1.Y.Z`.
- **Schema, breaking change** (a field removed, renamed or newly required): copy it to `schema/v2`, point the prompt there, and leave `v1` in place for applications that still use it.
- **Categories and relevance levels** appear in both the prompt and the schema, so change them together.

Record every change in `CHANGELOG.md`.
