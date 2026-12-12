# Configure services

[portful](../../README.md)

## Configuration

Config lives at two levels, the way portless splits its own.

**The user-level file** is `$XDG_CONFIG_HOME/portful/config.json`,
falling back to `~/.config/portful/config.json`. It registers which repos
exist and where their checkouts are, which no file inside a repo can
state about itself:

```json
{
  "repos": {
    "api":   { "path": "~/work/api" },
    "front": { "path": "~/work/front" }
  },
  "picker": { "command": "fzf --height 40% --reverse" }
}
```

**The repo-level file** is `portful.json` at the repo's main checkout, or
a `"portful"` key in its `package.json`. It carries what belongs to the
project:

```json
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "serve": "bundle exec rails s -p {port}"
}
```

Precedence is one rule: the user-level entry wins over both repo-level
sources, and the `package.json` key wins over `portful.json`, matching
portless. Your machine beats the repo's suggestion, because ports are
allocated per machine.

### Keys

- `path` (user level only) points at the repo's main checkout and
  supports `~` expansion. portful does not create worktrees. Add them
  yourself with `git worktree add`; everything `git worktree list`
  reports (including the main checkout) becomes selectable.
- `fixedPort` is the port other services always talk to.
- `portRange` is `[min, max]`, the ports handed out to individual
  worktrees.
- `serve` is optional. When set, it is run with `sh -c`, with `{port}`
  substituted for the port assigned to that worktree, so env-var prefixes
  work too (`"serve": "PORT={port} bin/dev"`). A `serve` that is set must
  contain the literal `{port}`: without it the server binds whatever port
  your framework defaults to, while `status` and the proxy keep believing
  it is on the assigned one.
- `script` names the `package.json` script to run when `serve` is absent,
  defaulting to `dev`. The package manager comes from the lockfile in the
  worktree: `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, then
  `package-lock.json`, falling back to npm.
- `serve` can also reference another registered repo's port with
  `{<repo>.port}`. A `front` template of
  `"API_URL=http://127.0.0.1:{api.port} PORT={port} npm run dev"` resolves
  `{api.port}` to whatever port `api`'s active worktree is using,
  allocating one if it doesn't have one yet. This is what lets multiple
  repos' worktrees stay wired together; see Tasks below for the full
  workflow.
- `name`, if you set it in `portful.json`, must match the name the repo
  is registered under. A mismatch fails config loading, naming both.

Every server portful starts receives `PORT`, `HOST`, and `PORTFUL_URL`
in its environment. `PORTFUL_URL` is the fixed-port address clients use,
not the worktree's own port.

Each worktree that ever gets a `portful serve` keeps the same port across
restarts (a "sticky" assignment), unless portful finds the port occupied
at assignment time, in which case the next free port in `portRange` is
used. The occupancy check has limits (see Limitations).

Ports are checked for collisions across repos when the config loads: two
repos can't share a `fixedPort`, their `portRange`s can't overlap, and no
repo's `fixedPort` may fall inside any repo's `portRange` (including its
own). Each of these fails config loading immediately, naming the repos
involved.

### https

A repo can carry an optional `https` object, for worktree servers that
already run with a mkcert (or similar) certificate:

```json
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "https": {
    "cert": "~/certs/localhost.pem",
    "key": "~/certs/localhost-key.pem",
    "backend": true
  }
}
```

- `cert`/`key` TLS-terminate the fixed-port listener itself. A mkcert-issued
  pair for `localhost`/`127.0.0.1` can usually be pointed at directly, since
  it's the same certificate the worktree servers already trust. They must be
  set together, or both left out entirely; either path not existing or not
  being readable fails config loading immediately, and both paths support
  `~` expansion the same way `path` does.
- `backend` (default `false`) makes the proxy talk to the worktree's own
  server over https instead of http, for setups where the backend itself
  terminates TLS. It's independent of `cert`/`key`: a plain-http listener
  can forward to an https backend, and a TLS-terminating listener can
  forward to a plain-http backend, in any combination.
- With no `https` object at all, the proxy stays plain http in, plain
  http out.

portful generates no certificate authority and touches no system trust
store. Point it at a pair you already have.

### Picker

The picker `use` and `task add` open for worktree selection comes from
the user-level `picker` object shown above. Any command that reads
candidate lines from stdin and prints the selected line to stdout works.
When unset, peco and then fzf are auto-detected, falling back to a plain
numbered prompt.

If the config file is missing, `portful` prints a sample and exits.

---

[Japanese](README.ja.md)
