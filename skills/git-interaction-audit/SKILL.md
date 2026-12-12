---
name: git-interaction-audit
description: Opt-in Git commit-message journaling. Use only on explicit $git-interaction-audit invocation. Record human instructions and work in a private draft, excluding injected content and private paths. Commit only on explicit authorization. Verify before deletion.
---

# Git Interaction Audit v1.1.0

## Cycle

- Continue requested work. Invocation alone authorizes recording only. Prompt-based capture cannot guarantee continuity after context loss. Claim exactly-once capture only with evidence.
- No audit hooks, helper scripts, repository audit files, checkpoints or Git configuration changes.
- First invocation → inspect worktree and changes without staging or committing. Start at the invoking human message inclusive. Exclude earlier messages and closed cycles.
- Create one random private draft outside the worktree (`umask 077; mktemp /tmp/git-interaction-message.XXXXXXXX`). Verify mode `0600`. Keep path in private execution state only. Immediately initialize with provisional imperative subject, activation and metadata per rules below.
- Repeat invocation → update current draft. After verified commit and deletion → next invocation starts fresh, even in-session.
- Cancellation or session end before commit → no cross-session transfer. Delete only with explicit cancellation authorization or agreed policy. Never promise automatic cleanup.

## Every write

- Screen credentials, keys, tokens, cookies, personal/sensitive identifiers, private content and internal absolute paths (including skill/worktree paths). Omit private paths from generated metadata. Replace only minimal sensitive spans, including in human text, with `[REDACTED:category]`. No original fragments, length or hash. Withhold anything unsafe to redact.
- Prefer direct edits, native commands or quoted collision-safe heredocs. Avoid generating programs solely for audit assembly or verification. Never interpolate user text into executable expressions.
- Record each new human message promptly, before acting when feasible. Check draft by occurrence, never by text equality. Preserve order, whitespace, line breaks, punctuation and code verbatim except redactions. Never translate.
- Determine authorship independently of role or markup. Exclude injected context, loaded skills, `<skill>` envelopes and XML fields, AGENTS.md context, system/developer prompts, session metadata, tool output, assistant replies and reconstructed transcripts. Preserve genuine human quotations of these.

## Draft

Fixed order, one copy per section, English labels. Generated prose defaults to English unless user specifies otherwise. Omit unavailable optional lines. Repeat numbered message blocks from 1. Keep labels, separators and timestamps outside bodies. Change colliding delimiters, never bodies.

```text
<imperative change summary>

User instructions (verbatim):
--- User message N ---
<literal human message>
--- End user message N ---

Invoked skills:
- git-interaction-audit: commit-message journaling
- <other public skill name>: <brief purpose>

Agent summary:
- <work and decisions>
- <verification or unresolved issue>

Environment:
- Model: <identity (self-reported) or Unknown>
- <optional relevant tools, times and observed changes>

Limitations / redactions:
- <missing evidence or redaction categories, otherwise None observed>
```

- Skills → add one brief entry per skill actually invoked or used, excluding mentions/searches. Optional verified version only. No internal IDs, hashes, envelopes, instructions or readbacks.
- After substantive work → update summary in place. Preserve decision sequence, reasons, completed actions, failures, recoveries and test results. Distinguish plans from verified outcomes. Omit routine staging notes, logs, diffs, Git metadata, prior commits and draft/environment dumps.
- Model → self-identify only to known specificity. No guessing, runtime verification claims, user questions or lookups via CLI, settings, environment, logs or tools. Never query or record reasoning effort.
- CLI/build versions → already known or useful to work only. No audit-only lookup. Briefly note significant observed environment transitions without full paths.
- Times → prefer trustworthy native event timestamps. Otherwise query near event and label `observed at` with zone. Never infer send time or backdate. Omit if unavailable.

## Commit

1. Require explicit commit authorization in a recorded human block (activation or later). Independently reconcile draft against original in-cycle human messages. Reconstructed transcripts cannot prove completeness. Uncertain provenance, literalness, draft identity or redaction safety → block commit, explain ambiguity and request original text recovery. Never substitute summaries.
2. Finalize subject, notes and metadata. Preserve bodies except disclosed redactions. Check for secrets, internal absolute paths, injected skill content and unrelated Git data.
3. Stage only explicitly authorized files. Inspect staged diff and run `git diff --cached --check`. No blanket `git add -A`, hook bypass, empty commit or amend without explicit authorization.
4. Use existing draft via `git -c commit.cleanup=verbatim commit -F <private-draft-file>`. Never pass message text as an argument.
5. Staging, hook or commit failure → retain draft and intact bodies, inspect actual HEAD and status, summarize material failure accurately. Request authorization before potentially destructive retry.
6. Apparent success → compare `git show -s --format=%B HEAD` with draft (allow only Git’s final newline) and verify committed paths. Mismatch → retain draft, no automatic amend. Both verified → delete draft and close cycle.

## Regression cases

- Activation + injected skill XML + human commit request → two human blocks, one skill entry, zero injected content or internal absolute paths.
- Identical multiline human quotations sent twice → two literal blocks with only necessary redactions.
- Two completed cycles in one session → disjoint message occurrences.
- Failed staging/commit or verification mismatch → draft retained. Verified success → draft deleted.
- Unknown model and unavailable timestamps → `Model: Unknown`, no invented time, private locations or reasoning effort.
