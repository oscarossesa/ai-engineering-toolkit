# Repository instructions

## Scope and conventions

- This repository contains reusable AI-assisted engineering prompts, templates,
  and documentation. See [the roadmap](ROADMAP.md) for milestone scope.
- Write technical documentation in English and use standard Markdown. Use
  relative links for repository files so they work across branches and forks.
- Keep shared assets vendor-agnostic. Record reproducible verification before
  documenting support for a tool-specific feature or integration.
- Use sanitized examples and preserve existing files, local changes, and the
  repository license. Keep dependencies out unless the work requires them.
- Use [Semantic Versioning](https://semver.org/) and keep [VERSION](VERSION),
  [CHANGELOG.md](CHANGELOG.md), and the [roadmap](ROADMAP.md) consistent.
- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for
  new commits. Keep each commit focused on a coherent change.

## Validation

- Run `git diff --check` and `git diff --cached --check` for the working tree and
  staged changes. Check relative links and heading anchors in the rendered
  Markdown. Review the staged diff for unintended changes.
- When changing the debugging prompt, walk through a report with missing
  evidence, an inconclusive reproduction, and a confirmed cause awaiting approval.
  Keep the input fields aligned with the [bug report template](templates/bug-report.md).
