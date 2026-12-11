# AI Engineering Toolkit

A vendor-agnostic toolkit for AI-assisted software engineering. It starts with a
reusable debugging workflow and templates for repository instructions and bug
reports.

## Debug a bug

1. Open the [debugging prompt](prompts/debugging.md) and paste its Markdown into
   an agent session with access to the project. You can also keep a copy in the
   project and explicitly ask the agent to read and follow it.
2. Fill in the prompt's **Bug report** section. Describe what happened, what you
   expected, and the steps to reproduce it. Add sanitized evidence if you have it
   and mark unknown details as `Unknown`. The [bug report template](templates/bug-report.md)
   uses the same fields.
3. Review the agent's evidence, root cause assessment, proposed fix, and regression
   test plan. Explicitly approve the proposed functional changes when you are
   ready for implementation.

## Repository contents

- [Project instructions](AGENTS.md) and a [reusable AGENTS.md template](templates/AGENTS.md)
  for documenting your own project's commands and conventions.
- [Agent Skills](skills/README.md), including the manual
  [workspace bootstrap](docs/workspace-bootstrap.md) workflow.
- [Project documentation and founding brief](docs/README.md).
- [Version](VERSION), [changelog](CHANGELOG.md), [roadmap](ROADMAP.md), and [license](LICENSE).

The debugging prompt uses plain Markdown and manual invocation. The roadmap
tracks validation of tool-specific discovery and instruction loading.
