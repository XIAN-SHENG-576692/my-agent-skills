# Verification and handoff

Apply every matching row.

| Change | Required checks |
| --- | --- |
| All | Run `git diff --check`. Verify documentation links, commands and claims against repository contents. |
| Skill | Exercise representative requests and edge cases. Compare outputs with the skill contract. Structural checks alone cannot establish instruction quality. |
| Code | Test affected behavior and failure modes. |
| Packaging | Run the [workflow](../.github/workflows/release.yml) step `Validate and package each skill` locally from the repository root without publishing. Inspect each ZIP. Keep archives in ignored `dist/`. |

The workflow defines validation and ZIP contents. Each `dist/<skill-name>.zip` retains the skill directory and excludes symlinks and hidden entries. Pushing a `v*` tag triggers publication after a successful build.

Report changes, checks and limitations. Distinguish structural validation from skill execution.
