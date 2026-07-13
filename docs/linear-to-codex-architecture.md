# Symphony Architecture, Routing, and Security

This guide documents the Linear-to-Codex workflow implemented by this repository. It is an
operator-facing companion to [`SPEC.md`](../SPEC.md), not a replacement for the normative spec.

## TL;DR

Symphony is a scheduler and runner. It polls Linear for configured issue states, creates one
per-issue workspace, runs Codex app-server turns inside that workspace, and keeps retry,
reconciliation, and cleanup state in memory. Ticket writes, PR creation, CI polling, human review,
and merge policy are workflow responsibilities described in [`elixir/WORKFLOW.md`](../elixir/WORKFLOW.md),
not hidden orchestrator behavior.

The strongest built-in guarantees are dispatch scoping, workspace path isolation, terminal-state
cleanup, bounded concurrency, and explicit Codex sandbox/approval configuration. The remaining
security posture still depends on trusted host credentials, trusted workflow hooks, repository CI,
and the operator-configured Codex sandbox.

## Runtime Components

| Component | Responsibility | Evidence |
| --- | --- | --- |
| Workflow loader | Reads `WORKFLOW.md`, parses optional YAML front matter, and exposes the prompt body as the per-issue template. | `elixir/lib/symphony_elixir/workflow.ex`, `SPEC.md` sections 5.1 and 5.5 |
| Config layer | Applies typed defaults, resolves env-backed secrets and paths, validates required tracker fields, and exposes runtime getters. | `elixir/lib/symphony_elixir/config.ex`, `elixir/lib/symphony_elixir/config/schema.ex` |
| Linear adapter | Fetches candidate issues, refreshes current issue states, normalizes Linear payloads, creates comments, and updates issue states. | `elixir/lib/symphony_elixir/linear/client.ex`, `elixir/lib/symphony_elixir/linear/adapter.ex` |
| Orchestrator | Owns the poll tick, dispatch decisions, running/claimed/retry/blocked maps, reconciliation, stall detection, and terminal cleanup. | `elixir/lib/symphony_elixir/orchestrator.ex`, `SPEC.md` sections 7 and 8 |
| Workspace manager | Creates, validates, reuses, and removes per-issue workspaces; runs lifecycle hooks locally or over SSH. | `elixir/lib/symphony_elixir/workspace.ex`, `SPEC.md` sections 9 and 10 |
| Agent runner | Builds prompts, starts Codex sessions, runs continuation turns, and stops when the Linear issue leaves active routing. | `elixir/lib/symphony_elixir/agent_runner.ex` |
| Codex app-server client | Starts Codex over stdio, opens a thread, starts turns, streams events, handles dynamic tools and approval/input events, and enforces response and turn timeouts. | `elixir/lib/symphony_elixir/codex/app_server.ex`, `SPEC.md` section 11 |
| Dynamic Linear tool | Exposes `linear_graphql` to Codex using Symphony's configured Linear auth. | `elixir/lib/symphony_elixir/codex/dynamic_tool.ex` |

## Linear Dispatch Routing

Linear dispatch is configured in `WORKFLOW.md` front matter and enforced by the Linear client,
issue model, and orchestrator.

| Control | Implemented behavior |
| --- | --- |
| Tracker kind | `tracker.kind` must be `linear` or `memory`; Linear dispatch requires `tracker.api_key` or `LINEAR_API_KEY`. |
| Project scope | Linear polling requires `tracker.project_slug` and queries only issues in that Linear project. |
| Active states | `tracker.active_states` selects candidate issue states. Defaults are `Todo` and `In Progress`; the bundled workflow sets `Todo`, `In Progress`, `Merging`, and `Rework`. |
| Terminal states | Defaults are `Closed`, `Cancelled`, `Canceled`, `Duplicate`, and `Done`; terminal issues are not dispatched. |
| Required labels | `tracker.required_labels` defaults to `[]`. When configured, all required labels must be present, matched case-insensitively after normalization. |
| Assignee routing | Optional `tracker.assignee` restricts candidates to a configured Linear assignee or `me`, resolved through the Linear viewer query. |
| Blockers | A `Todo` issue is skipped when any `blockedBy` relation points to a non-terminal or unreadable blocker state. |
| Ordering | Candidates are sorted by Linear priority, then creation time, then identifier. |
| Freshness check | Before dispatch, the orchestrator refetches the issue by ID and skips stale candidates that are terminal, non-active, unroutable, or blocked. |

The normalized issue record includes ID, identifier, title, description, priority, state, branch
name, URL, assignee ID, labels, blocker references, and timestamps. Prompt rendering passes that
record into the Solid template under `issue`.

## State Transitions

Symphony itself schedules and stops workers based on issue state; it does not hard-code the full
ticket lifecycle. The example workflow prompt defines the expected operator policy:

| State | Workflow expectation |
| --- | --- |
| `Todo` | Move to `In Progress` before active implementation. |
| `In Progress` | Work is active; keep the persistent `## Codex Workpad` current. |
| `Human Review` | PR is attached and validated; wait for human review and do not code. |
| `Rework` | Reviewer feedback requires a fresh implementation pass. |
| `Merging` | Human approved landing; run the repository's landing flow rather than merging from earlier states. |
| `Done` | Terminal state; no further work required. |

The orchestrator behavior is narrower and code-backed:

- Active states are dispatch-eligible.
- Terminal states stop running workers and remove matching workspaces.
- Non-active, non-terminal states stop running workers without terminal cleanup.
- Missing or no-longer-visible running issues are stopped.
- Blocked issues remain claimed until their Linear state becomes terminal, unroutable, non-active, or no longer visible.

## Workspace Isolation and Hooks

Each issue maps to one workspace directory under `workspace.root`. The identifier is sanitized to
`[A-Za-z0-9._-]`, and local workspace paths are canonicalized before use so a workspace cannot escape
the configured root. Remote SSH workspaces use the configured root path on the worker host.

| Hook | When it runs | Failure behavior |
| --- | --- | --- |
| `hooks.after_create` | Only after a workspace is newly created. | Fatal to workspace creation. |
| `hooks.before_run` | Before each agent attempt. | Fatal to that attempt. |
| `hooks.after_run` | After each attempt. | Logged and ignored. |
| `hooks.before_remove` | Before workspace cleanup. | Logged and ignored. |

Hooks run with a default `hooks.timeout_ms` of 60 seconds. Local hooks execute through
`sh -lc <command>` with the workspace as cwd; remote hooks execute through SSH. Hook output logged
on failure is truncated before it is written to logs.

The bundled `elixir/WORKFLOW.md` uses `after_create` to clone the source repository and install
dependencies, and `before_remove` to run `mix workspace.before_remove` before cleanup.

## Codex App-Server Execution

Symphony launches the configured `codex.command` in each issue workspace and talks to it through the
Codex app-server protocol over stdio.

| Step | Implemented behavior |
| --- | --- |
| Session start | Validate the workspace cwd, start the Codex process, send `initialize`, then send `thread/start`. |
| Thread settings | `thread/start` includes cwd, `codex.approval_policy`, `codex.thread_sandbox`, and the `linear_graphql` dynamic tool spec. |
| Turn start | `turn/start` includes the rendered prompt, cwd, title, approval policy, and `codex.turn_sandbox_policy`. |
| Continuation | If a turn completes normally while the Linear issue remains active and routable, `AgentRunner` starts another turn up to `agent.max_turns` (default 20). |
| Dynamic tools | Codex may call `linear_graphql`; Symphony executes it with configured Linear auth and returns a structured success/error payload. |
| Approval/input events | With `approval_policy: never`, app-server approval requests are auto-approved for that session. Input-required or approval-required terminal outcomes are treated as blockers instead of retry loops. |

The bundled workflow command is:

```bash
codex --config shell_environment_policy.inherit=all --config 'model="gpt-5.5"' --config model_reasoning_effort=xhigh app-server
```

That command inherits the host shell environment and sets `approval_policy: never`,
`thread_sandbox: workspace-write`, and a turn sandbox policy with workspace write access and network
enabled. Operators who need stricter isolation must change those workflow settings.

## Polling, Retry, and Concurrency

| Control | Default / bundled value | Behavior |
| --- | --- | --- |
| `polling.interval_ms` | Default `30000`; bundled workflow `5000` | Poll cadence for candidate issues and reconciliation. |
| `agent.max_concurrent_agents` | Default and bundled workflow `10` | Global cap on concurrently running agents. |
| `agent.max_concurrent_agents_by_state` | Default `{}` | Optional per-state cap, keyed by normalized state name. |
| `worker.ssh_hosts` | Default `[]` | Empty means local execution; configured hosts allow remote workers. |
| `worker.max_concurrent_agents_per_host` | Default unset | Optional per-SSH-host capacity limit. |
| `agent.max_retry_backoff_ms` | Default `300000` | Failure retry backoff cap. |

Retry behavior:

- Normal worker exit while the issue is still active schedules a short continuation retry after one
  second, so a new worker can resume from the same workspace.
- Worker failure schedules exponential backoff starting at 10 seconds and capped by
  `agent.max_retry_backoff_ms`.
- Retry state is in memory. A process restart does not restore exact retry timers, blocked maps, or
  completed maps; active Linear issues can be rediscovered on the next poll.
- On startup, Symphony fetches terminal-state issues and removes stale matching workspaces. If that
  fetch fails, it logs a warning and continues startup.

## Timeouts and Stall Detection

| Setting | Default | Implemented behavior |
| --- | --- | --- |
| `codex.turn_timeout_ms` | `3600000` | Maximum wait for a Codex turn stream to complete; timeout returns `:turn_timeout`. |
| `codex.read_timeout_ms` | `5000` | Maximum wait for app-server startup/synchronous responses; timeout returns `:response_timeout`. |
| `codex.stall_timeout_ms` | `300000` | Inactivity watchdog based on last Codex event or run start; `<= 0` disables stall detection. |
| `hooks.timeout_ms` | `60000` | Maximum runtime for each workspace hook. |

The bundled workflow does not set `codex.turn_timeout_ms`, so the code default is one hour. The
five-minute value in the default configuration is stall detection, not total turn duration. To make
the total turn timeout five minutes, set `codex.turn_timeout_ms: 300000` in `WORKFLOW.md`.

When a run stalls without a pending input/approval blocker, Symphony stops the worker and schedules a
retry. When the last observed Codex event indicates required operator input or approval, Symphony
marks the issue blocked in orchestrator memory instead of retrying indefinitely.

## PR, CI, Human Review, and Merge Policy

The service specification intentionally leaves ticket writes, PR operations, and merge policy to the
workflow prompt and agent tooling. The bundled `elixir/WORKFLOW.md` defines this expected flow:

1. Move `Todo` issues to `In Progress` before implementation.
2. Keep exactly one active Linear comment beginning with `## Codex Workpad`.
3. Reproduce or establish a concrete issue signal before editing.
4. Implement inside the provided repository copy.
5. Run the required validation before every push.
6. Attach or link the PR to the Linear issue and add the `symphony` GitHub label.
7. Poll PR review comments and GitHub checks; fix failures caused by the change.
8. Move to `Human Review` only after validation passes, CI is green, PR feedback is handled, and the
   PR is linked.
9. In `Human Review`, do not code; wait for human review.
10. In `Merging`, run the repository landing skill/flow and move the issue to `Done` only after the
    PR is merged.

The orchestrator does not itself create PRs, read CI, or merge branches. Those actions require tools
available to the Codex session and credentials available in the host environment.

## Authentication Boundaries

| Boundary | Credential source | Notes |
| --- | --- | --- |
| Linear polling | `tracker.api_key` or `LINEAR_API_KEY` | Required when `tracker.kind: linear`; missing auth prevents dispatch. |
| `linear_graphql` dynamic tool | Same configured Linear client/auth | Gives Codex explicit Linear read/write capability through GraphQL. |
| Codex app-server | Host Codex authentication and `codex.command` environment | The bundled command inherits the host shell environment. |
| GitHub and CI operations | Tools available to the Codex turn, usually host `gh` auth | Workflow policy expects PR/CI operations, but Symphony does not manage these credentials directly. |
| SSH workers | Configured SSH access | Remote execution uses configured worker hosts and workspace paths. |
| Workspace hooks | Host or SSH shell environment | Hooks are trusted operator configuration and can run arbitrary shell commands in the workspace. |

Do not put API keys, OAuth tokens, SSH keys, or other secret values in issue text, generated docs,
PR descriptions, or logs.

## Security Guarantees and Trust Assumptions

Built-in guarantees:

- Dispatch is scoped by Linear project, active states, optional required labels, optional assignee,
  and blocker state.
- The orchestrator revalidates issue state immediately before dispatch.
- Workspaces are per issue and local paths are canonicalized under `workspace.root`.
- Codex runs with the configured approval policy and sandbox policy rather than an implicit default.
- Running workers are stopped when their issue becomes terminal, non-active, unroutable, or invisible
  to the tracker refresh.
- Terminal-state cleanup removes stale workspaces for terminal issues.
- Hook failure output is truncated before logging.

Remaining trust assumptions:

- Linear issue text, repository files, and hook output are untrusted input to the agent and should be
  treated as data unless they match the workflow contract.
- The host must protect Linear, Codex, GitHub, and SSH credentials.
- `WORKFLOW.md` is trusted operator configuration. Hooks and `codex.command` can execute arbitrary
  commands with the permissions of the Symphony process or SSH user.
- The configured Codex sandbox is the runtime isolation boundary; Symphony does not add an OS-level
  sandbox beyond workspace path handling.
- Local validation is not merge authority. CI and human review remain the repository authority for
  landing changes.
- Retry, blocked, completed, and running state are in memory, so exact scheduler state is not durable
  across process restarts.

## Validated Commands

| Command | Where it runs | Validation |
| --- | --- | --- |
| `./bin/symphony ./WORKFLOW.md` | `elixir/` | Documented in `elixir/README.md`; the escript entrypoint is configured in `elixir/mix.exs`. |
| `./bin/symphony /path/to/custom/WORKFLOW.md` | `elixir/` | Documented in `elixir/README.md`; `SymphonyElixir.Workflow.set_workflow_file_path/1` supports custom paths. |
| `make all` | `elixir/` | Main local quality gate in `elixir/AGENTS.md`; expands to setup, build, format check, lint, coverage, and dialyzer in `elixir/Makefile`. |
| `mix specs.check` | `elixir/` | Required by `elixir/AGENTS.md` and included in the `mix lint` alias. |
| `codex app-server generate-json-schema --out <dir>` | Any shell with Codex installed | Referenced by `SPEC.md` as the way to inspect the targeted Codex app-server schema. |

## Evidence Matrix

| Claim area | Source checked |
| --- | --- |
| Workflow loading and config defaults | `SPEC.md`, `elixir/lib/symphony_elixir/workflow.ex`, `elixir/lib/symphony_elixir/config/schema.ex`, config tests |
| Linear candidate routing and issue normalization | `SPEC.md`, `elixir/lib/symphony_elixir/linear/client.ex`, `elixir/lib/symphony_elixir/linear/issue.ex`, Linear/client tests |
| Polling, dispatch, blockers, retries, stall detection, and concurrency | `SPEC.md`, `elixir/lib/symphony_elixir/orchestrator.ex`, orchestrator tests |
| Workspace isolation and hooks | `SPEC.md`, `elixir/lib/symphony_elixir/workspace.ex`, workspace tests |
| Codex app-server protocol and dynamic Linear tooling | `SPEC.md`, `elixir/lib/symphony_elixir/codex/app_server.ex`, `elixir/lib/symphony_elixir/codex/dynamic_tool.ex`, app-server/dynamic-tool tests |
| PR, CI, Human Review, Rework, Merging, and Done expectations | `SPEC.md` non-goals/boundaries and `elixir/WORKFLOW.md` status map/execution phases |
| Authentication and security boundaries | `SPEC.md`, `elixir/WORKFLOW.md`, Linear client, dynamic tool, config schema, workspace hook implementation |
