---
title: Faur
nav: What is Faur?
lead: Describe the outcome you want. Faur recommends the simplest agent that achieves it, generates it as an ordinary Pi project, and helps you revise it as your needs change.
---

**The specialized agent is the product. [Pi](https://github.com/earendil-works/pi)
is its runtime; Faur is the maker.** Faur composes Pi resources—agents,
skills, packages, MCP servers and commands—without adding a workflow engine,
scheduler or agent runtime of its own. An optional [external MCP interface](/mcp-serving/)
lets other clients call your generated agent.

```sh
pi install git:github.com/mihaiiova/faur@v0.42.0
```

Then, in your Pi session: `/faur <the outcome you want>`.

## The loop

| | |
|---|---|
| **Research** | `/faur` reads the repository you name and the public pages you give it, then summarizes what it learned, separating facts from inferences. |
| **Design** | It recommends the simplest system that fits and asks only the questions that change the design. |
| **Generate** | It writes `.pi/system.yaml`, previews the generated files, and applies them after you confirm. |
| **Check** | `/faur check` validates the design, compares the generated files, and reports what it could verify. |
| **Revise** | `/faur <change>` proposes a revision with a diff and applies it only if you approve. Supported native edits can be adopted; authored conflicts are preserved, never silently overwritten. |

## What a generated project looks like

```text
you ──▶ /faur (maker, conversational)
          │  faur CLI: discover · fetch · validate · generate
          ▼
   <project>/.pi/system.yaml   record of the agreed design
   <project>/.pi/…             native Pi settings, agents, skills and prompts
   <project>/.faur/            maker build record and capability evidence
          │
          ▼
   pi                           Pi runs the project without Faur or system.yaml
```

The native files govern execution. Ordinary generated projects pin no Faur;
they pin only the packages their design needs, and a minimal agent pins none.
Opt-in MCP-serving projects bundle a thin adapter and local maintenance assets;
Pi still runs the agent. Plain `pi` adds your user-level Pi configuration and is
not an isolated environment; `/faur check` reports known conflicts.

New independent agents default to `.agents/<name>/`. From the main project,
`/faur agents` lists them and `/faur agent <name> status` selects one for
maintenance without loading its runtime resources. See [Run and maintain](/run-and-maintain/#manage-project-local-agents).

## Next

- [Install Faur](/install/).
- [Build your first agent](/build-an-agent/).
- [Run and maintain it](/run-and-maintain/).
- [Schedule a skill on Linux](/scheduling/).
- [Expose an agent through MCP](/mcp-serving/).

See the [v0.42.0 release notes](https://github.com/mihaiiova/faur/blob/v0.42.0/docs/releases/v0.42.0.md)
for native-agent MCP execution and upgrade requirements.
