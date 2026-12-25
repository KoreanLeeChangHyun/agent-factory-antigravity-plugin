# Agent Factory for Antigravity

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Agent Factory is an Antigravity CLI (`agy`) plugin for Human-directed software delivery. It
provides five Skills: `agent` for managed Work and Verification execution, `convention` for
shared project rules, `document` for authoring and synchronizing project documents, `structure`
for domain-split directories that parallel agents can own, and `tool`, a catalog of
the plugin scripts and the Skill that owns each one.

Version: `1.0.33`

## How it works

![You talk to an owner. For delegated work it writes a work request; helpers carry it out and write a work report; the owner compares the report with the Done criteria before it answers you. A verification helper checks the work only when you ask.](https://raw.githubusercontent.com/KoreanLeeChangHyun/agent-factory-vscode-extension/main/static/images/readme-conductor.png)

- Every chat is an **owner** (Main). It talks with you, plans, does small work itself and hands larger
  parts to **helpers**: Build (`work`), Fix (`workLight`), Explore (`explore`), Docs (`scribe`) and
  Image (`designer`, on OpenAI or Google models only). In delegation mode it hands over every change
  and broader research.
- A **work request** (goal, scope, Done criteria) is the only handoff to a helper; the **work
  report** returns the result, changed paths and the helper's own checks. The owner compares each
  report with its Done criteria before reporting, and a **Verify** helper checks the work when you ask.
- Owners talk to each other directly: mention one by its session number, such as `@S003`.
- Agents run in the CLI their model selects (Antigravity, Codex or
  Claude Code), with its existing login.

## Core features

![Documents, interviews and lessons: sources become research, accepted research becomes Specification, and Specification is synchronized into project Skills that agents load. Interviews record decisions; agents record lessons and contracts; supported lessons are consolidated into rules.](https://raw.githubusercontent.com/KoreanLeeChangHyun/agent-factory-vscode-extension/main/static/images/readme-knowledge.png)

- **Document system:** Original, Refined, Specification, Progress and Lessons Learned, with one
  editable source per document. Accepted Specifications become project Skills.
- **Contracts → Work–Verification loop:** a versioned contract of tasks, Done criteria and order,
  carried out by Work and checked by Verification until it passes.
- **Interviews:** one material decision at a time, with options, trade-offs and a recommendation.
- **Lessons learned:** errors and judgment differences recorded with causes and outcomes, retrieved
  before related work and consolidated into rules only when you ask.

## Install

```sh
agy plugin install https://github.com/KoreanLeeChangHyun/agent-factory-antigravity-plugin
```

The runtime uses the Antigravity CLI and its existing Google AI subscription login. No API
key, MCP server or account connection is required. Python 3.10+ is required.

## VS Code extension

The Agent Factory VS Code extension is optional. When the `agy` CLI is available, it
installs or updates this plugin at the extension's semantic base version, and adds the
owner chats and the Control Center.

![The Agent Factory VS Code extension: the owner window shows each owner by number with its request and its helpers.](https://raw.githubusercontent.com/KoreanLeeChangHyun/agent-factory-vscode-extension/main/static/images/readme-control-center.png)

## Document synchronization

Project specification documents in `docs/skills/` are synchronized to `.agents/skills/`,
`.codex/skills/` and `.claude/skills/` by the Document Skill's `sync_documents.py`, making
them available as project Skills. Synchronized output must not be edited directly;
independent edits are reported as conflicts.

## License

MIT License. See [LICENSE](LICENSE).

## Source

This repository is generated. Do not edit it directly; changes are made in
[https://github.com/KoreanLeeChangHyun/agent-factory-plugin-source](https://github.com/KoreanLeeChangHyun/agent-factory-plugin-source) and published with `distribution/port.py`.
