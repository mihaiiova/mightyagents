---
title: MCP serving
group: Running agents
weight: 36
lead: Expose a generated agent as a local MCP server. Other clients call public operations; native Pi runs the agent.
---

## Public operations, not internal tools

```text
/faur Create Jared in .agents/jared and expose audit and review as MCP tools.
```

The optional `mcpServer` declaration defines named operations with JSON Schema
inputs and prompts. This is distinct from `integrations.mcp` and `.pi/mcp.json`,
which configure upstream servers **the agent uses**. Public operations run the
native source agent: instructions, skills, prompt templates, specialists,
extensions, commands and upstream MCP follow ordinary Pi loading and child
inheritance policies. Only the bundled developer-maintenance extension opts out.

For an agent in `.agents/jared`, this design fragment targets the main project:

```yaml
mcpServer:
  projectRoot: ../..
  env: [ANTHROPIC_API_KEY, PATH]
  timeoutMs: 120000
  operations:
    - name: audit
      description: Audit the target project for engineering risks
      inputSchema:
        type: object
        properties:
          request: { type: string }
        required: [request]
        additionalProperties: false
      prompt: Audit the project according to the supplied request.
```

Choose a matching model and its authentication in the ordinary agent design.
Native lead and specialist tool grants are authoritative: `mcpServer.tools`
is no longer accepted. Faur adds no per-call MCP approvals; declared commands
retain their separate native approval rules. A command requiring a UI stays
blocked without one.

## Install and register locally

After the usual preview and approval:

1. Use Node.js **>=22.19.0**, npm and a POSIX host; Windows hosting is refused.
2. In the generated agent's `.faur-mcp` directory, run `npm ci` for locked host
   dependencies from the normal registry.
3. Review and explicitly install source-declared packages using native Pi **in
   the agent source folder**. Operation calls never install missing code. The
   packaged CLI is available without global Pi; for example, from that folder:

   ```sh
   node .faur-mcp/node_modules/@earendil-works/pi-coding-agent/dist/cli.js install --local --approve npm:pi-subagents@0.83.1
   ```

   Install the exact other sources declared by your project too; a minimal
   project without specialists does not need this example package.
4. Follow the generated `.faur-mcp/README.md` for your client's local stdio
   registration: an absolute Node executable and an absolute argument pointing
   to `.faur-mcp/faur/mcp/host.mjs`. Faur does not register clients automatically.
5. Supply model authentication and explicitly named environment grants locally.
   Never embed credentials in generated files. Verify an actual operation and
   its tool results, not just server startup.

No separately installed global Pi or Faur, modified Pi package, fork, local
tarball or unpublished API is required. The host uses published Pi; source
packages are a separate explicit setup step.

## Source and target paths

Each operation starts a fresh native session with cwd set to the **agent source
folder**, not the target project. `mcpServer.projectRoot` resolves relative to
that source into an existing absolute target path. The target and validated
JSON arguments arrive as task context after skill/template expansion, including
templates without argument placeholders. Registration cwd does not select the
target.

Target file work must use **absolute paths**; shell commands must explicitly
`cd` to the target. Pass it in specialist tasks and command/MCP arguments where
needed. Relative assets, default specialist cwd and upstream stdio MCP cwd
remain source-relative. This guidance is advisory, not automatic path rebasing
or filesystem containment; the target's configuration is not the runtime cwd
configuration.

Ordinary ancestor instructions and skill discovery apply. Foreground specialists
do not automatically inherit every lead extension: authored tools/providers or
commands may need explicit native `extensions` metadata paths, with skills and
context inheritance selected under native child policies. Fresh conversations
do not isolate source-local files or memory; keep project-specific state under
the target.

## Authentication and trust

By default, explicitly granted environment names supply API-key authentication;
ambient secrets and global logins are not automatically inherited. `PATH` may be
granted for toolchains, but HOME and Pi/Node configuration overrides are refused.

For an `openai-codex` model, explicit subscription mode is available:

```yaml
# Inside mcpServer, instead of an API-key grant:
auth:
  mode: pi-subscription
  provider: openai-codex
  authFileEnv: JARED_PI_AUTH_FILE
```

Set that host-only variable in the client's environment to the absolute path of
an existing private, owner-only Pi `auth.json` owned by the current user. Do not
also list the selector in `env`. Sign in separately using the selected store
first; Faur performs no automatic login, global credential discovery or
API-billing fallback.

The store is symlinked, not copied. **Trusted lead, specialists, tools and
subprocesses can directly access all its entries**, not just the selected
provider. Pi owns native locking, refresh and persistence. Forced termination
can interrupt refresh/persistence and require re-login; this is not a
credential-confidentiality boundary or a loss-free token-rotation guarantee.

From the agent source, explicit local checks are available:

```sh
node .faur-mcp/faur/mcp/host.mjs --check-auth
node .faur-mcp/faur/mcp/host.mjs --check-auth --resolve
```

The first checks installed metadata without refreshing; the second permits
native resolution/refresh. Neither makes a model call. `/faur check` does not
silently log in or refresh. Configured, locally resolved and successfully
exercised are different states; historical evidence does not prove current
provider acceptance or task success.

Trust the source, resources and callers. Tools share your OS permissions and can
read outside the target. There is **no OS sandbox or credential isolation**;
prompt-injection guidance and output redaction are not security boundaries.

## Lifecycle and verification limits

- One active call per host; overlap is refused, not queued. Separate hosts are
  not coordinated.
- Calls have bounded inputs/outputs and timeout/cancellation. Foreground native
  child/tool cleanup is tested, but detached/background specialists, escaped
  processes and daemons may survive. Do not launch persistent work in calls.
- Native MCP startup is not proof that every upstream server connected. Native
  discovery can silently skip a nonexistent resource path. Verify actual
  resource use and successful tool behavior; this adapter is not a second
  resource validator.
- Only final answer text is returned; model errors and output-length stops are
  errors, not truncated successes. A successful operation is not independent
  proof of task success.

## Maintain and upgrade

Installing a newer Faur does **not** update existing generated hosts. Finish
active calls, then preview and explicitly approve regeneration/reconciliation
with the current Faur. Preserve authored instructions. For v0.42.0, remove
`mcpServer.tools` and review full native execution and selected-store access;
older specialist prompts need native Markdown-body regeneration or authored
reconciliation rather than the ignored YAML `systemPrompt` field.

Install updated locked host dependencies and explicitly set up source packages,
then restart/reconnect. Public config/catalog are captured at startup; source
resources load per fresh call. There is no watcher or hot reload. Use git for
rollback, and [maintain authored files](/run-and-maintain/#keep-an-authored-readme)
through the normal preview, stale-file checks and approval path.

For full schema, setup and runtime limits, see the released
[MCP guide](https://github.com/mihaiiova/faur/blob/v0.42.0/docs/mcp-serving.md),
[schema](https://github.com/mihaiiova/faur/blob/v0.42.0/skills/faur/schema.md#mcpserver-opt-in-public-operations)
and [v0.42.0 release notes](https://github.com/mihaiiova/faur/blob/v0.42.0/docs/releases/v0.42.0.md).
