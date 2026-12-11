---
name: workspace-bootstrap
description: Validate a declarative workspace and prepare a manual setup checklist for recreating project instructions, skills, and integrations on a selected AI provider. Use when initializing or recreating a workspace from YAML manifests.
---

# Bootstrap a workspace

## Review the desired state

1. Use the workspace manifest and target surface selected by the user. Read
   the `Workspace` and referenced `Project` manifests with
   `apiVersion: ai-engineering-toolkit/v1alpha1`.
2. Validate the manifests against the toolkit schemas when the schemas and a
   Draft 2020-12 validator are available. Also check for duplicate YAML keys,
   aliases, custom tags, repeated project IDs or integration references, missing
   files, and unknown integration or skill IDs. Resolve project and instruction
   paths relative to the file that declares them, inside the private
   configuration directory. Resolve `localRoot` inside the user-selected
   target parent. Record which checks ran and flag validation gaps before
   planning setup.
3. Use `instructions.path` as the project context source. Treat omitted
   `instructions.visibility` as `private`. Keep private material out of
   shareable files, reports, and excerpts. Refer to credentials by name only.

## Prepare a manual checklist

- Limit setup steps to the requested projects and targets. Identify the exact
  client surface, such as a hosted project or a local editor. Use documented
  setup steps for that surface. Mark account permissions and unverified
  capabilities as unknown.
- Have the operator locate an existing project or folder before creating one.
  Reuse a confirmed match and compare the current instructions and installed
  skills with the requested state. Flag conflicting edits or ambiguous matches
  for review. Skip items the operator confirms already match.
- List the manual steps for project instructions, skills, and integrations.
  Use the host's supported connector or MCP settings and leave sign-in and
  consent to the operator. List only references selected by the project.
  Treat `read-only` as a requirement that needs evidence of enforcement.
- This workflow produces a checklist for the operator. Keep review and
  planning read-only. Report unavailable operations with the closest
  documented manual fallback or the prerequisite that would unblock them.

## Report the result

For each project, target, and operation, record the status (`unchanged`,
`manual`, or `blocked`), its evidence, and the next step. Identify unmet
required integrations separately from optional ones. Distinguish a saved
configuration from a connection verified in the target. On a rerun, use the
operator's confirmed project binding and recheck pending or changed items.
