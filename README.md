# My Agent Skills

[Git Interaction Audit](skills/git-interaction-audit/SKILL.md) helps reviewers trace a Git change back to your instructions. It drafts a commit message with your verbatim requests, sensitive spans redacted, plus invoked skills, work performed, checks, model and limitations.

[Compact Docs](skills/compact-docs/SKILL.md) helps you write concise, LLM-first documentation. Invoke `$compact-docs` when drafting or tightening documentation that needs to preserve context, constraints, and actionable details.

[Parse Content](skills/parse-content/SKILL.md) turns supplied material into standalone technical files for LLM implementation. Invoke `$parse-content` to organize content and mark missing details explicitly.

[Harness Engineering](skills/harness-engineering/SKILL.md) defines a repository layout for LLM entry points, routing indexes, and supporting documentation. Invoke `$harness-engineering` when setting up that layout.

[C99 Library Generator](skills/c99-library-generator/SKILL.md) guides the design and implementation of Jinja2 generators for C99 libraries. Invoke `$c99-library-generator` for type-specific functions, compile-time overrides, and concrete or prefix-only releases.

## Install

- **Skills CLI** — install [Node.js](https://nodejs.org/), then run the command below. See [supported assistants and options](https://github.com/vercel-labs/skills).
- **ZIP** — if published, download `git-interaction-audit.zip` from the [latest release](https://github.com/XIAN-SHENG-576692/my-agent-skills/releases/latest) and import it into an assistant that supports skill uploads. Private repositories require access.

```bash
npx skills add XIAN-SHENG-576692/my-agent-skills
```

## Use Git Interaction Audit

In a Git worktree, start recording with your task.

```text
$git-interaction-audit
Fix the broken link in README.md.
```

Continue in the same session. Ask to review the private draft before committing. **Your recorded instructions become part of Git history.** Check redactions and completeness. Recording relies on the assistant following instructions, with no automatic hook or guaranteed cross-session recovery.

When ready, explicitly authorize the commit.

```text
Commit only README.md using the audit draft.
```

The skill includes the commit request, verifies the saved message and paths, then deletes the draft on success. A failed commit or verification leaves the draft available for recovery. Invoke the skill again after success to start a fresh record.
