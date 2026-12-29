# Changelog

The prompt and the schema are versioned separately, both with [semantic versioning](https://semver.org/).

## Prompt

### 1.2.0 (2026-12-29)

- Edge AI is the main focus and general AI the second, each with its own source group and links.
- The target audience is engineers at a semiconductor company focused on edge AI.
- Added edge AI sources, Anthropic News, Google AI Blog and Meta AI Research Blog.
- Newsletters are used to find stories, and the link goes to the original source.
- Replaced the conflicting source rules, and limited stories found outside the list to 3 per issue.
- Models and platform releases from the big AI labs moved from 3rd to 2nd priority.

### 1.1.0 (2026-12-29)

- The dates are now settings that default to the last full week, Monday to Sunday.
- Removed the stray "days from today" from the date rule.

### 1.0.0 (2026-12-29)

- First version. The JSON structure moved out of the prompt into the schema.

## Schema

### 1.0.0 (2026-12-29)

- First version, with the fields from the original prompt.
