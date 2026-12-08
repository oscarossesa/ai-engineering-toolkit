# Documentation

- [Debugging quick start](../README.md#debug-a-bug)
- [Reusable debugging prompt](../prompts/debugging.md)
- [Repository instructions](../AGENTS.md)
- [Roadmap](../ROADMAP.md)

## Founding prompt

This English rendering preserves the brief used to create the toolkit's
Engineering Foundations milestone.

### Role and context

Act as a senior software architect and specialist in AI-assisted software
engineering. Build the open-source AI Engineering Toolkit in the existing GitHub
repository. Work from the local checkout using available Git credentials after
the hosted integration encountered a write permission error.

### Product vision

Build a vendor-agnostic toolkit that lets software engineers reuse engineering
prompts, Agent Skills, engineering workflows, `AGENTS.md` templates, development
standards, and installation and automation tools. Aim to support Codex, Cursor,
Claude Code, GitHub Copilot, and other agents wherever support can be verified.

### Roadmap

- v0.1.0 — Engineering Foundations
- v0.2.0 — Reusable Agent Skills
- v0.3.0 — Cross-agent Compatibility
- v0.4.0 — Installation & Automation
- v1.0.0 — Stable AI Engineering Toolkit

### Scope and deliverables

Implement v0.1.0 only and prioritize immediate reuse of the debugging prompt in
other repositories. Create or update `README.md`, `VERSION`, `CHANGELOG.md`,
`ROADMAP.md`, `AGENTS.md`, `prompts/debugging.md`, `templates/AGENTS.md`,
`templates/bug-report.md`, `skills/README.md`, and `docs/README.md`. Preserve the
existing `LICENSE`.

The [debugging prompt](../prompts/debugging.md) must cover the bug description,
actual and expected behavior, optional evidence, reproduction steps, hypothesis
identification, runtime evidence collection, hypothesis validation, root cause
analysis, a proposed fix, and a regression testing strategy. Require approval
before modifying functional code. Distinguish verified facts from hypotheses,
work autonomously, and request input only when needed. Preserve this founding
prompt in the project history.

### Standards and execution

Write technical English in standard Markdown. Use Semantic Versioning,
Conventional Commits, and `AGENTS.md` for agent instructions. Use `SKILL.md` as
the foundation for skills in future versions. Keep the toolkit vendor-agnostic,
avoid unnecessary dependencies, and verify any tool compatibility claims.
Exclude private information, credentials, and details from other projects.

Inspect the repository and Git state, preserve existing files and changes, and
create `feature/engineering-foundations`. Implement the requested structure
and validate links, consistency, content, and versioning. Commit the changes,
push the branch, and open a pull request targeting `main`. Summarize the changes
and explain how to use the debugging prompt. Wait for explicit approval before
merging or publishing v0.1.0. Request intervention only if blocked.
