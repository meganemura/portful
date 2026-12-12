# Shell completion, panes, herdr and tasks

[portful](../../README.md)

## Shell completion

`portful completion` prints a completion script for the shell that's
running it. Completions are computed dynamically on every `<Tab>`, so
newly added repos or worktrees complete right away without reinstalling
anything:

- With nothing typed yet, it suggests command names (`use`, `serve`,
  `run`, `status`, `stop`, `proxy`, `task`, `ui`, `whoami`, `prune`,
  `doctor`, `help`, `completion`).
- As the first argument to `use`, `serve`, `stop`, `proxy`, or `run`, it
  suggests every repo name and every `repo/worktree` name, so
  `run <Tab>` lists them all and `run api/<Tab>` narrows to worktrees of
  `api`. As the first argument to `prune`, it suggests repo names only
  (no `repo/worktree` combos, since pruning targets a whole repo). As
  the argument to `help`, it suggests command names instead.
- After `task`, it suggests `add`/`use`/`list`/`rm`; after `task use` or
  `task rm`, it suggests defined task names. After `task add <name>`, it
  falls through to the same repo/worktree suggestions as `run` and the
  rest.
- Anywhere else, meaning a prefix that matches no repo or worktree
  (e.g. `run rails<Tab>`) or the second argument onward for any command
  (e.g. `run api bin/<Tab>`), it deliberately returns no matches, which lets
  the shell fall back to its normal file/command completion instead of
  getting stuck offering worktree names that can never apply.

zsh:

```sh
portful completion >> ~/.zshrc
```

bash:

```sh
portful completion >> ~/.bashrc
```

Open a new shell (or `source` the rc file) to pick it up. Only the
static script (which command names exist) lives in the rc file; the
suggestions themselves come from running `portful` on every `<Tab>`.

The zsh script initializes zsh's completion system itself (it calls
`compinit` if `compdef` isn't already available), so it works even in a
`.zshrc` that never calls `compinit` on its own.

## Opening panes from `portful ui`

When `portful ui` opens `serve` or `proxy` for a row (`s`/`d`/`r`/`p`, or
Enter's start side), it launches them as a separate foreground process in
a new pane, tab, or window, that is, the same kind of process a plain
`portful serve`/`portful proxy start` invocation would be, just started
for you. It picks how to open that pane in this order:

1. A `ui` object in the user-level `config.json`, if present, always wins:

   ```json
   { "ui": { "open": "my-launcher --name {title} {cmd}" } }
   ```

   `{title}`, `{cmd}`, and `{cwd}` are substituted (each shell-quoted for
   safety) and the result is run with `sh -c`, so this can point at any
   multiplexer or launcher whose CLI can open a new pane running a given
   command.
2. Otherwise, [herdr](https://herdr.dev) is used if it's detected (its
   `HERDR_ENV`/`HERDR_SOCKET_PATH` environment variables are set). Panes are
   arranged left to right to match the row order in `portful ui`'s own
   list, regardless of the order you actually open them in: opening row 3
   before row 1 still inserts row 1's pane to the left of row 3's.
3. Otherwise, [cmux](https://cmux.app) is used if it's detected
   (`CMUX_SOCKET_PATH`/`CMUX_WORKSPACE_ID` are set and `cmux` is on
   `$PATH`), a new workspace is opened without stealing focus.
4. Otherwise, [tmux](https://github.com/tmux/tmux) is used if detected
   (`$TMUX` is set): a new window is added to the current session.
5. Otherwise, `portful ui` prints the command to run by hand in another
   terminal, instead of opening anything.

Either way, the command run always references portful's own resolved
executable path directly, rather than a bare `portful` that depends on
`$PATH` being set up the same way in the new pane.

## herdr plugin

The repository doubles as a [herdr](https://herdr.dev) plugin
(`herdr-plugin.toml`), so herdr users can summon `portful ui` from any
pane as a temporary overlay: switch a worktree, hit `q`, and focus
returns to wherever you were.

```sh
herdr plugin install meganemura/portful  # from GitHub (runs npm install)
herdr plugin link /path/to/portful       # or a local checkout (npm install yourself)
```

This registers the action `portful.ui`. Try it once with
`herdr plugin action invoke portful.ui`, then bind it to a key in
herdr's own `config.toml`:

```toml
[[keys.command]]
key = "prefix+w"
type = "plugin_action"
command = "portful.ui"
description = "portful ui"
```

Opening `serve`/`proxy` from that overlay never splits whichever tab
you were actually working in: they land in one dedicated `portful`
tab in the current workspace instead, created the first time it's
needed. That tab keeps `portful ui` itself pinned across the top row,
with `serve`/`proxy` panes lined up side by side in the row below it,
in list order. The tab survives even once every server is stopped,
and the `portful ui` running inside it can open panes too: pressing
`s`/`d`/`p` there lands in the same row.

## Tasks (experimental)

Tasks are portful's advanced multi-repo layer. Everything above works
without them. The feature is experimental: expect its behavior to
change as real-world feedback comes in.

A single repo's worktrees only get you so far once a change spans more
than one repo (say, an `api` branch and the `front` branch that talks
to it). A **task** is a named preset that bundles one worktree per repo,
so the whole group switches together:

```sh
portful task add feature-x api/feature-x front/feature-x
portful task use feature-x
```

- `portful task add <name> [repo/worktree ...]` creates a task. Repos
  named explicitly use the given worktree; every other registered repo
  gets prompted for via the picker, with a leading option to leave that
  repo out of the task entirely.
- `portful task use <name>` validates every member's worktree still
  exists (if even one doesn't, nothing is applied and an error is
  reported), then switches all of them at once. Reports which members
  have no server running yet, and warns about any already-running
  server whose `{<repo>.port}` wiring no longer matches (see below).
- `portful task list` lists tasks and their members, marking with `*`
  any task whose members all match the current active worktrees.
- `portful task rm <name>` removes a task.

### How the wiring works

The fixed-port proxy in front of a service re-reads `state.json`
(portful's on-disk record of what's running) on every request, so *that*
part always reflects whichever worktree is currently active, no
restart needed.

A `serve` template's `{<repo>.port}` reference is different: it's
substituted once, into the literal shell command run when that server
starts, so it's fixed for as long as that process keeps running.
Switching `api`'s active worktree doesn't retroactively change what an
already-running `front` process is connected to. It keeps talking to
`api`'s old port until you restart it. This is exactly what `task use`
checks for: if a server is still running with `{<repo>.port}` wiring
that no longer matches, it prints a warning telling you to
`portful stop <repo> && portful serve <repo>` to pick up the new one. A
worktree that was never running in the first place picks up the correct
wiring automatically the first time you `serve` it.

Suppose `front` also has a checked-in `.env` that sets its own
`API_URL`. The `API_URL={api.port}` prefix in the `serve` template
still wins only if your framework's `.env` loader treats already-set
environment variables as authoritative and doesn't overwrite them,
the common default for most dotenv implementations, but worth
confirming once for your stack.

Because the proxy's host:port never changes across a switch, any
cookies your client already holds carry over automatically. Whether the
session they represent stays valid depends on whether the worktrees
involved share a session store (see the shared-dev-database note under
Limitations above).

---

[Japanese](README.ja.md)
