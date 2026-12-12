# Skill contract

The [release workflow](../.github/workflows/release.yml) packages each `skills/<skill-name>/` independently. Keep all runtime dependencies within that directory.

- `SKILL.md` YAML frontmatter — lowercase hyphen-separated `name` matching the directory, nonempty `description` covering task and invocation conditions.
- Instructions — inputs, missing-information handling, outputs and completion criteria. Preserve existing output and language conventions unless asked to change them. Document language defaults and overrides.
- Supporting files — include only required scripts, references and assets. Link them relative to the skill directory and specify when to read them. Keep core instructions concise. Use synthetic sample data.
- Optional `agents/openai.yaml` — align display name and description with skill behavior.
