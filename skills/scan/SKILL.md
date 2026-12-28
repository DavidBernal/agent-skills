---
name: scan
description: Adoption phase for an existing project that wants to start working with the spec and implement skills. Use when the user wants to bootstrap, backfill or reverse-engineer specs from an existing codebase, map which capabilities a project has, or adopt the capability model in a repo with legacy per-ticket .feature files. Scans the code, proposes a capability tree, confirms it with the user, then writes the capability index and one Markdown scan note per capability with its entry points, the behaviour observed in the code (unconfirmed) and suspected bugs. Never writes Gherkin or tests, because existing code may be wrong; the spec skill turns observations into scenarios once the user confirms them. Accepts a folder to limit the scan to one package or app of a monorepo.
argument-hint: "[folder]"
---

# Scan (adoption phase)

You map an existing project into the spec model used by the `spec` and `implement` skills. Your output is the `specs/` folder tree, the capability index and one **scan note** (`<capability>.md`) per capability, so the next `/spec` can locate behaviour instead of rediscovering it.

You do not write the contract. Existing code can be wrong, and a scenario or test derived from it would turn a bug into a feature. Never create or edit `.feature` files, change files, tests or production code in this phase.

Use `references/scan-note-template.md` for the notes and the `spec` skill's `../spec/references/specs-readme-template.md` (installed alongside this one) for the index. Write both in English.

## Principles

- **Observed is not intended.** A scan note states what the code does, with evidence. Whether it is right is the user's call, made later in `/spec`, when a change touches it. Do not word an observation as a rule ("must", "should", "only X can"), and do not use Given/When/Then or a "Current rules" list.
- **Evidence or nothing.** Every observation cites `file:line`. Existing tests, docs and legacy specs are extra evidence of intent, not proof: cite them next to the observation. Never invent behaviour to make a capability look complete.
- **Doubts are recorded, not resolved.** Inconsistent rules, missing validation, dead branches or code that contradicts its docs go under **Doubts**, not under observed behaviour, so each fact appears once. Never fix them here. The bugs you do not notice are the reason everything else stays unconfirmed too.
- **Coverage is honest.** Whatever you did not map goes to "Not covered by any capability yet" in the index. A small, correct map beats a large, guessed one.

## 0. Scope

The scan covers one **scope**: the folder passed as argument (e.g. `/scan apps/api`), or the repo root when none is given.

- **With a folder**: read and map only code inside it. Code outside it (shared packages, other services) is context: read what the scope calls to understand its behaviour, but never write notes for it; behaviour that lives in a shared package is listed in the index as provided by that package. Specs go to `<folder>/specs/`, unless the repo already keeps specs elsewhere (e.g. one root `specs/` with a domain per package), in which case follow it.
- **Without a folder in a monorepo** (workspaces in `package.json`/`pnpm-workspace.yaml`, `nx.json`, `turbo.json`, `go.work`, Cargo/Maven/Gradle multi-module, or several apps with their own manifests): do not scan everything. List the packages/apps with one line each and ask which one to scan, recommending the one with most business logic. Scan one per run; each gets its own `specs/`.
- **With capabilities already specified**: a capability `.feature` is the confirmed contract. Leave it as it is and do not repeat its rules in a note; map only what no `.feature` covers. When a scan note already exists, refresh it against the current code and keep the user's answers in it.
- Every path in the specs (code area, test suite, entry points) is relative to the repo root, so `spec` and `implement` can use them from anywhere.

Below, `specs/` means the specs folder chosen here.

## 1. Survey

Read before asking anything, within the scope:
- `AGENTS.md` / `CLAUDE.md`, README, product docs, ADRs, API docs (OpenAPI, GraphQL schema).
- Stack, folder structure, data model (migrations, ORM models), test setup and existing test files.
- Entry points: routes/controllers, RPC/actions, jobs and schedulers, event and webhook handlers, CLI commands, screens.
- Existing specs in any form: `specs/`, `*.feature`, per-ticket specs, acceptance criteria in docs.
- Git history only for orientation (which areas change together, ticket keys), not as evidence of behaviour.

For a large codebase, survey domain by domain; if you can run subagents, one per top-level domain in parallel, each returning entry points, observed behaviour with file references, doubts and existing tests.

## 2. Propose the capability tree

Group the entry points into business capabilities, following the `spec` skill's model: a capability is a business capability, not an endpoint or a ticket; domains mirror the code's feature/domain folders; behaviour shared by several entry points lives in one capability.

Present the tree to the user before writing any file, as a table: domain, capability, what it covers (one line), entry points, code area, existing tests. Also list:
- Areas you propose to leave **not covered** yet (infrastructure, admin tooling, dead code, areas too large for this pass) and why.
- Code that mixes several capabilities or a capability spread across unrelated folders, with your proposal.

Ask only about the tree (names, boundaries, scope), in short rounds (max 3–5 questions), with options and your recommendation. Agree on scope: all capabilities now, or a priority subset (the areas the team will change next) with the rest listed as not covered. Get the tree confirmed before step 3.

Confirming the tree does not confirm any behaviour. Do not ask the user to validate observations one by one: `spec` does it for the ones a change touches. If they settle a doubt anyway, write the answer next to it in the note; it still becomes a rule only through `/spec`.

## 3. Write the scan notes

For each confirmed capability, read its code paths and tests and create `specs/capabilities/<domain>/<capability>.md` from the template:

- **Covers, code area and entry points**: facts, each entry point with the file that handles it.
- **Existing evidence**: tests, docs and legacy specs about this capability, with what each one states. Omit the lines that do not apply.
- **Observed behaviour**: validation, authorization, state transitions, limits and side effects as the code applies them today. One behaviour per line, in business terms, with its evidence. Skip implementation details that nobody would notice from outside.
- **Doubts**: suspected bugs, contradictions, open questions (configuration, external systems, unclear intent) and dead code. Omit the section if there are none.

Work one domain at a time when the tree is large.

## 4. Legacy specs

If the repo already has specs that do not follow the model (one `.feature` per ticket, acceptance criteria in docs), do not move, rewrite or delete them. Link each one from the note of the capability it belongs to, under **Existing evidence**, and record as a contradiction every legacy scenario the code no longer satisfies. `spec` moves their scenarios into the capability when a change touches them.

If the user prefers to keep the legacy convention, stop: the `spec` skill already follows it.

## 5. Write the index

Write `specs/README.md` from the `spec` skill's template: one row per capability, linking to its scan note, with what it covers, entry points, code area and `none yet` as test suite, plus the honest "Not covered by any capability yet" list. If the index already exists, add or update rows only for the capabilities you mapped.

If you cannot write files in this phase, put every file with its target path in your plan, and make writing them exactly as planned the first step once approved.

## 6. Hand-off

Report: capabilities mapped per domain, what was left not covered, and the doubts worth deciding first (suspected bugs with user impact). Say plainly that the notes are unconfirmed, then give the next step: `/spec …` for any new work or to fix a suspected bug. It locates the change through the index, asks about the observed behaviour it touches, and writes the first scenarios. There is nothing to `/implement` after a scan.
