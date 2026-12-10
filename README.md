---
layout: home
title: Agent Helm
description: Workflows for Claude and Codex to keep project context, improve code, tests and interfaces, maintain docs and publish reviewed changes.
nav_order: 1
permalink: /
---

# Agent Helm

Take the helm.

<img src="https://agent-helm.myowin.dev/docs/images/banner.jpg" alt="agent-helm" width="600" height="400">

Agent Helm is a workflow plugin for developers using Claude or Codex.

It helps you keep project context between sessions and handle recurring development tasks consistently. Reusable workflows guide your agent as it improves code, tests and interfaces, maintains documentation and configuration, publishes reviewed changes and preserves older projects.

[Documentation site](https://agent-helm.myowin.dev/)

## Why I built this

When I started using coding agents to build software, I enjoyed working through ideas together. Then I ran into problems I hadn’t expected.

I found myself explaining the project in every new session, giving instructions so the code would follow the stack’s recommended practices, and saving prompts for recurring tasks like writing tests.

That’s why I built Agent Helm. I wanted an assistant for working with my agents across different kinds of projects, so I could spend more time building and less time explaining the same things again.

You can install Agent Helm in Claude or Codex by following the [setup guide](https://agent-helm.myowin.dev/docs/setup/).

## When I use it

Agent Helm has eleven commands for different stages of a project.

### Log

When new sessions keep asking for the same project context, use log to [keep `AGENTS.md` and `CLAUDE.md` up to date](https://agent-helm.myowin.dev/docs/commands/log.html).

```text
Codex → $log    Claude → /log
```

Log reviews the project and proposes updates to setup instructions, architecture and working agreements. Accept all changes, select individual updates or ask for revisions. Both agents share the same project instructions, and custom content and decisions stay in place unless you approve a change.

### Adopt

To give Claude and Codex the same working rules across sessions, use adopt to [add or update the project's rules](https://agent-helm.myowin.dev/docs/commands/adopt.html).

```text
Codex → $adopt    Claude → /adopt
```

Adopt compares existing and bundled rules, then installs the local copies you approve. [Git](https://agent-helm.myowin.dev/docs/rules/git.html) and [Safety](https://agent-helm.myowin.dev/docs/rules/safety.html) stay paired for commits, publishing and consequential actions. Optional rules include [Writing](https://agent-helm.myowin.dev/docs/rules/writing.html) for clear prose, [Design](https://agent-helm.myowin.dev/docs/rules/design.html) for responsive, accessible layouts and [Interaction](https://agent-helm.myowin.dev/docs/rules/interaction.html) for predictable controls, feedback and preferences. Local copies stay at their installed versions until you approve an update through adopt.

### Env

As a project grows, its `.env` and `.gitignore` files can fall behind the code. Use env to [review configuration and Git ignore rules](https://agent-helm.myowin.dev/docs/commands/env.html), clarify required settings and help keep private files out of Git.

```text
Codex → $env    Claude → /env
```

Env checks how the project uses settings, where secrets may be exposed and which files Git ignores. It can prepare a shareable template with placeholders and correct rules that hide files the project needs. Approve fixes before they are applied and approve any untracking separately. The audit examines files without starting the app, contacting services or verifying credentials.

### Test

As the code changes, use test to [find coverage gaps and keep existing tests useful](https://agent-helm.myowin.dev/docs/commands/test.html).

```text
Codex → $test    Claude → /test
```

Test can review the whole project or follow changes since an earlier assessment, then prioritize its findings. Choose which tests and tooling changes to make before implementation. Test runs the approved checks and reports what passed, failed or remains unverified.

### Refactor

When code becomes hard to follow or change, use refactor to [find ways to make it easier to maintain](https://agent-helm.myowin.dev/docs/commands/refactor.html) while preserving existing behavior.

```text
Codex → $refactor    Claude → /refactor
```

Refactor reviews code changes, the whole project or saved findings, then explains each proposal's priority and risk. Choose the work and approve the plan before edits begin. Refactor applies and checks the changes while preserving existing test protection. Work stays pending if a required check fails or is postponed.

### Polish

When a page, component or document feels inconsistent, use polish to [review its wording, appearance and behavior](https://agent-helm.myowin.dev/docs/commands/polish.html) while keeping the project's style.

```text
Codex → $polish    Claude → /polish
```

Polish finds relevant Writing, Design and Interaction rules and custom standards for the chosen scope. Select optional groups and review proposed fixes. The review requires at least one core rule and stops if a required or selected reference is broken. Polish reports complete or partial coverage and unverified behavior, then applies and checks approved fixes without keeping a ledger.

### Manifest

A README helps readers decide whether a project fits their needs and how to get started. Use manifest to [write that introduction or bring it up to date](https://agent-helm.myowin.dev/docs/commands/manifest.html) as the project changes.

```text
Codex → $manifest    Claude → /manifest
```

Manifest checks README claims against the project and proposes updates. For a new README, choose a standard layout or agree on a custom one. Manifest preserves the structure, voice and useful content of an existing custom README. Accept selected changes or ask for revisions.

### Legal

When a project needs to explain how it handles data or what terms apply, use legal to [draft or update the relevant documents](https://agent-helm.myowin.dev/docs/commands/legal.html) based on what the project does.

```text
Codex → $legal    Claude → /legal
```

Legal reviews source, existing documents and confirmed facts, then asks for essential missing information together. Review exact edits or full drafts of new documents before choosing **Write and commit** or **Cancel**. You can submit corrections or request uncommitted drafts. Committing requires approval of the exact content and the commit even with auto-commit enabled. Legal compliance remains unassessed.

### Normalize

When commit messages make changes hard to understand or stray from project conventions, use normalize to [review and correct those messages](https://agent-helm.myowin.dev/docs/commands/normalize.html).

```text
Codex → $normalize    Claude → /normalize
```

Choose a read-only review or coordinate readiness for a rewrite. Normalize shows the proposed messages and effects on branches, tags and commit IDs. After you approve the rewrite, it verifies a backup outside the checkout, rewrites all affected local branches and checks the result. Tags stay fixed, and other clones need coordination. [Ship](https://agent-helm.myowin.dev/docs/commands/ship.html#publish-normalized-history) handles publication with separate approval.

### Ship

When changes are ready to share, use ship to [verify the source and destination before publishing](https://agent-helm.myowin.dev/docs/commands/ship.html) and see exactly what needs approval.

```text
Codex → $ship    Claude → /ship
```

Ship runs required checks before a push or pull request handoff. Approve each push separately. After a direct push, required validation must pass before ship continues. Further branch updates are optional and independent. Pull requests stay open for review. On main or master, ship can offer a release for separate approval once changes are integrated and ready.

### Archive

Before setting a project aside, use archive to [prepare a recovery kit](https://agent-helm.myowin.dev/docs/commands/archive.html) that preserves useful source, setup details and data for a later return.

```text
Codex → $archive    Claude → /archive
```

Agree on what needs to be recoverable. Archive reviews the project, helps restore and freeze the setup, and prepares API materials and recovery instructions. Approve each phase's report and planned operations. Archive records what the local kit can and cannot recover. Use [ship](https://agent-helm.myowin.dev/docs/commands/ship.html#publish-an-archive-backup) to approve publication of a private backup and verify it separately.

<span id="help-me-improve-it"></span>

## Contributing

If a command behaves unexpectedly, a guide is unclear or you have an idea for Agent Helm, [open an issue](https://github.com/myowinthein/agent-helm/issues/new/choose).

## License

Agent Helm is licensed under the [MIT License](https://github.com/myowinthein/agent-helm/blob/main/LICENSE). © Myo Win Thein.

<!-- last-reviewed: 2ca91263af7c19094455a4bac2091d9ae70e507d -->
