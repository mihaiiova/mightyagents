---
title: Run and maintain
group: Running agents
weight: 30
lead: Run a generated project with plain Pi. Maintain it from your own Pi with Faur installed, or edit native files directly.
---

## Start it

```sh
cd /path/to/project
pi                                      # interactive
pi --approve -p "A request" </dev/null  # headless one-shot
pi --approve -p "/skill:workflow A request" </dev/null
```

A workflow is a skill. In print mode, Pi waits for stdin to close; `--approve`
allows the project resources to load in a headless run. Pi installs missing
pinned project packages at startup unless offline.

| Mode | Run failed (for example a provider error) |
|---|---|
| `-p` | nonzero for final error, abort or output-length stop; diagnostics on stderr. A length stop can also leave partial text on stdout |
| `--mode json -p` | an assistant error/abort does not itself cause a nonzero exit; inspect the final assistant's `stopReason` and `errorMessage`. A thrown invocation error can exit nonzero |

JSON streaming updates are deltas. Use authoritative `message_end` content and
wait for `agent_settled`; the first `agent_end` can be followed by recovery or
queued work. Either way, a successful process is not a successful task: an agent
reporting a failed test can still exit 0, so read the outcome from the answer.

Plain `pi` adds your user-level Pi configuration: global packages, skills in
`~/.agents/skills` and `AGENTS.md` files in parent folders. It is not an
isolated environment and not an OS sandbox; environment variables and
credentials are inherited, and tools run with your permissions. If you need
isolation, arrange it around Pi. A global extension that replaces Pi's
built-in MCP changes what the project's MCP settings enforce; `/faur check`
reports the conflict.

To serve the agent to another client instead, use the optional [external MCP
host](/mcp-serving/). Its explicit environment grants, fresh sessions and
source-cwd rules differ from an ordinary interactive run.

## Manage project-local agents

New independent agents default to `.agents/<name>/`. From the main project's
Pi session with Faur installed:

```text
/faur agents
/faur
/faur agent jared status
/faur Update Jared’s review operation
```

`/faur agents` inventories direct children containing `.pi/system.yaml` without
a model call. Bare `/faur` offers a picker when no maintenance conversation is
active. Explicit `agent <folder-name>` selection also works without a UI;
quote names containing spaces. Other locations remain supported by starting Pi
in their folder.

Selection routes maintenance, not execution: it does not load the selected
agent's extensions, skills, MCP servers or setup hooks, and does not change the
caller's cwd. Previews name paths relative to the selected root; other agents
and main-project files are outside the change. Exit a pending conversation with
`/faur exit` before switching. To run the agent, start Pi in its folder or call
its public MCP interface. This is not OS isolation. See the [project-local
reference](https://github.com/mihaiiova/faur/blob/v0.42.0/docs/project-local-agents.md).

## Change it

From your own Pi with Faur installed, in the project directory:

| Command | What it does |
|---|---|
| `/faur [request]` | Propose a revision; discuss, apply or discard the preview. |
| `/faur review` | Read-only recommendations. |
| `/faur check` | Validate the record, compare files and report capability evidence. |
| `/faur status` | Summarize the design and last check. |
| `/faur sync` | Preview rebuilding with the Faur you are running; apply only after confirmation. |
| `/faur setup` | Preview declared setup installs and ask before running them. |
| `/faur schedule status` | Inspect native timers and service process results, not task success. |
| `/faur schedule stop <name>` | Preview disabling a timer and cancelling its active service; confirm before applying. |
| `/faur schedule remove <name>` | Preview stopping a schedule and removing its native units; confirm before applying. |
| `/faur env` | Report declared variable status without showing values. Configure values outside Faur; `env set` is removed. |
| `/faur permissions [add \| remove <name>]` | Manage declared commands. |
| `/faur drift adopt <path>` | Preview adopting supported native edits into the design record. |
| `/faur drift reapply <path>` | Preview reapplying supported files from the design. |
| `/faur drift reconcile <path> adopt=…` | Preview a supported selected-field reconciliation. |

While `/faur` maintains a project, a banner above the input says so: the
agent's own tools are off, and your replies continue the conversation with
Faur until you apply, discard or leave with `/faur exit`. Maintenance mode
survives `/reload`, but a pending proposal is dropped; restarting Pi leaves
maintenance mode. If you ask for the
agent's own work there (a report, research), Faur offers **Leave /faur and
ask my agent**, which hands your request back to the agent.

Every change ends in a dialog that says which files it writes, shows the
first changed lines and keeps **Let's discuss**, **Apply** and **Discard** on
screen; **Show the full preview** opens every change in a scrollable view.

When a file you edited by hand blocks a change, Faur shows what differs and
how to keep or discard your edit; it never overwrites it. Faur reports known
native-only features and preserves them, or refuses a change it cannot safely
represent. Changes are previewed, approved and reversible with git. Headless
sessions cannot approve them.

### Keep an authored README

If a configuration change conflicts with your edited README, ask Faur to
preserve the prose and append only the new documentation, or preserve it
without additions. The maintenance proposal carries `readmeAppend` in the
same preview as the configuration diff; nothing is written until you approve.
An exact already-present addition is not duplicated, and a stale preview is
rejected. After approval the scaffold header is removed and the README is fully
authored, so future generation leaves it alone. This is not automatic semantic
merging: do not delete the README, edit fingerprints or use unsupported README
drift adoption to bypass the conflict. See the [ownership
contract](https://github.com/mihaiiova/faur/blob/v0.42.0/skills/faur/schema.md#4-ownership--edit-preservation-contract).

Updating Faur does not update generated files or existing MCP hosts. Preview an
approved rebuild/reconciliation, preserve authored instructions and complete
[MCP source setup and restart](/mcp-serving/#maintain-and-upgrade) where applicable.

## Schedule a skill

On Linux, Faur can manage native **systemd user timers** for an existing local
skill. Ask, for example:

```text
/faur Run the progress-check skill daily at 09:00 Europe/Bucharest with a 15-minute timeout.
```

First agree what should happen to the result. The output behavior belongs in
the execution skill, and needed skill or integration changes are approved
separately before scheduling. A schedule previews native unit files and
systemctl commands, then asks you to apply, discuss or discard. It adds no
runtime package or schema field: systemd runs plain Pi without Faur.

- systemd enforces a wall-time timeout and cgroup cancellation.
- `flock` excludes overlapping scheduled runs of the same canonical project;
  manual Pi runs are not locked.
- The host needs a reachable systemd user manager. Running after logout or
  reboot is not guaranteed without lingering; Faur never enables it or uses sudo.
- The service uses ordinary Pi authentication and the user manager's
  environment, not your interactive shell or project `.env`. An optional
  existing absolute `EnvironmentFile` uses systemd assignment syntax.
- `--approve` allows project loading, not consequential command approval.
  Commands requiring interactive approval remain blocked unattended.
- stdout/stderr go to the user journal, not automatically to a report
  destination. Service process success is **not task success**. No retries,
  missed-run catch-up, notifications or task-outcome evaluator are supplied.

Read [Scheduling](/scheduling/) before installing a timer, including credential,
host and recovery requirements. Move a project only after removing its old
schedules: their identity depends on its canonical absolute path.

## Credentials and trust

Set variables in the environment Pi starts in, or load a gitignored `.env`
with direnv. **Pi does not read `.env` itself**. Never put secrets into
prompts.

Pi, every agent, every tool and their subprocesses can access inherited
credentials; tool approval does not give same-user confidentiality. Use
trusted agents, tools and restricted test accounts. Output, screenshots, logs
and artifacts may expose secrets.

For moving a project made by Pi Forge, see [Install](/install/#projects-made-by-pi-forge).
