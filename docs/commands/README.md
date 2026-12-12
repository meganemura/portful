# Command reference

[portful](../../README.md)

## Commands

Most commands take an optional `<repo>` or `<repo>/<worktree>` argument.
`<repo>` alone uses the repo's current "active" worktree; a bare
invocation with no repo tries to infer the repo from your current
directory (matching it against each configured repo's main checkout and
all of its worktrees, symlinks included).

### `portful` and `portful run`

Starts a server for the worktree you are standing in. This is the
portless-shaped entry point: `portful` on its own is the same as
`portful run`, and `portful run --name <repo>` names the repo instead of
inferring it.

What it runs, in order: the repo's `serve` template when one is set,
otherwise the `package.json` script named by `script` (default `dev`),
run through the package manager the worktree's lockfile indicates. A
script that the project does not define is reported along with the
scripts it does define.

`run` takes the worktree from the current directory. `serve` follows the
repo's active pointer instead, which is the pointer this tool exists to
switch, so the two verbs answer two different questions.

### `portful <repo> <cmd...>`

Starts a server for `<repo>` running the command you give, replacing the
`serve` template, the way `portless <name> <cmd...>` starts an app:

```sh
portful api bundle exec rails s
portful api/feature-x npm run dev
```

The worktree comes from the current directory, or from the active
pointer when you are standing outside the repo. The command is spawned
directly rather than through a shell, so its arguments reach it exactly
as typed, and it reads its port from `PORT`.

Every command name listed in this section is reserved, so a repo named
`status` or `list` needs `portful serve status` rather than the
positional form.

### `portful use [repo]`

Pick which worktree of a repo is "active." With `repo/worktree`, sets it
directly. With just `repo` (or nothing, inferred from cwd), opens a
picker: the `picker` command from config if set, otherwise
auto-detected peco or fzf, otherwise a plain numbered prompt (see
Configuration). If the proxy is already running, it
immediately starts routing to the newly active worktree, no restart
needed. If no server is running yet for that worktree, `use` warns you
and tells you to run `portful serve`.

### `portful serve [repo]`

Starts the backend server for the active (or given) worktree in the
foreground, in that worktree's directory, on an assigned port. Refuses to
start a second server for a worktree that already has one running.
Forwards `SIGINT`/`SIGTERM` to the child process group, so `Ctrl-C` stops
it cleanly.

`portful serve [repo] --direct` substitutes the repo's `fixedPort` for
`{port}` instead of the usual sticky worktree port, for running that
worktree exactly as it'd look bound in production, no proxy in front of
it. It's a one-off, temporary substitution: the sticky ports map is left
completely untouched. Refuses to start if the repo's proxy is already
running (stop it first, since otherwise both would fight over `fixedPort`),
or if something else already occupies `fixedPort` (reported via `lsof`,
the same way `portful proxy start`'s own occupied-port check does). The
resulting server entry in `portful status`/`portful ui` shows `fixedPort`
as its port, same as any other running server.

### `portful exec [repo[/worktree]] <cmd...>`

Runs an arbitrary command inside a worktree's directory, without `cd`-ing
there yourself, e.g. `portful exec api bin/rails console` or, from
inside that repo already, just `portful exec bin/rails console`. Flags on
the inner command are passed through completely untouched (`portful`
does no option parsing at all for `exec`), so
`portful exec api bin/rails s -p 3105` works exactly as if you'd run it
by hand. If the target worktree comes from the repo's active pointer
(repo omitted, or given bare with no `/worktree`) and your cwd is
actually inside a *different* worktree of that repo, both `exec` and
`serve` print a one-line warning to stderr before running. Passing
`repo/worktree` explicitly always suppresses it, since that's you
choosing on purpose.

The name is `exec` rather than `run` because portless's `run` already
means "start the app through the proxy", and portful's `run` means the
same thing. `docker exec` and `kubectl exec` use `exec` for this action.

### `portful status`

Shows, for every configured repo: the active worktree, every running
server (worktree, branch, port, pid), and whether the proxy is running
and what it's currently routing to. A server whose `{<repo>.port}`
wiring has gone stale (see Tasks below) is marked inline, e.g.
`(stale wiring: api)`, and one whose worktree no longer exists is marked
`(worktree gone)`, with a reminder at the bottom to run `portful prune`
when that happens. `portful status --json` prints the same data as
machine-readable JSON instead: each server entry also gets a
`staleWiring` array and a `worktreeGone: true` field with the same
information (both omitted when they don't apply), e.g.:

```sh
portful status --json | jq '.repos[] | {name, active}'
```

It also lists any defined tasks (see
[Tasks (experimental)](../integrations/README.md#tasks-experimental)).

### `portful list`

One row per repo: the address clients use, the worktree it currently
reaches, and whether the proxy is up. This is portless's `list`, and it
answers the one question that command answers: where does each route go
right now.

```
NAME   ADDRESS                TARGET             PROXY
api    http://127.0.0.1:3000  feature-x :3101    running
front  http://127.0.0.1:8080  main (no server)   stopped
```

`--json` prints the same rows as machine-readable JSON. `status` stays
the fuller per-repo view.

### `portful stop [repo]`

Stops the running server for the active (or given) worktree: sends
`SIGTERM` to its process group, then polls for up to 2 seconds to
confirm it actually exited before removing it from `portful status`. If
it's still alive after that, the entry is left in place and `stop` exits
`1` with a warning (see Limitations).

### `portful proxy start [repo]`

Starts the reverse proxy on the repo's `fixedPort`, in the foreground;
stop it with `Ctrl-C`. Every request is forwarded to whatever worktree is
currently active, re-read from disk on every request, so `portful use`
takes effect on the very next new connection, with the proxy left
running. Ordinary HTTP responses (including error responses) carry an
`X-Portful-Worktree` header naming the worktree that handled (or failed
to handle) the request. The WebSocket handshake response is the one
exception (see Limitations). If the active worktree has no server running,
the proxy returns `502` with a hint to run `portful serve`. If
`fixedPort` is already in use when starting, it prints the process
occupying it (via `lsof`) and exits. WebSocket and other Upgrade
requests are forwarded too (see Limitations for how that interacts
with `use`).

The foreground is deliberate, where portless runs a daemon: one tab per
proxy keeps the request log visible and makes `Ctrl-C` the stop button.
There is no `--foreground` flag, because a flag by that name would imply
a background default that does not exist.

### `portful proxy stop [repo]`

Stops a proxy started in another terminal: sends `SIGTERM` to it and
polls for up to 2 seconds to confirm it exited, the same way `stop` does
for a worktree server. Says so plainly, and exits 0, when no proxy is
running for that repo.

### `portful task ...`

Experimental multi-repo presets: see
[Tasks (experimental)](../integrations/README.md#tasks-experimental).

### `portful ui`

An interactive terminal UI: navigate every repo's worktrees (and any
defined tasks) with `j`/`k` or the arrow keys, and act on the selected row
without leaving the screen:

- `u`: set the active worktree (on a worktree row), or apply a task (on
  a task row). No-op on a repo row.
- Enter: toggles the selected row on/off. On a worktree row: stops its
  server if one's running, starts one otherwise. On a repo row: toggles
  the proxy, same as `p`. On a task row: applies the task, same as `u`
  (a task row has no on/off state to toggle).
- `s`: start a server for the selected worktree.
- `d`: same, but `--direct` (see `portful serve --direct` above), for
  poking at a worktree exactly as it'd run in production, no proxy.
- `x`: stop it.
- `r`: restart it (stop, then start, skipping the start if the stop
  timed out).
- `p`: toggle the proxy for that row's repo: stop it if running, start
  it otherwise.
- `q` / `Ctrl-C`: quit.

Each row's leading mark is `●` when it's running and `○` when it's not.
Right after starting or stopping a server or the proxy (`s`, `d`, `x`,
`r`, `p`, or either side of Enter), it shows `◐` instead until the next
automatic refresh actually observes the row in the state it's waiting
for, at which point it flips to `●` or `○` accordingly. It also gives up
when a timeout passes with nothing observed (15 seconds for a start, 5 for
a stop), falling back to the ordinary `●`/`○` indicator. A start or stop
failure is visible in the pane itself, or on the message line, so
`portful ui` just stops waiting rather than guessing why.

A server whose worktree no longer exists still gets a row (marked
`(worktree gone)`), so `x` can stop it right there instead of needing
`portful prune` separately.

The screen refreshes automatically every couple of seconds and right
after every action. `serve`/`proxy` are opened in a separate pane, tab,
or window (never in the same process as the UI itself), using whichever
multiplexer is available; with none detected, the command is printed for
you to run by hand instead. See "Opening panes from `portful ui`" for
how the multiplexer is chosen. Requires an interactive terminal (TTY).

### `portful whoami`

Reports which repo and worktree the current directory is in, as a single
line meant for embedding in a shell prompt or for an agent to confirm its
own footing: `api/feature-x port 3101 (running, active)`. The port is
omitted if that worktree has never been served, and `, active` only
appears if it's the repo's current active worktree. `--json` prints the
full detail (branch, path, running server, proxy routing) instead. Errors
and exits non-zero if the current directory isn't inside any registered
repo. Pair with `2>/dev/null` in a prompt to fail silently there.

Tip: `portful whoami 2>/dev/null` is safe to drop straight into `PS1`.

### `portful prune [repo]`

Cleans up state left behind by worktrees that no longer exist (removed
with `git worktree remove`, or manually deleted), reconciling
`state.json` against what `git worktree list` actually reports, for
every configured repo, or just the one named. For each worktree gone
that way: a running server is stopped (the same `SIGTERM`-then-poll
procedure as `portful stop`) before its entry is removed, its sticky
port assignment is removed, the repo's `active` pointer is cleared if
it pointed there, and any task with that worktree as a member has just
that member removed (the whole task if that empties it). `--dry-run`
(`-n`) prints what would change without touching anything; with
nothing to clean up, it prints a single `Nothing to prune.` line.

### `portful doctor`

A read-only diagnostic report, plain text and safe to paste somewhere
like Slack: portful's own version (with commit hash) plus Node and
platform, whether the config loads and each repo's path/git-ness/worktree
count, whether every `fixedPort` and sticky port's actual `lsof` LISTEN
state matches what `state.json` expects, any stale entries `portful
prune` would clean up, and which picker/multiplexer would be
auto-detected. Never crashes on a broken config (it reports that as a
finding instead) and exits non-zero if anything looks off, so it's
usable as a quick health check from a script.

### `portful clean`

Removes the state file: sticky port assignments, active pointers, and
task definitions. Refuses while a server or proxy is still recorded as
running, naming each one, since removing the file would leave those
processes alive with nothing tracking them. `--force` removes it anyway.

portless's `clean` also drops its CA trust and its `/etc/hosts` block.
portful installs neither, so state is the whole of what it owns.

### `portful help [command]`

Shows the same thing as `portful --help`; with a command name, shows that
command's own help (equivalent to `portful <command> --help`).

---

[Japanese](README.ja.md)
