# ralph-wiggum-plugin

A CLI-agnostic Ralph autonomous-development loop. Drives either the [Claude Code](https://docs.claude.com/en/docs/claude-code) (`claude`) or [Cursor](https://cursor.com) (`cursor-agent`) headless CLI from a terminal, with token accounting, context rotation, gate-run verification, guard hooks, retry/backoff, and Spec Kit integration.

> "That's the beauty of Ralph — the technique is deterministically bad in an undeterministic world." — Geoffrey Huntley

## What it is

The Ralph loop is a **shell script you run in a terminal**. It spawns the agent CLI as a subprocess, reads its stream-json output, tracks tokens, rotates context when the window fills, and keeps going until the task is done or the safety cap on agent respawns is reached. The loop is editor-agnostic: the editor you have open is irrelevant.

A healthy ralph **loop** runs as one continuous agent process — it commits as it goes and keeps moving until a real stop condition fires. It only respawns the agent (looping) on hard signals: context-window pressure, consecutive gate failures, or a rate-limit backoff. Looping is fine when needed but flow is much better — a single small spec usually completes in one loop.

The Claude Code plugin wrapping (slash commands, plugin manifest, and specialist skills) is a Claude Code-only enrichment. **For Claude Code users, install as a plugin** — it unlocks the acceptance-evaluation skills (`running-acceptance-evaluation`, `verifying-acceptance-criteria`, `addressing-acceptance-gaps`) and the guard hook that enforces gate discipline. Standalone-script users still get the full loop infrastructure but without those extras.

## Feature set

The plugin's intended behaviors, with where each is implemented. Use this as
the inventory when reviewing the loop's reliability end-to-end.

### Graceful context management & restarts
- The context size rotation keys on is the one the API reports for each request — system prompt, tools, retained thinking and all tool traffic — on the Claude CLI; `activity.log` marks it `ctx:api` on each `TOKENS` line. cursor-agent reports none and keeps a byte estimate.
- Stream parser fires `WARN` at `WARN_THRESHOLD` (`check_gutter` in `stream-parser.sh`) and touches `.ralph/context-warning-active`.
- The framing prompt instructs the agent to check `context-warning-active` and `stop-requested` after every commit and yield with a handoff write if either is present.
- Loop detects 🤝 `GRACEFUL YIELD` when handoff.md was written this iteration (`_detect_graceful_yield` in `ralph-common.sh`) — distinguishes a good yield from a force-killed `ROTATE` / `TURN_END`.
- At 100% (`ROTATE_THRESHOLD`), the loop force-kills the agent. The next session reads the inlined handoff block from `build_prompt`.

### Stop-signal adherence
- Touch `.ralph/stop-requested` to ask the loop to halt. Agent honors at the next post-commit breadcrumb check.
- The loop's driver-side check (`run_ralph_loop`) honors `stop-requested` if the agent didn't yield voluntarily — distinguishing graceful from forced via the same `_detect_graceful_yield` helper.
- `stop-requested` honored → loop writes `.ralph/.loop-stopped-by-user` → `--evaluate` chain is **skipped** (operator intent is "halt", not "ready for verification").

### Script call filters & transparent rewrites
- `PreToolUse` hook (`ralph-guard.sh`) registered via `hooks/hooks.json` (record-keyed-by-event-name schema; the wrong-schema 0.12.4 bug is fixed in 0.12.5).
- `.ralph/command-policy` has five sections, evaluated in order: `[gates] → [rewrite] → [deny] → [wrap] → [protect]`, plus an optional `[lanes]`.
  - `[gates]` — **required.** Declares the three tier-gate commands (`basic | <cmd>`, `full | <cmd>`, `final | <cmd>`). Loop refuses to start if any are missing.
  - `[rewrite]` — project-specific regex transforms (e.g. `pnpm nx X → pnpm X`). Transparent via `updatedInput`. Fields are split on a `|` with whitespace on both sides, so a regex may use `(a|b)` alternation.
  - `[deny]` — hard block with `permissionDecision: deny` (e.g. containerized E2E).
  - `[wrap]` — auto-routes other commands through `gate-run.sh <label> <cmd>` transparently. Labels: `basic | full | final | unit | integration | e2e | lint | format`.
  - `[protect]` — bare invocation OK; pipe/redirect denied.
  - `[lanes]` — `marker-regex | lane command`: a tier gate that failed in that lane is refused until the lane's command passes alone (bounded; fails open).
- Canonicalization (`_canonicalize` in `ralph-guard.sh`): env-prefix stripped, pipes/redirects stripped, a package-local binary path (`./node_modules/.bin/X`) mapped to the lockfile's exec form (`pnpm X`, `yarn X` or `npx X`), `pnpm run X` / `pnpm exec X` / `pnpm -s X` / `pnpm --silent X` normalized to `pnpm X`. Compound chains (`cd dir && pnpm A; pnpm B`, and commands on separate lines) split the way the shell reads them — quoted strings, substitutions and heredoc bodies never split — and every command in the chain meets `[rewrite]`, `[deny]`, `[wrap]` and the direct-runner check. A rewrite or wrap replaces only the command it matched, so the rest of the chain runs as written, and a gate still in flight exits 75, so a `&&` behind it waits for the verdict. A rewritten or wrapped command runs without its pipes and redirects, and an env prefix on one is denied, naming the variable: it could not reach the command, and a setting the gate never saw must not pass as one it did. A command that runs the gate harness (`bash …/gate-run.sh <label> <cmd>`, or the `.ralph/gate-runner` form) puts `<cmd>` to `[rewrite]` and `[deny]`, and a rewritten one runs and is cached in its rewritten form.
- A `[rewrite]` that produces `pnpm <name>` where `<name>` is no root `package.json` script, pnpm subcommand or package-local binary is denied instead of emitted — the denial names the root scripts that do exist.
- Activity-log emoji: 🔀 `GUARD REWRITE` on transparent rewrites, ⛔ `GUARD DENY` on hard blocks.

### Multi-consecutive gate checks without an interleaving change
- `ralph-guard.sh`'s gate cache blocks re-running the command a gate label last ran when nothing has changed since its verdict: the same command `gate-run.sh` recorded with that verdict (`.ralph/gates/<label>-latest.cmd`, compared without quotes, with `pnpm run`/`pnpm -s` spellings normalized, its arguments in any order and Nx's `--outputStyle` dropped), no Write/Edit since the last run (`LAST_WRITE_TS` vs `LAST_GATE_TS` in `$XDG_STATE_HOME/ralph/<workspace-hash>/`), and a working tree — `HEAD`, tracked changes, untracked files git does not ignore — identical to the one `gate-run.sh` recorded with that verdict (`.ralph/gates/<label>-latest.tree`). A different command under the same label — another project's `pnpm test-unit <project>` — runs. An edit made through Bash re-opens the gate; environmental remediation (daemon restarts, cache resets) touches no such file and does not. The guard judges a whole Bash command before any of it runs, so an edit chained in front of a gate has not happened yet, and the denial says so.
- Prevents the "run gate → read output → re-run gate for more output" anti-pattern that wastes minutes per loop.

### Gate-level adherence (three-tier model)
- Framing's `## Gate Selection` block interpolates the project's `[gates].basic` (per-task default) and `[gates].full` (on `[risky]` tasks and at end-of-loop), and names the loop's completion gate: `full` in the impl loop, `final` in the eval loop. The `final` tier is reserved for the eval loop.
- `gate-run.sh` enforces 8 canonical labels (3 tier labels `basic | full | final` + 5 kind labels `unit | integration | e2e | lint | format`) and writes `<label>-latest.{log,exit,cmd,summary}` per label.
- Tier-command label-lock, both directions. **Command→label:** each of the three `[gates]` commands must run under its own tier label — closes the "relabel to escape the gate cache and fish for green" anti-pattern. **Label→command:** a tier label refuses any command but its pinned one, exiting 64 before anything runs (nothing is executed, no breadcrumb is written). A gate under `full` that isn't `[gates].full` can never satisfy completion, so it fails in seconds instead of surfacing hours later at COMPLETE.
- Completion guard `_complete_allowed` refuses `<promise>ALL_TASKS_DONE</promise>` unless the loop's completion gate (`full` in the impl loop, `final` in the eval loop) ran its pinned `[gates]` command — `<tier>-latest.cmd` matches — AND `<tier>-latest.exit` is 0. A block whose cause is a `[gates]` disagreement (rather than a red or missing gate) is terminal on the **first** occurrence — the agent cannot edit `command-policy`, so looping again is guaranteed waste; it stops and writes a post-mortem instead.
- **Open items** — a Spec Kit run records what it defers, finds out of scope or cannot decide as rows in `open-items.md`, in the same folder as the launch tasks file (a rule in both the adaptation guide a generated prompt is built from and the fallback `speckit-prompt.md`; the agent-layer `speckit` module seeds the template). The completion guard also refuses while a row's last column, `Disposition`, is not `fixed`, `ticketed <link>`, `blocked: <reason>` or `accepted <operator>`, and the refusal names the rows. `blocked: <reason>` is for a row only the operator or an outside party can settle: it does not hold completion, and the run lists it for the operator. No `open-items.md`, no task-file breadcrumb, or a file with no `Disposition` table is not judged. It cannot tell who wrote `accepted`. The check is `shared-scripts/open-items-check.sh <open-items.md>`; `--blocked` lists the blocked rows.
- **Nothing external holds completion** — a run never waits on CI on `main`, a merge, a credential or a person. A `[ ]` line that ends in `(blocked: <reason>)` or `(post-merge: <ticket>)` does not count as open, in tasks.md or the acceptance report; a marker with no reason, or with text after it, does. When a loop completes it prints, and records in `progress.md`, what it leaves for the operator: those lines, the acceptance report's `## Follow-ups`, and blocked open items (control characters stripped, at most 20 items of 200 characters).

### Smooth handoff between loops
- `.ralph/handoff.md` has three managed sections:
  - `## Working set` — written by the agent before yielding (current task, files in flight, next planned step). The framing reminds it; the Stop hook (`handoff-check.sh`) emits a soft warning if it's stale.
  - `## Last gate state` — rewritten by `stream-parser.sh` after every gate-end.
  - `## Auto-enriched state` — appended by the loop on `ROTATE` / `TURN_END` (last commit SHA + subject, last `[x]` task, next unchecked task, and how long ago the `## Working set` content last changed — however it was written). Mechanical carry-over even when the agent was force-killed.
- The next loop inlines the whole file via `build_prompt`'s `## Handoff from previous loop` block.

### Effective and reliable eval loop
- `--evaluate` chains an acceptance-evaluation loop after the main loop emits `ALL_TASKS_DONE`, or at once when a relaunch finds every task already done.
- The verifier records a criterion it cannot prove inside the worktree as a `## Follow-ups` bullet, not a gap, when the ground truth marks it post-merge, or when its local part passes and a ticket tracks the rest. A failing local part, or an untracked remainder, is still a gap.
- `ralph-evaluate.sh` orchestrates two roles in alternation: `running-acceptance-evaluation` skill (orchestrator), which delegates to `verifying-acceptance-criteria` (VERIFIER role) or `addressing-acceptance-gaps` (REWORK role) via the `Task` tool.
- Drives `.ralph/acceptance-report.md` — checkbox state advances the loop. Verifier runs the project's `[gates].final` command under label `final` independently; rework loops fix logged gaps.
- The verifier records a `## Results` bullet per criterion and surface (`- <criterion> | <surface> | pass|fail`; surfaces come from `| surface:` on a criterion). The orchestrator picks its mode with `ralph-evaluate.sh mode`, which starts a rework only once every criterion and named surface has a result (`verify-coverage.sh`); it refuses the same gap set twice, then reworks anyway. A ground truth with no readable criteria is not judged.
- Starts on an empty gates dir, so no implementation-phase verdict can satisfy its guard. The implementation phase's gates are kept in `.ralph/gates.impl/`; a relaunched eval keeps its prior run's as `.ralph/gates.eval-<UTC stamp>/`. Nothing is deleted.

### Proper dynamic prompt generation
- `prompt-resolver.sh` reads the project's `speckit-implement` skill, applies the adaptation guide, and invokes `claude -p --model sonnet --effort medium` to produce a loop-adapted body.
- Composite hash cache (`<sha(speckit)>:<sha(guide)>`) regenerates on either input change.
- Safety addendum (`_ensure_breadcrumb_checks`) auto-injects the breadcrumb-check paragraph if the generator paraphrased it away.
- Framing (`build_prompt`) owns Stop conditions, the after-commit flow, and the handoff contract — the body is purely task-execution mechanics.

## ⚠️ Blast radius

Ralph runs the agent **with all tool approvals pre-granted** — `--dangerously-skip-permissions` for `claude`, `--force` for `cursor-agent`. This is intentional: the loop runs unattended and cannot pause for permission prompts.

**Consequences:**
- Run **only in a dedicated worktree** with a clean git state.
- **Never** run against a repo holding uncommitted work you care about.
- Prefer a fresh branch; the loop will commit on whatever branch is checked out.
- Sandboxing comes from your worktree isolation, not from per-tool approval.

There is no flag to disable YOLO mode. That's the point of Ralph.

## Get started

### Prerequisites

- **git**
- **jq** (`brew install jq` on macOS, `apt-get install jq` on Debian)
- **At least one agent CLI**:
  - `claude`: `npm install -g @anthropic-ai/claude-code`, then `claude login`
  - `cursor-agent`: `curl https://cursor.com/install -fsS | bash`
- **gum** (optional, nicer interactive UI): `brew install gum`

### Install

#### Recommended (Claude Code users) — install as a plugin

Unlocks slash commands, specialist skills, and the guard hook (blocks direct test-tool invocations, enforces gate-run.sh discipline).

```
/plugin marketplace add lockstride/claude-marketplace
/plugin install ralph-wiggum-plugin@lockstride-marketplace
```

Then from your project worktree:

```
ralph
```

#### Fallback (other CLIs / no plugin support) — standalone scripts

You get the full loop infrastructure, but the agent runs without the specialist skills. Functional, just less resilient on hard tasks.

```
# Option A: install.sh (drops scripts into .claude/ralph-{scripts,templates}/)
curl -fsSL https://raw.githubusercontent.com/lockstride/ralph-wiggum-plugin/main/install.sh | bash

# Option B: git clone
git clone https://github.com/lockstride/ralph-wiggum-plugin.git ~/ralph-wiggum-plugin
~/ralph-wiggum-plugin/shared-scripts/ralph-setup.sh /path/to/your/repo
```

### Smoke test a single loop

```
ralph-once --cli claude --spec
```

## Usage

### Interactive launcher

```
ralph
```

Walks you through:
1. CLI (`claude` or `cursor-agent`)
2. Model
3. Prompt source (`PROMPT.md` / custom file / Spec Kit spec dir)
4. Max loops (safety cap; 1 is the expected number for a well-flowing run)

### Scripted / unattended

All interactive prompts are skipped when the corresponding flag is present:

```
# Drive Claude Code against the newest spec, 30 iters
ralph --cli claude -m opus --spec -n 30

# Drive Cursor against a specific prompt file
ralph --cli cursor-agent --prompt-file PROMPT.md

# Drive Claude against a named spec, with a branch and PR
ralph --cli claude --spec 20260131-example-feature --branch feature/example --pr
```

### Flags

| Flag | What it does | If omitted |
|---|---|---|
| `--cli <claude\|cursor-agent>` | Which agent CLI to drive | interactive picker (pre-selects `claude`) |
| `-m, --model <id>` | Model name | interactive picker (pre-selects `opus` for Claude, `composer-2` for Cursor) |
| `-n, --loops N` | Max loops (safety cap) | interactive picker (pre-fills `20`) |
| `--branch <name>` | Work on a named branch | current branch |
| `--pr` | Open a PR when complete; requires `--branch` | off |
| `--evaluate` | Chain acceptance evaluation loop after main loop completes (env: `RALPH_CHAIN_EVALUATE=1`) | off |
| `--eval-loops N` | Cap for the chained eval loop (env: `RALPH_EVAL_MAX_LOOPS`) | 10 |
| `-v, --version` | Print version and exit | — |
| `-h, --help` | Show help | — |

**Prompt source** — mutually exclusive, pick at most one:

| Flag | Behavior |
|---|---|
| *(none)* | Interactive picker prompts you to choose |
| `--prompt` | Uses `PROMPT.md` at the workspace root |
| `--prompt-file <path>` | Uses the file at `<path>` |
| `--spec` | Uses the most recent Spec Kit spec dir by mtime |
| `--spec <name>` | Uses the named Spec Kit spec dir |

### What runs in your repo

After the loop starts, Ralph writes to `.ralph/` (git-ignored automatically):

- `progress.md` — human-readable session log
- `guardrails.md` — lessons learned from past failures (the agent reads this)
- `errors.log` — failures detected by the stream parser, and guard denials (`GUARD DENY`, with the guard's reason)
- `activity.log` — real-time token usage + tool calls
- `effective-prompt.md` — the rendered prompt fed to the agent at each loop start
- `handoff.md` — rolling state document, injected into the framing prompt every loop (see [Handoff state](#handoff-state) below)
- `gates/` — per-label logs, exit breadcrumbs, summary files, lock dirs for gate-run.sh
- `policy-proposal` — write-only escape hatch for the agent when `command-policy` *itself* is the blocker (see [Command policy](#command-policy))

**Breadcrumb files** (placed in `.ralph/`):

| File | Required | Purpose |
|---|---|---|
| `command-policy` | **yes** | Single source of truth for gate tiers + routing — see [Command policy](#command-policy) below. The loop refuses to start without a `[gates]` section declaring all three of `basic`, `full`, `final`. |
| `push-policy` | no | Push behavior: `never` (default), `per-commit`, `per-3-commits`, `phase-close`, `completion-only` |
| `stop-requested` | no | Touch this file to signal the agent to stop after the current task |
| `policy-proposal` | no | Written by the *agent*, never read back as policy. The one sanctioned move when `command-policy` is the thing that's wrong — the agent records the rows it believes are correct plus a one-line why, then stops. Ships in the post-mortem bundle; you decide whether to apply it. |

Your commits are your durable memory. Ralph commits frequently during each loop so any involuntary kill is recoverable from the last commit.

### Handoff state

`.ralph/handoff.md` is a rolling state document the framing prompt injects at the start of every loop. It has two sections:

- **`## Last gate state`** — owned by the plugin. `gate-run.sh` writes a structured summary to `.ralph/gates/<label>-latest.summary` on every failed gate (parsed failure signatures + optional `coverage_gaps` block), and `stream-parser` rewrites this section on every gate-end. Do not edit it from the agent.
- **`## Working set`** — owned by the agent. Update this before yielding the turn — current task, files in flight, next planned step. The plugin emits a soft `Stop`-hook reminder when this section isn't refreshed during a loop, and stamps how long ago its content last changed — a rewrite through Bash counts the same as one through Write/Edit.

A skeleton is seeded automatically by `init_ralph_dir` on first run.

### Command policy

`.ralph/command-policy` is the single source of truth: gate tiers + transparent rewrites + denials + free-form routing + pipe protection. Five sections, scanned in order: `[gates]` → `[rewrite]` → `[deny]` → `[wrap]` → `[protect]`.

```
[gates]
# REQUIRED — the three tier-gate commands. Loop refuses to start if any are missing.
# tier  | command
basic | pnpm basic-check
full  | pnpm all-check
final | pnpm all-check

[rewrite]
# regex | replacement | reason  (backrefs \1, \2, … supported in replacement;
# fields split on a `|` with whitespace on both sides, so `(a|b)` alternation works)
^pnpm -w run (.+)$ | pnpm \1 | this repo's package.json has no -w workspace flag
^pnpm nx (.+)$     | pnpm \1 | pnpm nx bypasses [wrap] enforcement; use root pnpm scripts

[deny]
# command-prefix | reason
pnpm test-e2e | containerized E2E is too expensive — use pnpm test-e2e:local

[wrap]
# command-prefix | label   label ∈ basic | full | final | unit | integration | e2e | lint | format
pnpm test-unit       | unit
pnpm test-integration| integration
pnpm test-e2e:local  | e2e
pnpm lint            | lint

[protect]
# bare OK, pipe/redirect denied
pnpm format:write
```

Section semantics:

- **`[gates]`** — the project's three tier-gate commands, exactly one per tier. The framing prompt's `## Gate Selection` block, the completion guard `_complete_allowed`, and the tier-command label-lock all read this. No defaults — every project must declare its own. These pins are frozen for the run, so **never pin a tier to a command the run itself is scoped to change** (e.g. a task that rewrites `./scripts/gate.sh` to take a tier argument): author the post-change command up front, or split the work so the rewrite lands and the policy is re-authored before the rest runs. An agent that hits a stale pin cannot fix it — `command-policy` is loop-managed — so it records `.ralph/policy-proposal` and stops.
- **`[rewrite]`** — regex match; transparently rewrites the agent's command via the hook's `updatedInput` mechanism (no block, no retry puzzle). Use for incorrect command shapes the agent reaches for. Each command in a chain is matched on its own, and the first matching row wins; its output meets `[deny]` and `[wrap]` but no further rewrite. A regex may use `(a|b)` alternation as long as it keeps no whitespace around the `|` — whitespace on both sides is what separates the fields. A compact row with no such separator (`^x$|y|why`) splits on bare `|`.
- **`[deny]`** — literal prefix match; blocks outright with `permissionDecision: deny`. Use for commands the agent should never run (containerized E2E, destructive ops).
- **`[wrap]`** — free-form routing table for commands NOT in `[gates]`. Listed command is **transparently auto-rewritten** to its `gate-run.sh <label> <cmd>` form via `updatedInput`, so the loop captures tracking artifacts (latest.log / .exit / .cmd / .summary) without the agent having to remember the wrapper. The label drives the artifact namespace and timeout bucket. Missing/unrecognized label → row skipped. The matcher strips env-var prefixes AND normalizes `pnpm run X` / `pnpm exec X` to `pnpm X` before matching, but an env prefix on a match is denied rather than dropped: put the setting in a flag or in the script. Compound chains (`pnpm format:write && pnpm test-coverage`) split — every segment that matches is wrapped in place and the others run as written.
- **`[protect]`** — bare invocation OK; only pipe / redirect of the command is denied. Use for commands you want to allow bare but not let the agent dump into a sidecar log.

Activity-log feedback: 🔀 `GUARD REWRITE` is logged when `[rewrite]` or `[wrap]` fires; ⛔ `GUARD DENY` when `[deny]` or a state-tampering check fires. The template at [`shared-references/templates/command-policy.md`](shared-references/templates/command-policy.md) is a starting point for a new project's `command-policy`.

### Guard hook

When installed as a Claude Code plugin, Ralph registers a `PreToolUse` hook (`ralph-guard.sh`) that intercepts Bash and Write/Edit tool calls to enforce discipline:

- **Transparent rewrites** — `[rewrite]` regex transforms and `[wrap]` auto-routing through `gate-run.sh` happen via `updatedInput` (no block, no agent retry). Logged to `activity.log` as 🔀 `GUARD REWRITE`.
- **Hard denies** — state tampering (an `rm` or `find -delete` of `.ralph/`), direct test-tool invocations (`vitest`/`jest`/`cypress`/`tsc --noEmit` and their `pnpm`/`npx`/`yarn` and `node_modules/.bin` variants), `[deny]` rules — each judged per chained command. Logged as ⛔ `GUARD DENY`. The reason reaches the agent prefixed `[ralph-guard]`, and `errors.log` records it as `GUARD DENY` — the command never ran, so never as `SHELL FAIL`.
- **Cross-run kills** — several runs share one machine, so a `pkill` must name a path under this worktree (`pkill -f "<worktree>/dist/main.js"`; `$PWD`, `$(pwd)`, `$HOME` and variables assigned in the same command are resolved) or be confined by `-P <ppid>` (not `-P 1`), `-F <pidfile>`, `-g` or `-s`. A relative path, a bare name, the worktree alone (it matches this run's own driver) or a sibling worktree that shares its prefix is refused. An option after the pattern is refused for `pkill` and `pgrep`: BSD/macOS reads `pkill -f x -n` as two patterns, and the `-n` one matches every command line containing `-n`. `killall` is always refused, and a `pgrep` whose pids the same command kills meets the `pkill` rule. A mention inside an argument (`grep "pkill …"`) is not judged; a `bash -c` script is.
- **Gate-without-change detection** — blocks re-running the command a gate label last ran when no file has changed since its verdict, whether through Write/Edit or any other edit to the working tree. Other commands under that label still run.
- **Tranche-close proof** — ticking a `[risky] Close tranche` task in a `linear-plan` run plan is refused while a criterion of the tickets it closes names no test (`| proof:`), or names a test file that does not exist. The refusal names the ticket and criterion. It holds however small the Write, Edit or MultiEdit is. A tick made through Bash (`sed -i`, a script) is not intercepted, but the completion guard judges every ticked close again and refuses `ALL_TASKS_DONE` while one leaves a criterion without its test. The map is read from the launch snapshot (`.ralph/effective-prompt.md`), so correcting a `| proof:` entry counts only after a relaunch; a plan with no `| proof:` entries is not judged. The check is `shared-scripts/proof-check.sh <plan> <task-id>`.
- **State-file protection** — prevents the agent from tampering with `.ralph/gates/`, `.ralph/activity.log`, and other loop-owned state.

A `Stop` hook (`handoff-check.sh`) emits a soft reminder (`systemMessage` payload) when the `## Working set` section of `handoff.md` wasn't updated during the loop. Advisory only — does not block the agent from yielding.

### Rotation signals

The stream parser emits signals that the main loop uses to decide when to rotate (kill the agent and respawn with fresh context):

| Signal | Trigger | Effect |
|---|---|---|
| `ROTATE` | Context ≥ `ROTATE_THRESHOLD` (API-reported on Claude) | Hard rotation — agent killed mid-task |
| `WARN` | Context ≥ `WARN_THRESHOLD` (50K below rotate on a 1M-window model, i.e. Opus or any `[1m]` model — 400K of the default 450K; 87.5% of rotate elsewhere) | Touches `.ralph/context-warning-active`; agent is supposed to yield at next post-commit check |
| `TURN_END` | 5 consecutive gate failures (configurable via `RALPH_GATE_FAIL_STREAK_THRESHOLD`) | Rotation; next loop reads the freshly-written handoff block |
| `GUTTER` | Stuck pattern (repeated failures, file thrashing) or agent self-signal `<ralph>GUTTER</ralph>` | Rotation with diagnostic post-mortem |
| `COMPLETE` | Agent emits `<promise>ALL_TASKS_DONE</promise>` | Loop exits successfully; chains `--evaluate` if set |
| `DEFER` | Rate limit or transient API error | Backoff and retry (does not increment respawn count) |
| `RECOVER` | A new commit in the workspace, however it was made | Clears a latched `GUTTER` and the repeated-failure and file-thrash counters |
| `HEARTBEAT` | Any tool activity | Resets the main loop's read-timeout and idle watchdog — internal, not user-visible |
| `PING` | Every 60s while the parser lives | Resets the read-timeout only — internal, not user-visible |

Loop-end activity-log labels: 🤝 `GRACEFUL YIELD` (agent honored a breadcrumb and wrote handoff), 🔄 `ROTATE` (context cliff), 🛑 `TURN_END` (gate-fail streak), 🛌 `NATURAL END` (agent bailed politely without yielding; `bail #N` counts only these). The eval loop ends its turn after each unit of work by design, so there only a natural end that moved nothing carries a `bail #N`.

A loop torn down from outside logs ⚡ `LOOP N caught SIG…`; a driver that dies mid-loop gets 💀 `DRIVER GONE` from the loop it left behind, since it can log no END itself. 🧹 `STRAY AGENT SWEEP` names whether the agent it killed was a prior loop's or this loop's, and its parent pid. It finds that agent by the pid the agent wrote to `.ralph/.agent.pid` as it started.

The loop's prompt never goes on the agent's command line, so a `ps`/`pkill -f` cleanup that matches repo paths cannot hit the agent. It is written to `.ralph/.loop-prompt.md`: `claude` reads that file on stdin, and `cursor-agent`, which takes a prompt only as an argument, is told to read it.

## Spec Kit mode

If you use [Spec Kit](https://github.com/github/spec-kit), pick `--spec` and Ralph will:

1. Find the most-recent `specs/*` dir by mtime (or the one you name).
2. **Generate a loop-adapted prompt** from your project's `speckit-implement` skill (`.claude/skills/speckit-implement/SKILL.md`, with hash-based caching) — keeps the loop in sync with your version of Spec Kit. Falls back to the built-in template if the skill doesn't exist.
3. Substitute `{{SPEC_DIR}}`, `{{CONSTITUTION_PATH}}`, `{{TASK_FILE}}`, `{{PLAN_FILE}}`, `{{SPEC_FILE}}`, `{{BASIC_CHECK_COMMAND}}` / `{{FULL_CHECK_COMMAND}}` / `{{FINAL_CHECK_COMMAND}}` (from `[gates]`), and the recent activity-log tail into the prompt.
4. Enforce one-task-per-commit, gate-discipline, and the `<promise>ALL_TASKS_DONE</promise>` completion sigil (verified against the real checkbox state — no hallucinated promises).

Gate commands come from `[gates]` in `.ralph/command-policy` — every project sets its own. There are no defaults.

For prompt-generation internals, see [docs/development.md → Prompt generation deep details](docs/development.md#prompt-generation-deep-details).

## Acceptance evaluation loop

When the main Ralph loop exits `COMPLETE`, all it has confirmed is that the agent checked every `[ ]` and the final gate was green. That's a self-assessment. The **acceptance evaluation loop** is a second Ralph loop that runs after the first one, with an independent verifier-vs-rework orchestrator pattern, to catch what the main loop missed.

```
# Standalone
ralph-evaluate --prompt          # against PROMPT.md
ralph-evaluate --spec            # against newest spec dir
ralph-evaluate --prompt --fresh  # wipe prior report

# Chain after a main loop
ralph --cli claude --spec --evaluate --eval-loops 10
```

For mode mechanics, artifacts, and limitations, see [docs/development.md → Acceptance evaluation loop](docs/development.md#acceptance-evaluation-loop--internals).

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `RALPH_GATE_TIMEOUT` | — | Blanket gate-timeout override (seconds). Wins over the per-tier vars below. |
| `RALPH_BASIC_GATE_TIMEOUT` | `1200` | Timeout for tier label `basic` (and all kind labels: `unit | integration | e2e | lint | format`) |
| `RALPH_FULL_GATE_TIMEOUT` | `1200` | Timeout for tier label `full` |
| `RALPH_FINAL_GATE_TIMEOUT` | `1200` | Timeout for tier label `final` |
| `RALPH_GATE_KILL_GRACE` | `10` | Seconds between SIGTERM and SIGKILL on timeout |
| `RALPH_GATE_KEEP` | `5` | Number of timestamped gate logs to retain per label |
| `RALPH_GATE_LOCK_WAIT` | `60` | Seconds to wait for a gate lock before giving up. PID-aware steal kicks in immediately when the holder is dead. |
| `RALPH_GATE_STALE_LOCK_SEC` | `2700` | Time-based fallback: steal locks older than this (45 min) when no PID file exists (pre-0.12.5 leftover locks). |
| `RALPH_GATE_FAIL_STREAK_THRESHOLD` | `5` | Consecutive gate failures before TURN_END |
| `RALPH_COMPLETE_BLOCK_THRESHOLD` | `2` | Consecutive COMPLETE-BLOCKED loops with the same reason before failing loud (unsatisfiable completion bar) |
| `RALPH_MAX_LOOPS` | `10` | Safety cap on agent respawns |
| `RALPH_EVAL_MAX_LOOPS` | `10` | Safety cap on eval loop iterations |
| `RALPH_EVAL_FRAMING_TEMPLATE` | — | Custom eval-loop framing template (absolute or workspace-relative path). Rendered with `{{GROUND_TRUTH_PATH}}` / `{{REPORT_PATH}}`. Lets a project point the eval loop at its own orchestrator skill. |
| `RALPH_EVAL_REPORT_TEMPLATE` | — | Custom acceptance-report seed template (absolute or workspace-relative path). Rendered with `{{GROUND_TRUTH_PATH}}`. Must keep the loop's checkbox-completion contract (`- [ ]` lines drive completion). |
| `RALPH_MODEL` | per-CLI (`opus` for Claude, `composer-2` for Cursor) | Work-loop model id. Same as `-m/--model`. The Claude default is the **versionless** `opus` alias, so the loop always resolves to the current Opus, which has a 1M window natively. A non-Opus model gets the standard 200K budget unless it carries the `[1m]` context tier (e.g. `sonnet[1m]`). |
| `ROTATE_THRESHOLD` | `450000` on a 1M-window model (Opus, or any `[1m]` model), `170000` otherwise (Claude); `150000` for cursor-agent | Hard cap — the loop force-kills the agent and rotates context. Measured on the context the API reports (Claude) or a byte estimate (cursor-agent). The 1M window is a ceiling, not a target; stopping at 450K keeps recall sharp and leaves the rest unspent. An operator-set value wins in every launcher; it must be an integer below the model's window. |
| `WARN_THRESHOLD` | `ROTATE_THRESHOLD − 50000` on a 1M-window model (`400000` by default), else `ROTATE_THRESHOLD × 7/8` | Rotation *requested* — the loop touches `.ralph/context-warning-active` and the agent yields at its next post-commit check. Derived from the rotate threshold in effect, so raising `ROTATE_THRESHOLD` alone moves it too; on 1M models that keeps a flat 50K landing zone before the hard cap. An operator-set value must sit below `ROTATE_THRESHOLD`. |
| `RALPH_EFFORT` | `xhigh` (Claude only) | Reasoning effort for the main work loop: `low\|medium\|high\|xhigh\|max`. Ignored for cursor-agent (no effort knob). The loop-prompt generator always runs at `medium` and is unaffected. |
| `RALPH_SKIP_GUARDRAILS` | — | Set to `1` to omit the guardrails preamble |
| `RALPH_SKIP_GENERATION` | — | Set to `1` to skip speckit prompt generation |

## Pointers

- **[`docs/gate-run.md`](docs/gate-run.md)** — full reference for the gate-runner wrapper (label enum, env vars, failure-pattern regex, agent protocol).
- **[`docs/skills.md`](docs/skills.md)** — operator reference for the specialist skills.
- **[`docs/development.md`](docs/development.md)** — internals for working on the plugin: tests, lint, watchdogs, signals, project layout.
- **[Geoffrey Huntley's Ralph technique](https://ghuntley.com)** — original concept.

## Credits

- [@agrimsingh](https://github.com/agrimsingh) for [`ralph-wiggum-cursor`](https://github.com/agrimsingh/ralph-wiggum-cursor) — the proven cursor-agent implementation this plugin ports (MIT).
- [Geoffrey Huntley](https://ghuntley.com) for the original Ralph technique.

## License

MIT. See `LICENSE`.
