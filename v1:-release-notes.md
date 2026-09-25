# v1 — Release Notes

Release notes for [PR #1](https://github.com/sfrankle/tickets-dag/pull/1) — `ticket` v1, a config-driven DAG runner that walks a tracker ticket from evaluation to a merged PR. Steps and reviews are declared in YAML; the CLI verb set does not grow when they do.

A snapshot of the branch as it merged. What the tool *does* is in `README.md`; the config schema is `examples/config.yml`. This page replaces the spec and plan, which were working artefacts and are not kept.

## What shipped

- `src/ticket/` — 12 modules: `config`, `store`, `resolve`, `gh`, `steps`, `cli`, `reviews`, `parse`, `effort`, `collect`, `fix`, `errors`
- `examples/` — config, prompt, and script templates, and a README
- 255 tests, entirely offline: everything that shells out runs against fake `gh`/`git`/`claude` binaries on `PATH`
- Two goals settled every trade-off: **spend no tokens a script could save** (deterministic first, cheapest adequate model otherwise), and **structure as configuration, not code**
- Nothing about one shop's setup is in the engine: the tracker is a configured command, key shape is a configured regex, and the example prompts name no real reviewer, bot, or tracker

## Design in one screen

A **ticket** is the unit of work, keyed on an opaque ticket key. It owns one or more PRs. Steps belong to the ticket; reviews and findings belong to a PR, because a finding is about a diff.

The engine executes exactly three step kinds — script, gate, handoff. Everything else is a shell script or a prompt the config points at, so adding a step is a YAML edit.

`next` is derived, never stored. State records what happened; `resolve.py` recomputes what to do from it on every call, as a pure function. No cursor to keep in sync, and skipping is a flag the resolver honours rather than a state transition. This is the load-bearing choice: the trickiest behaviour in the system is testable from fixtures with no network, no git, no model.

Resolver order, first match wins: collect a dispatched-but-uncollected review; fix an open finding; run the first step whose `needs` are met; dispatch the next review in `order`; else at rest. Rules 1, 2 and 4 only apply once a PR is registered, so the pre-PR walk is a plain step sequence.

Store is plain JSON under the config directory — `tickets/<KEY>.json`, `prs/<owner>-<repo>-pr<n>.json`, `findings/<owner>-<repo>-pr<n>.json`, `logs/<KEY>/`. Atomic write plus a per-ticket advisory lock. The `pr` marker in the filename is load-bearing: without it `acme/api-115#7` and `acme/api#1157` both flatten to `acme-api-1157`. Finding ids are short, sequential per PR, stable, never reused.

## Decision log

Firm = settled, would need a real reason to reopen. Provisional = works, expected to be revisited.

| # | Decision | Chosen | Instead of | Why | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Build vs adopt | Own engine | Dagu (dagu.sh) | Unit mismatch — see below | firm |
| 2 | Unit of work | Ticket owns PRs | PR-only, or ticket-only | Steps belong to the ticket, findings to a diff | firm |
| 3 | Config scope | Steps and reviews as two YAML collections | Steps only, reviews hardcoded | Reviews are ordered and skippable in their own right | firm |
| 4 | Next action | Derived from state each call | Stored cursor | Skipping becomes a flag; resolver stays pure | firm |
| 5 | Step kinds | Three: script, gate, handoff | Every node a shell command | Handoffs would otherwise re-script model + prompt + agent mode every time | firm |
| 6 | Review registry | List only reviews we dispatch | Also declare matchers for foreign bots | A foreign bot is neither ours nor `unknown`; matching must not be strict to the YAML | firm |
| 7 | Findings source | Separate store, fed from any review, comment, or local session | Findings attached to a review type | Decouples a finding from whether we triggered its source | firm |
| 8 | Review parsing | Script first, Haiku on shape mismatch | Always Haiku; or script-only | Zero tokens on the common path, still handles humans and drift | firm |
| 9 | Resolution tracking | One commit per finding, `Finding: fNN` trailer | Model verifies each finding against the diff | `git log` scan, zero tokens, works for bot commits too | firm |
| 10 | CLI shape | Fixed verbs, config drives content | Verbs generated from step ids; two nouns | Verb set can't churn with config | firm |
| 11 | Store and config | Central, both overridable | State inside each repo | Queue view spans repos without scanning them | firm |
| 12 | Language | Python 3 + PyYAML via `uv` | Go | Every step shells out anyway, so no execution edge; Python is less code on a churning JSON schema | firm |
| 13 | Model naming | Alias in config (`opus`) | Full model id | New release is a one-line edit | firm |
| 14 | Finding class | Derived from severity, overridable | Explicit class from the review prompt | Placeholder only — blocked `fix.py` | superseded by #16 |
| 15 | `ticket auto` | Deferred | Build now | Unattended mis-routing wastes a bot round trip and muddies the PR | provisional |
| 16 | Finding effort | Haiku judges it at ingestion | Severity rule; explicit value from review prompt | Severity is importance, not effort. Haiku is uniform across sources we don't author | firm |
| 17 | Bot transport | `dispatch: bot` builds and posts the comment, nothing more; tested against a fake `gh` | Integrate against the real bot | The gh Claude bot is work-only and unavailable here | firm |
| 18 | Findings Haiku can't judge | `effort: null`; `fix` refuses until `ticket effort` sets one | Fall back to a severity rule | A fallback would silently send an important-but-large finding to the bot | firm |
| 19 | Name of the routing field | `effort` | `class` | `class` reads as an OOP class and shadows the keyword | firm |
| 20 | Resolver order | collect, fix, **step**, review, rest | collect, fix, review, step | A step declared after `draft-pr` could not otherwise run until every review was collected and every finding closed | firm |
| 21 | Prompts to `claude` | On stdin | In argv | A review body in a fix prompt can pass the 256 KB single-argument limit on macOS | firm |
| 22 | Local/remote sync | Fetch + fast-forward before every command that reads a checkout; `--no-sync` opts out | A `sync` verb, or fetching only in `refresh` | The bot commits on the remote, so a stale checkout means trailer scanning never closes a finding | firm |
| 23 | Worktrees | Config flags; `worktree.sh` announces the path with `ticket-worktree:` | Always a worktree, or always the clone | Not every repo can take a worktree, and the engine should not care | firm |
| 24 | Default store location | The config file's own directory | A fixed `~/.ticket` constant | Otherwise `$TICKET_CONFIG` moves the config and strands the state | firm |
| 25 | Relative paths in config | Anchor to the config directory | Resolve against the cwd | `store: state` would otherwise name a different directory per invocation | firm |
| 26 | XDG base directories | Not supported; `$TICKET_CONFIG` and `$TICKET_STORE` are the knobs | Honour `$XDG_*` | A third resolution path costs branches and tests for no user. Revisit on Linux | provisional |
| 27 | Repo override validation | Eager, at load | Lazy, when a command scopes to that repo | A bad override for an untouched repo would surface days later | firm |
| 28 | Hard-fix session config | Top-level `fix:` block with its own `model:` and `args:` | Reuse the `implement` step; or hardcode agent mode | A fix is not in the DAG, so not a step — but it is a handoff that writes files. Keying it off a step id would put a step name back in the engine | firm |
| 29 | Batching fixes | `fix --all` walks the queue, waiting between easy findings; a hard fix never waits | Single-finding `fix`, sequencing left to the user | The bot silently drops a second dispatch, so hand-sequencing fails quietly. A hard fix commits locally, so waiting on the remote head would poll until it gave up | firm |
| 30 | Lint gate | `[tool.ruff]` rule selection in `pyproject.toml`, ruff pinned to 0.16.5 | Track ruff's defaults | Defaults move between releases; the branch was written against one set and linted against another | firm |
| 31 | Trust boundary on finding text | Documented in the README, not enforced | Sanitise finding bodies; validate the announced worktree path | Finding text comes from PR comments and reaches both the bot `/edit` instruction and a local session that commits. Acceptable on private repos with one user, but it is real and should be stated | provisional |
| 32 | Tracker integration | One configured command, `tracker.summary`, with `{key}` substituted | A hardcoded `jira` shell-out; or an adapter per tracker | The engine never learns what a tracker is. Any tracker with a CLI works, and an unset block or a missing binary is a skip rather than an error | firm |
| 33 | Ticket key shape | Path-safety check in the engine, optional `key_pattern:` in config | A built-in `^[A-Z]+-[0-9]+$` | The key becomes a state file, a lock file, a log directory and a worktree directory. That is the engine's whole interest; shape beyond it is house style | firm |
| 34 | Review output format | Fixed contract in the engine, documented in the README | Severities and block shape as config | Config would mean generating the review prompts from it to keep the two in sync — for a format the Haiku fallback already tolerates drift from (#8) | firm |
| 35 | Forge | GitHub via `gh`, stated as scope rather than abstracted | A forge interface with GitLab in mind | The `/review` and `/edit` bot protocol is GitHub-shaped anyway, and an abstraction with no second forge to test against buys nothing | firm |
| 36 | Example review prompts | Each states the output format in full | One canonical prompt the others reference by path | A `bot` review ships as PR comment text and a `local` review runs in the ticket's checkout, so neither could ever resolve a sibling path | firm |
| 37 | The TUI's writer | The reducer returns argv lists and the caller runs them, so the `ticket` CLI and its lock stay the only writer | The TUI calling engine functions directly | A second writer means a second lock discipline, and the lock is the whole of the mutual exclusion | firm |
| 38 | The contextual line | The label and ENTER's argv come out of one function | Computing the two separately | The line is the safety mechanism — it names what ENTER will do before it is pressed — so two derivations disagree eventually and it describes something else | firm |
| 39 | Step and review status in the TUI | The word the store holds | A display vocabulary invented in the TUI | First of the four bugs #26 shipped: an invented vocabulary drifts from the resolver's and nothing says when | firm |
| 40 | The TUI's only filter | `next.kind` being neither `rest` nor a gate — "does this want me now" | A ready/blocked split | `collect` sounds blocked and is runnable; a gate sounds ready and is the actual stop | firm |
| 41 | The ticket list | A viewport under the cursor | Slicing rendered lines to the terminal height | Fourth of the #26 bugs — the selection has to stay on screen, which a height slice cannot promise | firm |
| 42 | Width, height and the clock in the reducer | The adapter fills `viewport`, `log_shown` and `synced` as screen state | Passing width and height into `handle_key` | Keeps the reducer pure and makes a resize the next paint with different numbers rather than a special case. `log_shown` is a correctness gate: `Tab` may only focus a log pane a paint actually drew | firm |
| 43 | Key column width | The longest **visible** key | The longest key in the queue | Sizing to all keys reserves columns for rows the filter has removed, which is its own jitter — but #28 says "the longest key", so the code and the spec disagree in wording | provisional |
| 44 | Help | A full-screen pane, rendered from `HELP_ENTRIES` and checked against the reducer by a guard test | The status-line `? help` hint #28 specified | Beyond what #28 asked for. A hand-copied second key map is the drift #36 designed out of the contextual line, so the guard test is the price of keeping the pane | provisional |
| 45 | Config-declared refresh work | A `refresh:` block with `queue` (once per run) and `ticket` (per ticket) lists of `run:` scripts | A keyless job verb; or `once: true` on one list | The two kinds get different environments, and a run-once entry inside a per-ticket list has no meaningful position. `ticket refresh` with no key already walked every row, so only the per-ticket half was missing (#8) | firm |
| 46 | Dry run and refresh scripts | `--dry-run` runs no `refresh:` entry and writes nothing, the log included; sync still runs | Running entries under dry run | Matches `run_step`. Decision 22 covered sync only, and the rule that dry run gates writes and model calls lived only in a comment (#8) | firm |
| 47 | Refresh announce rules | Read only from an entry that exits 0; a worktree only if the directory exists, a relative one resolved against where the entry ran; a PR already on the ticket does not move `active` | A step's rules unchanged | A refresh re-runs unattended over every ticket: it re-announces the same PR daily, and a discovery script may name a worktree not yet made (#8) | firm |
| 48 | A tracker that does not answer during refresh | The summary lookup warns and the ticket's entries still run; a failed PR-head lookup still fails the ticket | Failing the ticket on any `GhError` in the built-in part, as the #8 spec literally read | The summary is a convenience, and a Jira outage must not stop worktree and PR discovery for every ticket. Decided during implementation, not in the spec (#8) | provisional |

Decisions 37-44 are the TUI stack (#28) and sit on branches rather than in v1; they are logged here because the log is one sequence, not one release's.

Two things the spec did not have: `gh.py`, so retry-with-backoff lives in one place instead of in `reviews`, `collect` and `fix`; and `effort.py`, because moving the estimate off the parse path gives parsing and estimating different failure modes and different cost profiles.

## Why Dagu was rejected

Dagu is a local-first workflow engine — one Go binary, YAML DAGs, file state, scheduling, retries, a web UI, approval gates, GPL-3.0. Genuinely good, and taken seriously.

**Its unit is a run; ours is a ticket.** A Dagu run is one execution start to finish. Ours is a long-lived row that sits at a stage for days, resumes, and can be reset to an earlier stage with everything below it cleared. Expressing that on Dagu means keeping our own state store anyway.

**The review cycle is not a DAG.** It loops an unbounded number of times on external events, with a findings store and per-finding routing. Dagu's edges are static and known before the run starts.

**The command surface is the product.** The value is `ticket <verb> <KEY>`. Wrapping Dagu means owning the CLI regardless, so the wrapper becomes the tool and Dagu becomes a dependency inside it.

Taken from it wholesale: workflow structure as configuration rather than code. What would reverse the decision: needing to run unattended on a schedule across many tickets, or to fan out across machines.

## What review caught that tests did not

Kept because the pattern is worth more than the individual bugs.

**Faithful implementations of a wrong plan.** A hard fix could not write files — the fix session was the one `claude` invocation with no `args` plumbing, so it never got agent mode (fixed by #28). And the ordering constraint on easy findings was never enforced — `cmd_fix` looped over a list that always held exactly one element (fixed by #29). Both matched what the plan said. The plan was wrong in the specific way a plan is wrong when it describes work the caller will do and then never gives the caller anything to do it with.

**Flags that silently vanished.** argparse applies each subparser's defaults into the shared namespace, so `ticket --json show ABC-1` lost the flag to the subparser's own `json=False`. Fixed with `argparse.SUPPRESS`, mirroring `--no-sync`. `TICKET_NO_SYNC` was also leaking into `os.environ` permanently; now an explicit parameter.

**`--wait` was a no-op in the common case.** It baselined on the *stored* head, which is `None` for a PR we only collected from and stale after an earlier fix — either way it returned on the first poll. Now baselines on `gh.pr_head`.

**Resolver wedges.** `_uncollected` honoured `dispatched` but not `skipped`, so skipping a dispatched review left `next` returning `collect <id>` forever with no exit but hand-editing the store. Separately, dedupe now runs against **open** findings only, so a re-raised finding that was previously resolved reopens instead of vanishing.

**A dry run reported the step as done** — `run_step` returned `StepResult("done")` on the one path that executes nothing.

**Validation that ran after the thing it was meant to guard.** `cmd_track` checked the key, but `main()` takes `store.lock(key)` before dispatching to any write verb, so a key containing a path separator crashed building the lock path instead of being refused. Invisible while the key regex was `^[A-Z][A-Z0-9]*-[0-9]+$`, because nothing unsafe could reach it; loosening the key shape (#33) exposed it immediately. The check now lives at the lock site and covers every verb that takes a key.

**The branch failed its own CI** the moment CI existed: 29 ruff errors, 22 files needing reformatting, all cosmetic. Nothing had ever been run against the new gate. Hence #30.

Smaller, same shape: malformed YAML raised a traceback; `reset` raised `EOFError` in a non-tty; `_tee` could raise `BrokenPipeError`; `gh.pr_head` raised `KeyError` on an unexpected shape; an and/or bug in `gh.sync` let a non-checkout directory fall through to a real fetch.

## Deliberately not built

- **`ticket auto`**, the unattended walk of every row — deferred until the attended path is proven
- **Multi-PR resolver behaviour** — the model supports several PRs and `--pr` disambiguates, but the resolver only considers the newest
- **Closing the bot-review quality gap** — bot reviews come back less thorough than local ones; the transport is a one-word edit, the gap is prompt work
- **Anything more than one tracker command** — `refresh` runs `tracker.summary` if it is configured and installed, else leaves `summary` alone. No ticket bodies, no transitions, no writes back
- **A forge abstraction** — GitHub and `gh` are the contract (#35)

## Known limitations

- **Prompt files get no variable substitution.** The example prompts name `$TICKET_KEY` and the session sees that literally. The variable is in the environment, so it only works if the model shells out — which nothing tells it to do.
- **The hard-fix commit path is not proven end to end.** The fake `claude` never writes files, and in `test_fix` the fake `git` shadows the real one, so the tests prove the argv without proving the commit lands.
- **The announced worktree path is not validated.** Whatever a handoff prints after `ticket-worktree:` becomes the cwd for later `git` and `claude` calls.
- **Attribution when two of our reviews are in flight.** A script-parsed body is attributed to the earliest dispatched review with no result yet. The resolver dispatches one at a time, so this is right in practice; two outstanding and out-of-order would swap. Fixing it needs a marker in the review body.
- **Store documents carry no schema version.** Nothing to key off when the format changes.
- **A bare key is shorthand for `show`, and a verb wins the ambiguity.** Now that keys can look like words, a ticket keyed `refresh` is reachable only as `ticket show refresh`.
- `FILE_RE` and `effort._items` are marked approximate in source.

## Verification

```bash
uv run pytest                                            # 255 passed
uv run --with ruff==0.16.5 ruff check .
uv run --with ruff==0.16.5 ruff format --check .
TICKET_CONFIG=examples/config.yml TICKET_STORE=/tmp/ticket-smoke uv run ticket
```

`TICKET_STORE` is not optional in that smoke test: the example config pins `store: ~/.ticket`, so `TICKET_CONFIG` alone moves the config and leaves state in the home directory. The smoke test prints the empty-queue message rather than a traceback, which proves config loading, store creation, and CLI dispatch work end to end against the shipped example config.
