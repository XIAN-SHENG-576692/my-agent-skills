---
name: parse-content
description: Distill supplied content into standalone, actionable technical files for LLM implementation. Use when asked to organize or condense source material for downstream LLMs.
---

# Parse-Content

## Layout

- `assets/`: Content assets (exclude large files from Git).
- `docs/`: Detailed documentation.
- `README.md`: Strict, user-focused entry point and routing reference, containing a lookup list of `<Topic/Intent>: [<Name>](<Path>)` entries.

## Workflow

- Distill source content into a dense, token-minimize technical format for LLM consumption.
- Partition outputs using appropriate file formats.
- Make every output standalone and actionable for downstream LLM implementation without needing the original source.
- Retain key terms, core meanings, and critical context.
- Mark details absent from the source content as `"not specified"` in the output instead of guessing.