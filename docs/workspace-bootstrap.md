# Workspace bootstrap

Use the [workspace-bootstrap skill](../skills/workspace-bootstrap/SKILL.md) to
review a workspace manifest and prepare a manual setup checklist for a selected
provider surface. The v0.2.0 workflow uses YAML, JSON Schema, and manual setup.
Provider smoke tests, executable planning, and automated writes are tracked in
the [roadmap](../ROADMAP.md).

## Manifest contract

Use one [workspace manifest](../schemas/workspace.schema.json) to list project
files and define shared integrations. Each
[project manifest](../schemas/project.schema.json) selects its targets,
instruction file, skills, and integrations. Both use
`ai-engineering-toolkit/v1alpha1`. This is the manifest format version.

- Use one YAML document per file and a JSON-compatible data model. Check with
  a YAML 1.2 parser that rejects duplicate keys, aliases, and custom tags, then
  validate the parsed data with a JSON Schema Draft 2020-12 validator with URI
  format checks enabled.
- Resolve each project file relative to the workspace manifest. Resolve each
  Markdown instruction file relative to its project manifest. Paths use forward
  slashes and stay within the private configuration directory after resolving
  symlinks. Verify that every referenced file exists.
- For a local target, choose a parent directory and resolve `localRoot` within
  it. For a hosted target, pair the project ID with the operator-confirmed
  provider project in a private record. Keep IDs stable when display titles
  change.
- Check that project IDs are unique across the workspace, each integration ID
  is selected at most once per project, and all integration and skill IDs
  resolve. These checks use the whole workspace and the available skill
  catalog.
- Omitted instruction visibility defaults to `private`. Use `shareable` for
  content approved for files that may be committed. Keep manifests with real
  resource IDs, private context, project bindings, and reports in a separate
  private directory. Store credentials in the host or a secret store.
- Use `kind: notion` or `kind: github` to request a named integration. Generic
  `kind: mcp` supports `streamable-http` with an HTTPS endpoint or `stdio` with
  an executable and argument list. Remote MCP authentication may be `none`,
  `oauth`, or `secret-ref`. For `secret-ref`, set `auth.secretRef` to an
  uppercase reference name such as `REFERENCE_MCP_TOKEN`. Keep credential
  values out of the endpoint, command, and arguments. Omitted
  `access` means `provider-default`. Treat a `read-only` request as unmet
  until the selected host configuration is known to enforce it.

## Walk through the English learning example

1. Copy the [example workspace](../examples/workspace/workspace.yaml) and its
   `projects/` directory, including `projects/context/`, to a private
   configuration directory. Open
   [English Learning Demo](../examples/workspace/projects/english-learning.yaml)
   and choose one of the hosted targets listed in its manifest.
2. Ask your agent to read the skill and prepare a manual checklist for
   `english-learning` and that target. Supply the path to your copy of
   `workspace.yaml`. The project has one instruction file and needs no
   connectors. If the agent cannot read local files, give it the skill text and
   the relevant synthetic manifest and context.
3. In the target UI, locate the demo project or create it once. Review and copy
   the [English learning instructions](../examples/workspace/projects/context/english-learning.md)
   into the project instructions field. Record the confirmed project binding
   privately. See [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)
   or [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects).
4. Open a new conversation in the demo project and submit a practice reply such
   as `Yesterday I go to the library.` Check that the response suggests one
   natural improvement and asks a follow-up question. Run the checklist again
   with the confirmed binding. When the saved instructions match, record them
   as `unchanged` and reuse the project.

## Other examples

- [Personal organization](../examples/workspace/projects/personal-organization.yaml)
  treats Notion as optional. Proceed with the project instructions if Notion
  is unavailable and record the pending connection.
- [Software engineering](../examples/workspace/projects/software-engineering.yaml)
  uses a disposable local folder named `engineering-demo` under the selected
  target parent. It requires read-only GitHub access. The optional
  `mcp.example.invalid` endpoint illustrates the schema and is a placeholder.
- [Product management](../examples/workspace/projects/product-management.yaml)
  requires Notion and treats GitHub as optional. Report the Notion requirement
  as pending until the operator verifies access. Review which resources the
  connection exposes before enabling it.
