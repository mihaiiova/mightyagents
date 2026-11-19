---
title: Scheduling
group: Running agents
weight: 35
lead: Run an existing local skill on a Linux systemd user timer. Faur manages the native units; plain Pi executes the skill.
---

## Agree on the task and its output

```text
/faur Run the progress-check skill daily at 09:00 Europe/Bucharest with a 15-minute timeout.
```

First agree what should happen to the result: for example a report in a folder,
external delivery, or explicitly no output. These are examples, not a fixed
menu. The behavior belongs in the execution skill. External delivery requires
verified tool access, credentials, authorization and unattended suitability;
needed skill or integration changes are separately approved before scheduling.
These conversational instructions are advisory, not CLI validation rules.

The skill must already exist in `.pi/skills/<name>/SKILL.md` or
`.agents/skills/<name>/SKILL.md`, with matching frontmatter. Faur previews native
unit files and systemctl commands, then asks to apply, discuss or discard.
Headless maintenance cannot approve changes. Scheduling adds no architecture
schema, launcher, runtime package or Faur dependency to the generated project.

## Manage schedules

| Command | Behavior |
|---|---|
| `/faur schedule status` | Observe installed timers, next activation and service process results. |
| `/faur schedule stop daily` | Preview disabling the timer and cancelling its service; unit files remain. |
| `/faur schedule remove daily` | Preview stopping and removing both units; logs remain. |
| `/faur Resume/update daily with …` | Propose an update. Applying re-enables the timer; an active run finishes with its old settings. |

The native unit pair is authoritative, not a private schedule database. Units
live in the user's systemd configuration directory and are named from the
canonical project path and schedule name. Remove old schedules before moving
the project. Faur refuses foreign files, symlinks, incomplete pairs and native
drop-ins rather than silently replacing them.

## Host and credential requirements

The host needs Linux, a reachable systemd user manager supporting `Type=exec`,
`systemctl`, `systemd-analyze`, `flock`, `which`, Node, Pi and a writable
`/run/user/<uid>`. Faur records absolute Pi/flock paths and a minimal PATH;
additional tools must be reachable there or configured in the environment file.

Status reports `linger`. With `Linger=no`, running after logout or reboot is
**not guaranteed**. An administrator can authorize lingering separately; Faur
never runs sudo or enables it.

Services use the user manager's environment and ordinary Pi authentication.
Your interactive shell and project `.env` are not automatically loaded. An
optional existing absolute `EnvironmentFile` uses systemd assignment syntax,
not shell sourcing. Faur references its path without reading or copying values.
Protect secrets outside Faur and never commit them. This is trusted execution:
agents, tools and same-user processes can access credentials. Plain Pi still
loads global configuration and parent instructions; a timer is not a sandbox.

## Guarantees and limits

- **Enforced by systemd:** null stdin, wall-time timeout, cgroup cancellation
  with SIGTERM followed by SIGKILL after 10 seconds. Timeout defaults to
  30 minutes and accepts 10–86400 seconds.
- **Enforced by flock:** scheduled runs sharing a canonical project path do
  not overlap. Contention exits 75, not a queue. Manual Pi runs are not locked.
- **Observed only:** timer activation and service exit status. Process success
  is **not task success**; task verdicts belong to the skill or its consumer.
- **Output:** stdout/stderr go to the user journal, subject to host retention.
  Use `journalctl --user -u <unit>.service`. The journal is not automatically
  your report destination; choosing no output does not disable logs.
- **Approval:** Pi's `--approve` permits project resource loading, not
  consequential commands. Commands requiring interactive approval stay blocked
  unattended. Validate the skill's unattended suitability separately.
- **Not supplied:** retries, missed-run catch-up, notifications, outcome
  evaluation or cost caps.

Apply failures report completed commands and recovery directions. File writes
have best-effort rollback, but manager state, started runs and external effects
are **not transactional**. Inspect units, status and the journal before recovery.

For structured CLI operations, calendar/timezone validation, full host
requirements and verification, see the
[release scheduling reference](https://github.com/mihaiiova/faur/blob/v0.42.0/docs/scheduling.md).
