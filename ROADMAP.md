# Roadmap

## v0.1.0 — Engineering Foundations

Provide a reusable debugging prompt, an `AGENTS.md` template, a bug report
template, and repository standards in plain Markdown.

## v0.2.0 — Reusable Agent Skills

Package reusable engineering workflows as skills with a `SKILL.md` entry point.
Ship the workspace bootstrap skill with YAML manifest schemas, synthetic
examples, and a manual walkthrough. Document how to invoke each skill and
verify its behavior.

## v0.3.0 — Cross-agent Compatibility

Validate prompt invocation, repository instruction loading, and skill discovery
and execution in Codex, Cursor, Claude Code, and GitHub Copilot. Record the agent
versions, test results, and any manual setup required. Evaluate other agents
using the same checks.

Add a workspace bootstrap validator and dry-run planner with capability
detection, adapter rendering, and manual reports for hosted targets.

## v0.4.0 — Installation & Automation

Provide installation and update tools for toolkit assets and automate repository
validation. Enable the workspace bootstrap runner to apply verified local
operations, with drift detection, retry handling, and execution reports.

## v1.0.0 — Stable AI Engineering Toolkit

Define stable usage and upgrade expectations for prompts, skills, workflows,
templates, and installation tooling based on the verified compatibility scope.
