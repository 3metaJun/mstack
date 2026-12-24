# Changelog

## 0.15.3 - 2026-12-24

### Changes

- Let the lead agent do small work directly. The bug-fix, feature, perf-issue,
  and refactoring playbooks and `/how` now delegate only a wide investigation or
  a change large enough to repay a handoff. The lead still reviews and verifies.
- Replace harness-specific wording in `/arena` and the autonomous-run playbook.
- Skill authoring: give the reason for a rule when the agent could not infer it.

### Verification

The full `validate` workflow passed on Linux, macOS, and Windows.

## 0.15.2 - 2026-12-24

### Changes

- Record harness versions reviewed on 2026-12-24: Codex 0.180.0, Claude Code
  2.1.358, OpenCode 2.6.7 and 1.19.6, pi 1.11.0, Antigravity 1.6.4, and Grok
  1.0.116. Runtime arguments are unchanged. pstack has no commits after
  `0.15.51`, so the upstream pins stay.
- Correct the Claude Code effort guidance: the Agent tool accepts a per-call
  `effort` since 2.1.292, and `CLAUDE_CODE_SUBAGENT_EFFORT` sets a default for
  subagents since 2.1.316.

### Tests

- The project receipt test ignores inherited `GIT_CONFIG_*` overrides, so it
  passes under runners that force line endings.
- Fix the `/statechart` type errors that failed its CI job, and correct 11
  upstream digests for `.lean` files that came from a CRLF checkout.

### Verification

The full `validate` workflow passed on Linux, macOS, and Windows. A live
read-only smoke prompt passed on Codex, Claude Code, and pi.

## 0.15.1 - 2026-12-18

### Changes

- Record harness versions reviewed on 2026-12-18: Codex 0.179.0, Claude Code
  2.1.352, OpenCode 2.6.4 and 1.19.6, pi 1.10.0, Antigravity 1.6.0, and Grok
  1.0.112. Runtime arguments are unchanged. pstack has no commits after
  `0.15.51`, so the upstream pins stay.
- Document that Codex 0.176.0 and later omit skill descriptions from the
  model-facing skill catalog by default, so the model picks skills by name
  unless `features.omit_skill_descriptions = false` is set.

### Verification

GitHub Actions cannot start runs on this account, so `npm test` and
`npm run check-package` ran locally through the Fleet `local-ci/verify` gate.
A live read-only smoke prompt passed on Codex, Claude Code, and pi.

## 0.15.0 - 2026-12-05

### Changes

- Sync pstack to `0.15.51`: add `/reframe`, which teaches the expert terms
  for what you are building, and `/no-prose`, which replaces enforceable
  agent-facing prose with checks and prunes the rest by blinded ablation.
- `/statechart` also compiles a Lean 4 proof into a lemma graph and proof
  tree, flagging unproven gaps, failing steps, native code, and custom axioms.
- The `meta-mode` Eval playbook preregisters controls, runs control and
  negative-control arms, and grades deterministically before a blinded judge.
- Record harness versions reviewed on 2026-12-05: Codex 0.174.0, Claude Code
  2.1.337, OpenCode 2.4.5 and 1.19.6, pi 1.8.0, Antigravity 1.5.24, and Grok
  1.0.104. Runtime arguments are unchanged.

### Verification

GitHub Actions cannot start runs on this account, so `npm test` and
`npm run check-package` ran locally through the Fleet `local-ci/verify` gate.
PR #65 also ran the statechart portable suite on Windows and the Lean tests on
Linux.

## 0.14.0 - 2026-11-23

### Changes

- Absorb worktree audit and cleanup safety, hardened `watch-pr` and `ship-pr`,
  and T3 Code tooling from pstack-claude and t3-pstack, including
  `npm run check-t3`.
- `meta-mode` settles contested designs with a prototype, blast-radius,
  statechart, or formal verification, and runs `interrogate` only on request.
- `meta-mode` Shipping lands through a named merge gate and disarms auto-merge
  before it waits on checks.
- Support OpenCode 2: drop `--pure` and read `session export` by CLI major
  version in `recall`.
- Sync pstack to `0.15.46` and the mattpocock/skills pin to `4ae2317`.
- Refresh the README and add T3 Code to the social preview.

### Upgrade notes

- `tools/meta-mode/check-plan.mjs` is removed. The multi-phase plan playbook
  (`skills/meta-mode/playbooks/multi-phase-plan.md`) now verifies a plan
  through per-PR unit, live, and perf checkboxes instead of a linter run.

### Verification

GitHub Actions cannot start runs on this account, so `npm test` and
`npm run check-package` ran locally through the Fleet `local-ci/verify` gate.

## 0.13.1 - 2026-10-30

### Changes

- Add the `"autopilot, don't merge"` trigger phrase to the `meta-mode`
  Autopilot-stack entry, matching pstack `0.15.36`.

### Verification

PR #57 passed all 11 required checks.

## 0.13.0 - 2026-10-30

### Changes

- Sync pstack to `0.15.36`, including the TypeScript statechart compiler,
  refreshed statechart fixtures, `ketchup-video`, and updated agent workflows.
- Update PR watcher, plan parsing, upstream baselines, and current harness
  version notes.
- Add Linux and Windows CI for the statechart compiler and TLC CLI.

### Verification

PR #56 passed all 11 required checks, including 368 Linux statechart tests and
the Windows compiler, render, and TLC CLI checks.

## 0.12.1 - 2026-10-30

### Changes

- Publish npm packages and create matching GitHub Releases automatically through GitHub Actions trusted publishing.

## 0.12.0 - 2026-10-23

### Changes

- Sync pstack from `11713c6` to `eb4db2b`. The bundle grows from 54 to 60
  skills. It adds `create-formal-verification-skill`,
  `maintain-formal-verification-skill`, `statechart`, `in-your-own-words`, and
  `sharpen`, and updates the guides and provenance manifests.
- `/setup-mstack` now offers once to generate a formal verification skill when
  the project has none.
- Normalize line endings for `.cfg`, `.mmd`, and `.tla` files in skill baseline
  digests, so a baseline recorded on a Windows checkout matches one on Linux.
- The `statechart` CLI prints paths with `/` on every platform.
- Record the current Claude Code, Codex CLI, OpenCode, pi, Antigravity, and
  Grok versions in the docs.
- Add Dependabot version updates.

### Upgrade notes

Reinstall mstack to receive the new skills:

```bash
npx @3metajun/mstack --harness all --replace
```

### Verification

PR #54 passed the full Node 18/22 matrix on Linux, macOS, and Windows, plus
meta-mode, package, and strict upstream checks. The `statechart` tests pass on
Windows; the tests that need TLC are skipped.

## 0.11.0 - 2026-10-11

### Changes

- Sync pstack to `11713c6`, including the new `ketchup` skill and refreshed guides, automations, and upstream manifests.
- Preserve mstack portability adaptations while updating the upstream validation pin and reviewed baselines.

### Upgrade notes

Reinstall mstack to receive the latest pstack content and the `ketchup` skill:

```bash
npx @3metajun/mstack --harness all --replace
```

### Verification

The release PR passed the full Node 18/22 matrix on Linux, macOS, and Windows, plus meta-mode, package, and strict upstream checks.

## 0.10.0 - 2026-10-10

### Changes

- Keep MCP tools out of read-only runs. `run-role --read-only` and the smoke
  check now pass `--no-mcp` to pi and `--strict-mcp-config` to Claude Code. A
  built-in tool allowlist alone left configured MCP servers reachable: pi 1.0.4
  and later keeps MCP tools when `--tools` lists plain names, and Claude Code's
  `--tools` selects from the built-in set only.
- Sync mattpocock/skills from 6654f6b to 49dd158. `diagnosing-bugs` reads
  `GLOSSARY.md` after upstream's rename of `CONTEXT.md`, and asks for a `diff`
  against a pristine copy when a failing test was forced by mutating code or a
  fixture. `docs/upstream-sync-matt-49dd158.md` lists what was not ported.
- Add a `release` workflow. When a new version lands on main it runs `npm test`
  and creates the `v<version>` GitHub Release from that version's section in
  this file. It runs only on main and warns while the version is missing from
  npm. Publishing to npm stays manual.
- Add `npm run upstream-drift` and a weekly `upstream-drift` workflow. They
  list upstream commits that are not ancestors of the pins in
  `profiles/upstreams.json` and touch the adapted paths. The workflow keeps one
  "Upstream drift report" issue current.
- Drop PowerShell CLIXML records from the smoke check's reported output, so the
  CLI's own error is visible on Windows.
- Record in `docs/harness-adapters.md` that every skill stays model-invocable
  on purpose, and cover Grok and Antigravity in the README and social preview.

### Upgrade notes

Reinstall skills to receive the `diagnosing-bugs` update. `run-role --read-only`
and `smoke-harnesses --execute` on pi now need pi 1.0.4 or newer, because older
versions reject `--no-mcp`. A Claude Code read-only run no longer loads MCP
servers from user or project configuration. A project that kept its domain
glossary in `CONTEXT.md` for `diagnosing-bugs` should rename it to
`GLOSSARY.md`. Codex documents its `read-only` sandbox for shell commands, and
mstack has not checked whether it limits configured MCP tools.

### Verification

The pull request passed Node 18/22 CI on Linux, macOS and Windows with the
package and pinned-source checks, and an adversarial review whose four findings
were fixed before merge. The read-only live prompt passed on Windows with Claude
Code 2.1.296, Codex CLI 0.162.0, OpenCode 1.18.34 and pi 1.1.0; pi and OpenCode
ran with an explicit `--model`. Whether an MCP tool is actually absent in those
runs was taken from each CLI's documentation, not observed with a configured
server. The `release` workflow ran once on main and found the existing v0.9.0
release; this release is the first one it creates. The `upstream-drift`
workflow has not run on GitHub yet.

## 0.9.0 - 2026-10-06

### Changes

- Adapt mstack to T3 Code. `docs/t3code.md` explains how each T3 provider finds
  skills, the install commands per provider, `$name` invocation, worktrees, a
  `t3.json` setup recipe and T3's own safety rules. `docs/session-context/T3-CODE.md`
  is an opt-in routing note for sessions that have the `t3-code` MCP tools.
- Add T3 host bindings. `skills/meta-mode`, `recall` and `create-verification-skill`
  gain `references/hosts/t3code.md`, and the playbooks point to it in neutral
  wording. Where T3 provides the primitive, the references bind delegation to
  `delegate_task`, PR watching to `watch_pull_request`, scheduling to
  `schedule_task`, thread history to `t3_thread_search` and `t3_thread_read`, and
  runtime evidence to `preview_*` and `device_*`. Shipping keeps a bounded
  merge-confirmation task because T3 does not wake a thread on merge. `npm test`
  now fails when a T3-only tool name appears under `skills/` outside
  `skills/*/references/hosts/`.
- Add `antigravity` and `grok` harnesses. Antigravity installs to
  `~/.gemini/antigravity-cli/skills` (override `HARNESS_SKILLS_ANTIGRAVITY_DIR`)
  and Grok shares `~/.agents/skills` (override `HARNESS_SKILLS_GROK_DIR`). Both
  have `run-role` and `smoke-harnesses` runtimes; `runtime.promptArgs` places
  flags that take the prompt as their value. Cursor needs no target because it
  reads `~/.agents/skills`.
- Add project-scope install: `--project <repo>` copies skills into each
  harness's project root (`.agents/skills`, `.claude/skills`). It refuses
  artifacts, `--migrate` and `--environment`, rejects project paths that
  resolve into a user skill root, the package, an enclosing discovery root or
  installer storage (symlinks, junctions and case variants included), and keeps
  `--replace` backups beside the skill roots.
- Add provider instances and effort options to model roles. `overrides.t3code`
  and `budgets.t3code` accept `<provider>/<model> (<effort>)` strings or
  `{ provider, model, effort }` objects, and `model-budget` sets the effort from
  a catalog's explicit option list. Harness role strings stay opaque. Reserved
  keys such as `__proto__` are rejected and budget writes use own properties.
  `setup-mstack` reads the T3 reference on a host that lists provider instances.
- Add the `mstack-help` entry skill (54 skills) for install, setup and "which
  skill fits" questions. `profiles/local-skills.json` lets `skill-baseline`
  record a wholly local skill, and `--check` derives upstream ownership from the
  profiles so a manifest cannot reclassify an upstream file as local.
- Reject skill frontmatter that Cursor and Antigravity silently drop: a plain
  `name` or `description` that is invalid YAML (`: `, ` #`, a leading
  indicator, malformed quoted or block scalars) or a name outside T3's chip
  pattern. A ` #` in a plain scalar is rejected on purpose, since YAML would
  truncate the value there.
- Detect filesystem case sensitivity for installer path keys instead of
  lowercasing on macOS, so a case-sensitive volume no longer reports distinct
  paths as overlapping.

### Upgrade notes

Reinstall skills to receive `mstack-help` and the updated playbooks.
`--harness all` now also covers `antigravity` and `grok`: Antigravity gets its
own copy in `~/.gemini/antigravity-cli/skills`, and Grok joins the shared
`~/.agents/skills` copy, so a rerun on an existing machine adds the Antigravity
copy. `--project` installs skills only, and a
fresh T3 worktree contains only committed files, so commit the project copy or
use the user-level install. Existing `models.json` files stay valid.
Contributors with skills whose plain-scalar `description` contains `: ` or ` #`
must quote it. `docs/guide/07-overnight.md` now mentions `schedule_task`.

### Verification

Seven of the eight pull requests (all but the case-sensitivity fix) were
reviewed with pi (provider relay-gpt, model GPT-6.1-SOL) until the last round
returned no blocker or major findings, and every one passed Node 18/22 CI on
Linux, macOS and Windows with the package and pinned-source checks. The T3 behavior described here was checked against the T3
Code source at commit 8f75697, not against a running T3 Code session. The
merge-confirmation task, `delegate_task` targets and effort option resolution
were not exercised live. The `agy` and `grok` read-only arguments and
`run-role` calls were run against agy 1.2.16 and Grok CLI 1.0.46; agy's
`--mode plan` is an agent mode, not a tool restriction.

## 0.8.0 - 2026-10-06

### Changes

- Sync pstack from f5bdd68 to 2cbf585. Add `benchmark-checklist`, `correct` and
  `principle-explain-the-number` (53 skills). Subagents are fresh by default,
  autopilot audit ticks run hourly, `architect` screens designs for agent
  mistakes, `perf-issue` and `hillclimb` follow the performance mantras, and the
  Opening a PR playbook prefers the run's built-in PR tool. The upstream model
  slug and Cursor rule edits are not ported. `poteto-help` is skipped because it
  needs repository docs that the installer does not ship.
- Keep autopilots restart-safe without `/goal`: on the operator's go the root
  writes a program objective (queue, order, verification rule, who merges, done
  condition) to a saved `program.md` or the Harness goal mechanism, and every
  hourly tick re-reads it. `check-plan.mjs` requires the objective and hourly
  cadence in program checklists, outside fenced examples.
- Add a Claude Code SessionStart hook to the plugin (`hooks/hooks.json`,
  `scripts/session-hook.mjs`). It routes multi-file or unknown-cause work to
  `meta-mode` on startup, resume, clear and compact. Turn it off with
  `"sessionHook": false` in `~/.config/mstack/models.json`. The installer path
  ships no hook. `readModelConfig` now reads UTF-8 BOM and UTF-16 LE files.
  Plugin validation checks the hook, its context file and agent paths.
- Harden `check-plan.mjs`: strip a UTF-8 BOM, parse fences like CommonMark
  (at most three spaces of indent), and require a box under each program task
  and under Close the program.
- Harden `worktree-audit`: scan Claude, Codex (`CODEX_HOME`) and pi session
  stores, match Windows, UNC and JSON-escaped path spellings without matching
  sibling paths, and mark a worktree safe only when its HEAD is in `origin/main`
  or exactly matches a PR merged into `main`.
- Add `docs/guide/12-claude-code-routing.md`.

### Upgrade notes

Reinstall skills to receive the new and updated skills. The hook ships with the
Claude Code plugin only and needs `node` on PATH; the plugin and the installer
should not both be active on one machine. Plans that already use the old
`/goal` and 30-minute tick wording fail `check-plan` until they name the program
objective and the hourly cadence. Effort-level agent variants were evaluated and
not added: the Codex agent conversion rejects an `effort` field and a
Claude-only generated copy would be dead code.

### Verification

Each of the three pull requests was reviewed with pi (provider relay-gpt, model
GPT-6.1-SOL) until its last round returned no P0 or P1 findings, and Node 18/22
CI passed on Linux, macOS and Windows with the package and pinned-source checks.
`claude plugin validate . --strict` passed for the hook PR on Claude Code
2.1.289. The hourly program-objective flow was not exercised through a real
restart.

## 0.7.0 - 2026-10-03

### Changes

- Add a Claude Code plugin marketplace (`.claude-plugin/`) so
  `claude plugin marketplace add 3metaJun/mstack` followed by
  `claude plugin install mstack@mstack` installs all 50 skills and both agents,
  including the files `meta-mode` needs under `tools/meta-mode`. The plugin
  version tracks the npm version.
- Add `npm run pack-claude-skills` to validate skills against Claude upload
  limits and build one zip per skill for Claude Desktop chat, Cowork, and
  claude.ai. The packer rewrites links that leave a skill, leaves code alone,
  rejects reference-style links that cannot be rewritten, applies the Agent
  Skills name rules, and checks the Skills API's 30 MB limit against
  uncompressed bytes.
- Check the Claude plugin manifest and its version in `npm test` and
  `npm run check-package`, and skip the local `.pi` runtime directory in the
  private-data scan.

### Upgrade notes

No skill content changed. Use either the plugin or the installer for Claude
Code on one machine, because both load and the duplicates compete for the skill
listing budget. Upload packages have not been tried against Claude Desktop or
claude.ai. Claude's skill-authoring documentation gives a 1,024-character
description limit while a Help Center article gives 200; several skills exceed
200, so shorten descriptions for the upload if one is rejected.

### Verification

Both pull requests passed independent subagent review with the confirmed
findings fixed (three rounds for the packer). Node 18/22 CI passed on Linux,
macOS, and Windows, together with package checks and both pinned-source
integrity checks. `claude plugin validate . --strict` passes with Claude Code
2.1.287, and an isolated install loaded 50 skills and 2 agents.

## 0.6.0 - 2026-10-03

### Changes

- Reconcile autopilot owner babysitting, code-ready verification rounds, stack
  topology ownership, and isolated replacement writers.
- Bind swarm evidence to the requested SHAs and measurement methods. Identify
  decision-log run boundaries and preserve corrections through append-only rows.
- Remove reflect's fixed finding count and port the requested upstream prompt
  reductions across the shared skill tree.
- Add `npm run model-budget -- --harness <name> --budget <label> --catalog <file>`
  to preview detected-model effort rewrites. Add `--apply` after reviewing the
  preview. Aliases and other Harness choices are preserved; unresolved models
  and duplicate reviewer panels reject writes.
- Allow individual shipping lane results to survive tests, docs, or lint-only
  changes after documented build-output comparisons. Dev-server lanes and
  lanes without saved build output rerun; CI and review always run fresh.

### Upgrade notes

Reinstall skills to receive the workflow updates. Reasoning budgets choose an
available effort variant, not a token or spending cap. Prompt reductions apply
across Harnesses; equivalent model behavior was not established by the tests.
The upstream pins remain unchanged because these are selective reviewed ports.

### Verification

Both changes passed independent subagent review with the confirmed findings
fixed. Node 18/22 CI passed on Linux, macOS, and Windows, together with Bun tests
and typechecking, package checks, and both pinned-source integrity checks.

## 0.5.0 - 2026-09-21

### Changes

- Publish as an official pi package: declare the `pi` manifest, tag the npm
  package with the `pi-package` keyword, and list skills explicitly so mstack
  appears in the pi.dev/packages gallery. Install with
  `pi install npm:@3metajun/mstack`.

## 0.4.2 - 2026-09-18

### Fixes

- Fetch release tags in CI so migration fixtures can verify released content.
- Keep the pinned upstream commit in CI aligned with the checked-in manifests.

## 0.4.1 - 2026-09-12

### Upgrade notes

Run `npx @3metajun/mstack@0.4.1 --harness all --migrate --replace --dry-run`
to inspect the migration, then repeat without `--dry-run`. Recognized legacy
copies are backed up outside skill discovery roots. Unrecognized local
copies stop migration before writes. SSH migration must run locally on the
target machine.

### Fixes

- Share one canonical skill copy across Codex, OpenCode and pi. Claude keeps
  its adapter and derives skill names from directories, so OpenCode skips its
  duplicate copy without changing global settings.
- Migrate legacy copies, archived backups and interrupted stages with retained
  originals and rollback. Validate physical path aliases before writing.
- Keep agent definitions in native directories and shared tools beside their
  skills. Deduplicate compatible explicit and remote targets.
- Reuse target resolution in the installer and smoke checks so OpenCode and pi
  checks inspect the shared installation.

## 0.4.0 - 2026-09-12

This release adds a shared project workflow for teams using pstack and mstack
in the same business repository.

### Upgrade notes

- Use `npx --package @3metajun/mstack@0.4.0 mstack-policy --help` to run the new
  CLI. Reinstall mstack skills to get the shared contract instructions.
- Adoption is explicit. Initialize the project policy, reconcile existing
  verification definitions into `.harness/verify/<app>/`, prove the contract
  against the running app, and generate its wrappers. See the
  [adoption guide](docs/guide/11-mixed-harness.md).
- Initialization exports a standalone checker for business CI. Review its
  updates with the project policy. Configure GitHub branch protection separately.

### Changes

- Add `mstack-policy init`, `wrappers`, `check`, `preflight`, and `record` for
  project setup, structural checks, isolated Git work, and verification receipts.
- Keep app contracts, feature maps, and helpers in one canonical directory.
  Neutral wrappers support Cursor, Grok Bot, Codex, Claude Code, OpenCode, and pi.
  Cursor and Codex share an `.agents/skills` wrapper to avoid duplicate discovery.
- Route verification creation, maintenance, setup, and Benny to the shared map.
  Project entry instructions also direct native pstack to the repository workflow.
- Check the linked worktree, branch, and base before verification. Record command
  results and evidence digests, and reject stale or modified receipts.
- Track reviewed upstream adaptations with source and target digests.
- Handle Windows path aliases and CRLF receipts, and run the CLI correctly
  through npm launchers and linked package paths.

### Verification

The implementation passed the Node 18 and 22 CI matrix on Linux, macOS, and
Windows, package checks, both pinned-source integrity checks, and the meta-mode
Bun tests and typecheck. Installed tarballs passed CLI checks through npm
launchers and Windows junctions.

In the inkScroll pilot, Codex with mstack and Grok loading the pinned native
pstack source completed book creation, reload, IndexedDB readback, and editor
navigation. Both produced verification receipts and cleaned up their own
browser and server. This pilot did not test marketplace discovery or audit
every feature. Receipts check command results and evidence integrity; app
behavior still needs review.

## 0.3.0 - 2026-09-11

This release includes the workflow, installation, and model execution fixes
merged since npm version 0.2.0.

### Upgrade notes

- `run-role` no longer treats `inherit-parent` as the new CLI's default model.
  Add `--parent-model <known-parent-model>` to inherit explicitly, or choose
  `--model auto` to use the CLI default. An explicit `--model <name>` also works.
  Calls without a model configuration need an explicit model selection too.
- Codex's optional agent artifacts are now TOML files in `CODEX_HOME/agents`,
  defaulting to `~/.codex/agents`. Reinstall with the `agents` artifact selected.
  A custom remote skill directory needs an explicit agent artifact target.
- Malformed or repeated model options and whitespace-padded model names are
  rejected. History commands reject repeated single-value options while
  allowing repeated `--exclude` arguments.

### Changes

- Restore upstream workflow instructions, design references, TypeScript
  examples, and missing support files. Integrity checks now cover all 50 skill
  trees and moved files against both pinned upstream sources.
- Support reviewer model lists, explicit list selection, and concurrent
  read-only execution with per-model output and failure reporting.
- Ship a standalone history reader for Codex, Claude Code, OpenCode, and pi.
  It scopes reads to the requested workspace, reconstructs supported branches,
  bounds excerpts, and preserves warnings about incomplete results.
- Complete the bundled skill-authoring workflow and installed-skill fallbacks
  for `recall`, `reflect`, and `automate-me`.
- Correct Harness metadata and agent formats, preserve agent bodies during
  conversion, and reject conflicting or invalid artifact targets before writes.
- Keep npm ignore rules outside the reviewed runtime tree so installed-package
  integrity checks succeed. CI rejects packages missing any reviewed skill file.

### Verification

The integrated source passed 125 tests on Windows with one expected Unix-only
skip, package checks, and both pinned-source integrity checks. CI covers Linux,
macOS, and Windows on Node 18 and 22.

Real diagnosis workflows loaded the restored skill, reproduced an asynchronous
cache invalidation failure, and identified its cause in pi, OpenCode, Claude
Code, and Codex. The Claude Code and Codex runs used GLM in Debian WSL. Codex
completed with `low` reasoning effort; its first `max` run timed out. Its
sandboxed test subprocess needed a direct invocation of the same test file to
show the individual assertions. These checks cover the diagnosis workflow, not
every skill or model setting.
