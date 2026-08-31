# v1 — 2026-08-31

`ticket` v1: a config-driven DAG runner that walks a Jira ticket from evaluation to a merged PR. Steps and reviews are declared in YAML; the CLI verb set does not grow when they do.

This page is the record of what was designed, what was built, and which
alternatives were closed off. It replaces the spec and plan documents, which were
working artefacts and are not kept in the repo.

- Branch: `worktree-ticket-v1` (24 commits off `main`)
- Shipped: 13 modules in `src/ticket/`, ~2,300 lines of engine, ~2,400 lines of tests
- Verification: `uv run pytest` → **222 passed**, fully offline

---

## 1. What shaped every decision

Two goals, stated up front and used to settle every trade-off below.

1. **Save Claude tokens.** A deterministic script is preferred over a model call
   anywhere a script can decide. Models are used only where judgement is
   genuinely required, and the cheapest adequate model is used when they are.
2. **Structure as configuration, not code.** Adding a step or a review is a YAML
   edit. The CLI verb set does not grow when the config does.

---

## 2. The model

**A ticket is the unit of work**, keyed by Jira key (`^[A-Z][A-Z0-9]*-[0-9]+$`).
A ticket owns one or more PRs. Steps belong to the ticket; reviews and findings
belong to a PR, because a finding is about a diff. A finding is one actionable
item, sourced from any review, any PR comment, or a local review session.

### Three step kinds, and only three

| Kind | Declared by | Behaviour |
| --- | --- | --- |
| script | `run: <path>` | Run the script. Non-zero exit fails the step. |
| gate | `gate: true` | Park. Advances only on `ticket release <step> <KEY>`. |
| handoff | `model:` + `prompt:` | Run a Claude session with that prompt and model. |

Everything else is a shell script or a prompt the config points at. Adding a step
of any kind requires no engine change.

### `next` is derived, never stored

State records what has *happened* — step outcomes, dispatched reviews, collected
reviews, finding statuses. What to do next is recomputed on every call by
`resolve.py`, a pure function of stored state. There is no cursor to keep in
sync, and skipping is a flag the resolver honours rather than a state transition.

Resolution order, first match wins:

1. A dispatched review whose result has not been collected → `collect`
2. An open finding on the active PR → `fix`
3. The first step whose `needs` are satisfied and which is neither done nor skipped → `run`
4. An undispatched, unskipped review whose predecessors are done, in `order` → `review`
5. Nothing → the ticket is at rest; print why

Rules 1, 2 and 4 apply only once a PR is registered on the ticket, so the pre-PR walk is a plain step sequence.

**This order changed during the build.** The spec originally put reviews ahead of steps. That meant a step declared *after* `draft-pr` — `describe` is the obvious one — could not run until every review had been collected and every finding closed, which is not what the config says. Steps were moved ahead of reviews. Collect and fix stay first, because both concern the diff already on the PR.

---

## 3. Configuration

Config is central and serves every repo. Per-repo differences are overrides under `repos:`, not separate files.

- Config file: `$TICKET_CONFIG`, else `~/.ticket/config.yml`
- Store: the `store:` key, else **the directory the config file was found in**. `$TICKET_STORE` overrides both. So `$TICKET_CONFIG=/opt/team/config.yml` moves the state along with the config instead of stranding it in `~/.ticket`.
- Every path in the config — `store:`, `worktrees.root:`, `repos.<repo>.path:`, `prompt:`, `run:` — expands `~` and resolves relative values **against the config file's directory, never the current working directory**. One rule for every path in the file.
- No XDG base directories. `$TICKET_CONFIG` and `$TICKET_STORE` are the two knobs.

### Shape as shipped

```yaml
store: ~/.ticket

models:                                   # aliases: a new release is one edit
  opus: claude-opus-5
  sonnet: claude-sonnet-5
  haiku: claude-haiku-4-5-20251001

defaults:
  model: opus

sync: true                                # fetch + fast-forward before any
                                          # command that reads a checkout

worktrees:
  enabled: true                           # false: work in the clone on a branch
  root: ~/worktrees
  branch: "{key}"                         # {key} {repo} {owner} {name}

steps:
  - id: evaluate
    model: opus
    prompt: prompts/evaluate.md
  - id: spec
    model: opus
    prompt: prompts/spec.md
    needs: [evaluate]
  - id: review-spec
    gate: true
    needs: [spec]
  - id: plan
    model: opus
    prompt: prompts/plan.md
    needs: [review-spec]
  - id: review-plan
    gate: true
    needs: [plan]
  - id: worktree
    run: scripts/worktree.sh
    needs: [review-plan]
  - id: implement
    model: opus
    prompt: prompts/implement.md
    needs: [worktree]
    args: [--permission-mode, acceptEdits]   # extra claude argv: agent mode
  - id: draft-pr
    run: scripts/draft-pr.sh
    needs: [implement]
  - id: describe
    model: haiku
    prompt: prompts/describe.md
    needs: [draft-pr]

fix:                                      # the local session a `hard` fix runs
  model: opus                             # defaults to defaults.model
  args: [--permission-mode, acceptEdits]  # agent mode: it has to write files

reviews:                                  # only the AI reviews *we* dispatch
  - id: docs-tests
    order: 1
    dispatch: bot
    prompt: prompts/reviews/docs-tests.md
  - id: architecture
    order: 2
    dispatch: local
    model: opus
    prompt: prompts/reviews/architecture.md
  - id: security
    order: 3
    dispatch: local
    model: opus
    prompt: prompts/reviews/security.md

repos:
  acme/api:
    path: ~/code/api
    reviews: [docs-tests]                 # replaces the list
  acme/infra:
    path: ~/code/infra
    steps:
      skip: [describe]                    # subtracts from it
```

### Schema notes

- **Every review carries a `prompt`, both transports.** `dispatch: bot` posts a PR comment beginning `/review <id>` with the prompt inside a `<details>` block; `dispatch: local` runs a Claude session with the same prompt. Moving a review between transports is a one-word edit.
- **`reviews:` lists only reviews we dispatch.** Required repo bots, other required agent reviews, and humans are never listed. They are not `unknown` and not an error — they are other sources of findings.
- **Repo overrides are shallow.** `reviews:` replaces, `steps.skip:` subtracts. No deep merge. A `steps.skip:` that strands a dependent is rejected at load, because the step is *removed* rather than marked satisfied and the row would otherwise go silently to rest. (`ticket skip` is the other thing: it marks a step satisfied for one ticket.)
- **Overrides are validated eagerly.** Every `repos:` entry is checked at config-load time, not lazily when a run first touches that repo. A bad override for a repo nobody is currently touching would otherwise surface days later.
- **`args:`** is appended to the `claude` argv. Agent mode lives here. Prompts themselves go on stdin, never argv.
- **`fix:` configures the local session a `hard` finding gets.** Not a step — a fix is not in the DAG — but it is a handoff that edits code, so it takes the same `model:` and `args:`. `model:` defaults to `defaults.model` and is validated against `models:` at load. Without agent mode in `args:` the session can read but not write, so `git commit` finds nothing to commit and every hard fix reports "the session changed nothing" — a misconfiguration wearing the costume of a considered outcome.

### Steps run in the ticket's checkout

Whatever `worktree.sh` announced with `ticket-worktree:`, else `repos.<repo>.path`, else the config directory. `worktrees.enabled` decides whether that is a worktree of its own or the clone on a branch; the engine only ever learns the path, so the choice lives in the script and the config.

The script reads its environment:

```
TICKET_KEY  TICKET_REPO  TICKET_REPO_PATH  TICKET_STORE  TICKET_PR
TICKET_BRANCH  TICKET_USE_WORKTREES  TICKET_WORKTREE_ROOT  TICKET_WORKTREE
```

---

## 4. Reviews, findings, fixes

### Dispatch

`ticket review <KEY> [id]` fires one review — with no id, the next undispatched, unskipped review in `order`. Dispatch is recorded against the PR with the head sha at the time of firing.

### Collection

`ticket collect <KEY>` fetches PR reviews and comments via `gh api` and ingests anything not already seen. Dedupe is on the GitHub review/comment id, so collection is idempotent. It is deliberately its own verb rather than a `--wait` flag on `review`, because reviews that arrive without us dispatching them — humans, bots, other required agents — must also be collectable.

### Parsing: script first, Haiku on shape mismatch

The AI reviews we trigger emit a known format: one `<details>` block per severity keyed by the emoji in `<summary>` (🔴 blocking, 🟡 maintenance, 🔵 architecture), findings as top-level `*` bullets, `None.` for an empty block, and a closing `**Verdict:**` line.

A script parses it, and treats the parse as successful **only if** the body has at least one recognised `<details>`/`<summary>` pair *and* a `**Verdict:**` line. Anything else — a human comment, another bot, format drift — falls back to Haiku, which splits the body into findings with severity and file. Cost is zero on the common path and small on the uncommon one.

Fallbacks are never silent: each finding records `parsed_by: haiku`, so drift is visible in the store.

### Severity and effort are different questions

This is the one thing the design got wrong first and corrected.

**Severity** (🔴/🟡/🔵) says *how important* a finding is. **Effort** (`easy`/`hard`) says *who can fix it* — `easy` means the gh Claude bot can do it from an `/edit` comment, `hard` means it needs a local Claude session.

The first draft derived effort from severity. That is a guess: a 🔴 can be a one-line fix and a 🔵 can be a rewrite. Worse, sending a hard finding to `/edit` fails *quietly* — it produces a minimal diff that misses the point.

So effort is a property of the finding, not of the call, and **no code anywhere maps severity onto it, not even as a fallback**. Haiku judges it at ingestion, uniformly across every source including the ones we do not author. A finding Haiku cannot judge is stored with `effort: null`, shown as `-`, left for last by the resolver, and refused by `fix` until `ticket effort <KEY> <id> hard` sets one by hand.

The field was called `class` in early drafts. Renamed: `class` reads as an OOP class and shadows the Python keyword; `effort` says what the field measures.

### Ordering constraint on fixes
Easy findings go out one at a time, each waiting on the PR head sha to move, because the bot runs one action per PR and silently drops a second dispatch. Remote work runs before local work, so a local commit never lands on a head the bot then moves past.

`ticket fix <KEY>` works the single next finding; `ticket fix <KEY> --all` works the whole queue and is what actually enforces the waiting. Waiting is gated on effort: a hard fix commits **locally** and nothing pushes, so the remote head never moves and a wait on it would poll until it gave up. A finding with no effort is skipped by `--all` and reported, since `fix` refuses to guess one.

### Resolution: one commit per finding

Every fix commit carries a trailer:

```
Finding: f07
```

Resolution is a `git log` scan for trailers — deterministic, zero tokens, and it works for the bot's commits too, provided the `/edit` comment tells the bot to include the trailer. A finding can also be closed without a commit via `ticket decide <KEY> <id> "<reason>"`, recording `wontfix`. Nothing else infers resolution.

### Everything fetches

`git fetch --prune`, plus a fast-forward where one is possible, runs before every command that reads a checkout: steps, local reviews, collection, trailer scanning, `refresh`. The bot commits **on the remote**, so without this a trailer scan never closes a finding. It never rebases, never merges non-fast-forward, and never touches uncommitted work — it reports what it could not do and carries on. `--no-sync` opts out.

---

## 5. Store

Plain JSON, one file per concern, under the configured store path. Atomic writes (temp file plus rename) and a per-ticket advisory lock held around write verbs. Single-user, single-machine; this is enough.

```
~/.ticket/
  config.yml
  tickets/ABC-123.json
  prs/acme-api-pr115.json
  findings/acme-api-pr115.json
  logs/ABC-123/<step>-<timestamp>.log
```

**`tickets/<KEY>.json`** — key, repo, summary, `prs`, per-step status (`done` / `failed` / `skipped` / `released`; absent means not yet run), `tracked`.

**`prs/<owner>-<repo>-pr<n>.json`** — the `pr` marker is load-bearing: without it `acme/api-115#7` and `acme/api#1157` both flatten to `acme-api-1157`. Head sha, `dispatched` entries (review, time, head, transport) and `collected` entries (source id, review, findings). A review we did not dispatch is recorded with `review: null` plus an `author`. It is tracked fully; it is simply not in the config.

**`findings/<owner>-<repo>-pr<n>.json`** — `next_id` plus the findings themselves: short sequential per-PR ids (`f01`, `f02`, …), stable once assigned, human-typable, never reused. Each records severity, effort, file, summary, body, source, `parsed_by`, and status (`open` / `resolved` with `commit` / `wontfix` with `reason`).

---

## 6. Command surface

Fixed verbs. The verb set does not grow when the config does — adding a step to YAML changes what `next` does and what `run` accepts, and adds nothing to the CLI.

Three dispatch rules:

- **Verb first**, matching `gh pr close 115` and `kubectl delete pod foo`. Buys tab completion of verbs before a key is typed, and per-verb help.
- **Dispatch on shape, not a reserved list.** Jira keys match `^[A-Z][A-Z0-9]*-[0-9]+$` and verbs are lowercase, so a key and a verb can never collide and no word needs reserving. Jira enforces the shape upstream, so this cannot drift into a local convention.
- **Reads default to the whole queue; writes demand a target.** As with `git status` versus `git add`.

```bash
ticket                            # the queue
ticket ABC-123                    # one row: steps, next action, findings
ticket track ABC-123 --repo acme/api
ticket refresh                    # fetch, fast-forward, re-read every row
ticket next ABC-123               # run whatever the resolver says is next
ticket run spec ABC-123           # run or re-run a named step
ticket skip describe ABC-123      # walk past a step (or a review)
ticket release review-spec ABC-123
ticket review ABC-123             # dispatch the next review
ticket collect ABC-123            # ingest reviews and comments not yet seen
ticket findings ABC-123
ticket reviews ABC-123            # every review on the PR, ours and theirs
ticket fix ABC-123                # work the next finding, routed by effort
ticket fix ABC-123 --all          # work the whole queue, waiting between each
ticket open ABC-123               # the PR in a browser
ticket effort ABC-123 f02 hard    # override how a finding gets fixed
ticket decide ABC-123 f03 "covered by ABC-140"
ticket reset ABC-123 implement    # re-run a step and everything below it
ticket --no-sync collect ABC-123  # skip the fetch, for working offline
```

Flags: `--pr <n>` (review, collect, findings, fix, decide, effort, reviews),
`--dry-run` (every write path, including PR comments — and a dry run never spends
a model call either), `--json` (queue, show, findings, reviews), `--force`
(reset), `--wait` (fix, wait for the bot's commit — easy findings only),
`--all` (fix, work the whole queue in order).

### Rejected CLI shapes

- **Verbs generated from step ids** (`ticket spec ABC-1`). Reads nicely, but the verb set shifts with the config, help text has to be generated, and step ids eventually collide with real verbs. `run`/`skip` makes step ids data rather than API. If the terseness is ever missed it can be added as pure sugar — after fixed-verb lookup fails, try resolving the word as a step id — with verbs winning ties.
- **Two nouns** (`ticket ...` and `finding ...`). Cleaner separation, two entrypoints to keep in sync. Not worth it at this size.

---

## 7. Implementation

**Python 3.11+, stdlib plus PyYAML, packaged with `pyproject.toml` and run through `uv`.** No system Python pollution, no venv to manage.

Rationale over Go: every step shells out to `gh`, `git`, or `claude`, so neither language has an execution edge — the choice comes down to edit speed. The engine's real work is JSON/YAML munging and prose parsing, where Python is markedly less code, and the findings schema will churn. Go's static-binary advantage does not apply to a solo tool on one machine. Go becomes right if this grows a daemon or a scheduler, and porting stays cheap because the step scripts are bash and the store is plain JSON — only the engine would move.

| Module | Job | Lines |
| --- | --- | --- |
| `config.py` | Load and validate config, resolve repo overrides and model aliases | 344 |
| `store.py` | Ticket/PR/findings JSON, atomic writes, locking | 151 |
| `resolve.py` | Stored state → next action. Pure function. | 178 |
| `gh.py` | `gh`/`git` wrappers: retry, `split_ref`, `sync` | 144 |
| `effort.py` | Haiku's easy/hard estimate at ingestion | 80 |
| `steps.py` | Execute a step by kind: script, gate, handoff | 178 |
| `reviews.py` | Dispatch a review over either transport | 110 |
| `collect.py` | Fetch from `gh`, dedupe, hand bodies to the parser | 138 |
| `parse.py` | Review body → findings; script path plus Haiku fallback | 157 |
| `fix.py` | Route by effort, enforce ordering, verify the trailer landed | 252 |
| `cli.py` | Argument parsing and output formatting only. No logic. | 753 |
| `errors.py` | `TicketError` hierarchy | 21 |

`gh.py` and `effort.py` are additions to the spec's module table. `gh.py` exists so retry-three-times-with-backoff lives in one place instead of being repeated in `reviews.py`, `collect.py`, and `fix.py`. `effort.py` exists because moving the effort estimate off the parse path gave parsing and estimating different failure modes and different cost profiles.

`resolve.py` being a pure function of stored state is the load-bearing choice: it makes the trickiest behaviour in the system testable with fixtures and no network, no git, and no model.

### Error handling

A failed step records `status: failed` with the exit code and a log path, and does not advance; `ticket <KEY>` shows the failure and `ticket run` retries. `gh` and network failures retry three times with backoff, then report — they never mark a step done. A Haiku fallback that itself fails leaves the source uncollected so it can be retried. Malformed YAML, an unknown `fix.model`, and a `gh pr view` that comes back without a `headRefOid` are all reported as errors rather than tracebacks; `ticket reset` in a non-tty declines instead of raising `EOFError`.

### Testing

**236 tests, entirely offline.** Everything that shells out is tested against fake `gh`/`git`/`claude` binaries on `PATH`, driven by a JSON script file; the fake `claude` logs stdin so tests can assert prompts went there rather than into argv. `resolve.py` carries the heaviest coverage — one fixture per state the resolver can be in, no I/O. `parse.py` gets fixture bodies including a well-formed review, a human comment, a foreign bot's review, and a body with a valid `<details>` pair but no `**Verdict:**` line, asserting both the script path and the fallback trigger.

CI runs `ruff check .` and `ruff format --check .` pinned to ruff 0.16.5, with an explicit `[tool.ruff]` rule selection in `pyproject.toml` so a ruff release cannot silently widen or narrow the gate.

---

## 8. Build order, as executed

Thirteen tasks, one commit or two each, in dependency order:

1. Project scaffold and config loading
2. The store
3. The resolver
4. The offline harness and the `gh`/`git` wrapper
5. Executing steps
6. CLI core — queue, row, and the walk
7. Dispatching reviews
8. Parsing a review into findings
9. Estimating a finding's effort
10. Collecting reviews and comments
11. Fixing findings
12. The rest of the command surface
13. Templates and documentation

Followed by a whole-branch review and one consolidated fix wave before merge.

### What that final review caught

Worth recording, because most of it is the kind of thing tests do not catch on their own:

1. `--json` parsed *before* the verb was clobbered by the subparser's own `json=False` default. Fixed with `argparse.SUPPRESS`, mirroring `--no-sync`. (argparse applies each parser's defaults into the shared namespace, so `ticket --json show ABC-1` silently lost the flag.)
2. `TICKET_NO_SYNC` leaked into `os.environ` permanently; threaded as an explicit parameter through `Context.load()` instead.
3. `ticket track` now validates the key against `KEY_RE` before any store write.
4. `collect.py` carried a duplicate `_uncollected`; collapsed onto `resolve.py`'s.
5. Dedupe now runs against **open** findings only, so a re-raised finding that was previously resolved or wontfix reopens instead of vanishing.
6. Config load now refuses a `dispatch: local` review with no resolvable model, mirroring the handoff check.
7. An and/or bug in `gh.sync` let a non-checkout directory fall through to a real `git fetch`.
8. `cmd_fix` read a possibly-missing PR document's head outside the `--wait` branch.
9. `cmd_open` used a manual split instead of `gh.split_ref`.
10. Dead `since=` parameter removed from `scan_trailers`.

### What the branch review caught after that

A second review pass, run against the branch once CI existed:

1. **The branch failed its own CI.** 29 ruff errors and 22 files needing reformatting, all cosmetic — but the lint job was new and nothing had been run against it. Fixed, and `[tool.ruff]` pinned so the gate stops moving.
2. **A hard fix could not write files.** The fix session was the one `claude` invocation with no `args` plumbing, so it never got agent mode. Fixed with the `fix:` config block (decision #28).
3. **`--wait` was a no-op in the common case.** It baselined on the *stored* head, which is `None` for a PR we only ever collected from and stale after an earlier fix — either way the wait returned on its first poll. Now baselines on `gh.pr_head`. The write-back afterwards also assumed the PR document existed; it now goes through `ensure_pr`.
4. **The ordering constraint was never enforced.** `cmd_fix` looped over a list that always held exactly one element. Fixed with `--all` (decision #29).
5. **Skipping a dispatched review wedged the resolver.** `_uncollected` honoured `dispatched` but not `skipped`, so `next` returned `collect <id>` forever with no way out but hand-editing the store.
6. **A dry run reported the step as done.** `run_step` returned `StepResult("done")`, so `ticket run <step> --dry-run` printed "evaluate done" on the one path that executes nothing.
7. Smaller: malformed YAML raised a traceback; `reset` raised `EOFError` in a non-tty; `_tee` could raise `BrokenPipeError` on a child that exits early; `gh.pr_head` raised `KeyError` on an unexpected shape; `add_findings` set the id twice; the text row computed an open-finding count it never printed.

Two of these — 2 and 4 — were faithful implementations of what the plan said. The plan was wrong, in the specific way that a plan is wrong when it describes work the caller will do and then never gives the caller anything to do it with.

---

## 9. Decision log

Firm = settled, would need a real reason to reopen. Provisional = works, expected to be revisited.

| # | Decision | Chosen | Instead of | Why | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Build vs adopt | Build our own engine | Dagu (dagu.sh) | Unit mismatch — see §10 | firm |
| 2 | Unit of work | Ticket owns PRs | PR-only, or ticket-only | Steps belong to the ticket, findings to a diff | firm |
| 3 | Config scope | Steps and reviews as two YAML collections | Steps only, reviews hardcoded | Reviews are ordered and skippable in their own right | firm |
| 4 | Next action | Derived from state each call | Stored cursor | Skipping becomes a flag, not a transition; resolver stays a pure function | firm |
| 5 | Step kinds | Three: script, gate, handoff | Every node a shell command | Handoffs would otherwise re-script model + prompt + agent mode every time | firm |
| 6 | Review registry | List only reviews we dispatch | Also declare matchers for bots we never fire | A foreign bot is neither ours nor `unknown`; matching must not be strict to the YAML | firm |
| 7 | Findings source | Separate store, fed from any review, comment, or local session | Findings attached to a review type | Decouples findings from whether we triggered the source | firm |
| 8 | Review parsing | Script first, Haiku on shape mismatch | Always Haiku; or script-only | Zero tokens on the common path, still handles humans and format drift | firm |
| 9 | Resolution tracking | One commit per finding, `Finding: fNN` trailer | Model verifies each finding against the diff | `git log` scan, zero tokens, works for bot commits too | firm |
| 10 | CLI shape | Fixed verbs, config drives content | Verbs generated from step ids; two nouns | Verb set can't churn with config | firm |
| 11 | Store and config | Central store, central config, both overridable | State inside each repo | Queue view spans repos without scanning them | firm |
| 12 | Language | Python 3 + PyYAML via `uv` | Go | Edit speed on a churning JSON schema; no distribution requirement | firm |
| 13 | Model naming | Alias in config (`opus`) | Full model ID | New release is a one-line edit | firm |
| 14 | Finding class | Derived from severity, overridable | Explicit class from the review prompt; Haiku at ingestion | Placeholder only — blocked `fix.py` | superseded by #16 |
| 15 | `ticket auto` | Deferred | Build now | Unattended mis-routing wastes a bot round trip and muddies the PR | provisional |
| 16 | Finding effort | Haiku judges it at ingestion | Severity rule; explicit value from review prompt | Severity is importance, not effort, so it cannot imply `easy`/`hard` at all. Haiku is uniform across sources we don't author. Supersedes #14 | firm |
| 17 | Bot transport on this machine | `dispatch: bot` builds and posts the comment, nothing more; tested against a fake `gh` | Integrate against the real bot | The gh Claude bot is work-only and unavailable here; config and prompts ship as templates | firm |
| 18 | Findings Haiku can't judge | Store `effort: null`; `fix` refuses to route until `ticket effort` sets one | Fall back to a severity rule | A severity fallback would silently send an important-but-large finding to the bot | firm |
| 19 | Name of the routing field | `effort` | `class` | `class` reads as an OOP class and shadows the Python keyword | firm |
| 20 | Resolver order | collect, fix, **step**, review, rest | collect, fix, review, step | A step declared after `draft-pr` could not run until every review was collected and every finding closed | firm |
| 21 | Passing prompts to `claude` | On stdin | In argv | A review body pasted into a fix prompt can pass the 256 KB single-argument limit on macOS; `E2BIG` is an ugly way to find that out | firm |
| 22 | Keeping local and remote in sync | `git fetch --prune` plus a fast-forward before every command that reads a checkout; `--no-sync` opts out | A separate `sync` verb, or fetching only in `refresh` | Fetching is cheap and the bot commits on the remote, so a stale checkout means trailer scanning never closes a finding | firm |
| 23 | Worktrees | `worktrees.enabled`/`.root`/`.branch` in config; `worktree.sh` announces the path with `ticket-worktree:` | Always a worktree, or always the clone | Not every repo can take a worktree, and the engine should not care either way | firm |
| 24 | Default store location | `store:` defaults to the config file's own directory | A fixed `~/.ticket` constant | Otherwise `$TICKET_CONFIG` moves the config but leaves state behind. The documented default is unchanged | firm |
| 25 | Relative paths in config | Anchor to the config directory, via the same helper as `prompt:`/`run:` | Resolve against the cwd | `store: state` would otherwise name a different directory per invocation | firm |
| 26 | XDG base directories | Not supported; `$TICKET_CONFIG` and `$TICKET_STORE` are the knobs | Honour `$XDG_CONFIG_HOME`/`$XDG_STATE_HOME` | Single-user macOS tool; a third resolution path costs branches and tests for no user. Revisit if it ships to Linux | provisional |
| 27 | Repo override validation | Eager, at `load_config` time | Lazy, when a command scopes to that repo | A bad override for an untouched repo would pass silently and surface days later | firm |
| 28 | Configuring the hard-fix session | A top-level `fix:` block with its own `model:` and `args:` | Reuse the `implement` step's config; or hardcode agent mode in `fix.py` | A fix is not in the DAG, so it is not a step — but it is a handoff that writes files and needs agent mode. Keying it off a step id would put a step name back in the engine | firm |
| 29 | Batching fixes | `fix --all` walks the queue and waits between easy findings; a hard fix never waits | Keep `fix` single-finding and leave sequencing to the user | The bot silently drops a second dispatch, so hand-sequencing fails quietly. A hard fix commits locally and nothing pushes, so waiting on the remote head would poll until it gave up | firm |
| 30 | Lint gate | `[tool.ruff]` in `pyproject.toml`, rule selection pinned, ruff pinned to 0.16.5 in CI | Track ruff's defaults | Defaults move between releases; the branch was written against one set and linted against another | firm |
| 31 | Trust boundary on finding text | Documented in the README, not enforced in code | Sanitise finding bodies; validate the announced worktree path | Finding text comes from PR comments and reaches both the bot `/edit` instruction and a local session that then commits; a handoff's stdout can set the worktree the engine runs in. Private repos and a single user make this acceptable for now, but it is a real boundary and it should be stated rather than assumed | provisional |

---

## 10. Why Dagu was rejected

Dagu (dagu.sh, `dagucloud/dagu`) is a local-first workflow engine: a single Go binary, DAGs in YAML, file-based state with no database or broker, cron scheduling, retry policies, shell/Docker/SSH/HTTP/k8s executors, a web UI with dependency visualisation and run history, Prometheus metrics, an MCP server, and human approval gates. GPL-3.0. It is a genuinely good tool and was taken seriously.

**The structural reason: its unit is a run, ours is a ticket.** A Dagu run is one execution of a DAG, start to finish. Our unit is a long-lived row keyed on a Jira key that sits at a stage for days, resumes where it left off, and can be reset to an earlier stage with everything below it cleared. Dagu has no model for "this ticket is at stage 7, resume it." Expressing that on top of Dagu means keeping our own state store anyway — at which point Dagu provides scheduling and a UI we did not ask for.

**The review cycle is not a DAG.** It loops an unbounded number of times, driven by external events arriving on their own schedule, with a findings store and per-finding routing. Dagu's edges are static and known before the run starts. Ours are not.

**The command surface is the product.** The value is `ticket <verb> <KEY>` with shape-based dispatch and read/write defaults. Dagu offers `dagu start <dag>`. Wrapping it means owning the CLI regardless, so the wrapper becomes the real tool and Dagu becomes a dependency inside it.

**Licence and weight.** GPL-3.0 matters if this is ever shared. The distributed workers, gRPC coordinator, scheduler, and web UI are the bulk of what Dagu is, and none of it applies to a single-user CLI on one machine.

**What was taken from it.** Its central idea — workflow structure as configuration rather than code — is adopted wholesale, and is the reason the config carries steps, reviews, models, and repo overrides while the engine stays small.

**What would reverse this.** If the tool ever needs to run unattended on a schedule across many tickets, or to fan out across machines, the scheduling and worker machinery stop being dead weight.

---

## 11. Deliberately not built

- **`ticket auto`** — the unattended walk of every row. Deferred until the attended path is proven, since an unattended run that mis-routes a `hard` finding to the bot wastes a round trip and muddies the PR.
- **Multi-PR resolver behaviour** — the model supports several PRs per ticket and `--pr` disambiguates, but the resolver only ever considers the newest. Deferred until a real case appears.
- **Closing the bot-review quality gap** — bot reviews come back less thorough than local ones. The transport is a one-word config edit; the gap is prompt work, tracked separately.
- **Real Jira integration** — `refresh` uses a `jira` binary if one is on `PATH` and otherwise leaves `summary` alone. To be wired on the work laptop.

### Known limitations

- **Attribution when two of our reviews are in flight.** A script-parsed body is attributed to the earliest dispatched review with no result yet. The resolver dispatches one at a time, so this is right in practice; if two are ever outstanding and GitHub returns them out of order, they swap. Fixing it needs a marker in the review body — prompt work.
- `FILE_RE` and `effort._items` carry one-line comments in source marking where they are approximate.
- **Prompt files get no variable substitution.** `examples/prompts/evaluate.md` opens "Read Jira ticket `$TICKET_KEY`" and the session sees that literally. The variable is in the session's environment, so it works only if the model shells out to read it — which nothing instructs it to do.
- **The announced worktree path is not validated.** Whatever a handoff prints after `ticket-worktree:` becomes the `cwd` for later `git` and `claude` calls.
- **Store documents carry no schema version.** Nothing to key off when the formatfirst changes.
- **The hard-fix commit path is not proven end to end.** The fake `claude` never writes files, and in `test_fix` the fake `git` shadows the real one, so the tests prove the argv is right without proving the commit lands.

---

## 12. Verification

```bash
uv run pytest -v                            # 236 passed
uv run --with ruff==0.16.5 ruff check .     # All checks passed!
uv run --with ruff==0.16.5 ruff format --check .
TICKET_CONFIG=examples/config.yml TICKET_STORE=/tmp/ticket-smoke uv run ticket
```

`TICKET_STORE` is not optional in that smoke test: the example config pins `store: ~/.ticket`, so `TICKET_CONFIG` alone moves the config and leaves the state in the home directory.

The last command prints the empty-queue message rather than a traceback, which proves config loading, store creation, and CLI dispatch work end to end against the shipped example config.
