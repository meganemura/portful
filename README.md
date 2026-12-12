# portful

[![npm version](https://img.shields.io/npm/v/portful?logo=npm)](https://www.npmjs.com/package/portful)

Git worktrees let you develop several branches in parallel, but the
client that talks to your server (say, a frontend dev server) still hits
a single port, so every switch means stopping the running server and
starting it again from another worktree. `portful` removes that
restart: each worktree keeps its own backend server (say, a Rails app)
warm on its own port, and a small reverse proxy on the fixed port
forwards to whichever worktree is currently "active." Switching takes
effect on the very next request: no restarting the client, no editing
`.env`, no `cd`.

The name answers [portless](https://portless.sh/), which replaces port
numbers with named `.localhost` URLs. Ports are the subject here. One
port stays fixed for every client, and one more port runs behind it for
each worktree. portful borrows portless's commands and config layout
wherever the two tools do the same thing, so a portless user can read
this one without a second manual. See
[Coming from portless](https://github.com/meganemura/portful/blob/main/docs/migration/README.md#coming-from-portless).

Directory-scoped tools like direnv or shell aliases only affect processes
you start *afterwards*. They cannot re-point a client that is already
running. Redirecting that already-running client is the case portful
exists for.

- Start this worktree's server: `portful` (or `portful run`)
- Start a named worktree's server: `portful serve api/feature-x`
- Flip which worktree the proxy points at: `portful use`
- See where each fixed port currently goes: `portful list`
- Run one-off commands inside a worktree without `cd`-ing there: `portful exec`

- [Migrate from portless](https://github.com/meganemura/portful/blob/main/docs/migration/README.md)
- [Configure services](https://github.com/meganemura/portful/blob/main/docs/configuration/README.md)
- [Command reference](https://github.com/meganemura/portful/blob/main/docs/commands/README.md)
- [Shell completion, panes, herdr and tasks](https://github.com/meganemura/portful/blob/main/docs/integrations/README.md)
- [Development](https://github.com/meganemura/portful/blob/main/docs/development/README.md)

## When you don't need this

- You're not using git worktrees at all, so there's nothing here for you.
- Your client can be restarted cheaply, or already re-reads its target
  from an env var/config file. Just point it at the new port directly.
- You only ever run one worktree's server at a time: plain `cd` and
  start/stop already does the job.

## Requirements

- Node.js 24 or newer (developed on Node 26)
- macOS or Linux, since portful relies on POSIX `sh` and process groups,
  and uses `lsof` to diagnose port conflicts
- `git` (worktrees are enumerated with `git worktree list`)
- A picker ([peco](https://github.com/peco/peco) or
  [fzf](https://github.com/junegunn/fzf)) is optional; whichever is on
  your `PATH` is used for worktree selection, with a numbered prompt as
  the fallback

## Install

```sh
npm install -g portful
```

The published package is a single bundled file with no dependencies of
its own, so the install adds one package and nothing else.

To work on portful from a checkout instead:

```sh
git clone https://github.com/meganemura/portful.git
cd portful
npm install
./bin/portful.js <command>
```

That entry point runs the TypeScript in `src/` through
[tsx](https://github.com/privatenumber/tsx), so an edit takes effect on
the next command with no build in between. `npm link` puts it on your
`PATH` under the name `portful`.

## Quick start

```sh
# 1. Register the repo, once per machine: which repos exist and where they are
mkdir -p ~/.config/portful
cat > ~/.config/portful/config.json <<'JSON'
{ "repos": { "api": { "path": "~/work/api" } } }
JSON

# 2. Give the repo its ports. This file lives in the checkout, so committing
#    it hands the same setup to every contributor.
cat > ~/work/api/portful.json <<'JSON'
{
  "fixedPort": 3000,
  "portRange": [3101, 3199],
  "serve": "bundle exec rails s -p {port}"
}
JSON

# 3. Warm one server per worktree: one terminal tab each, in the foreground
portful serve api/feature-x
portful serve api/feature-y      # in another tab

# 4. Put the proxy on the fixed port (another tab, also foreground)
portful proxy start api

# 5. Flip the fixed port between worktrees at will
portful use api                  # opens the picker; applies on the next request
```

A server that reads the `PORT` environment variable needs no `serve` line
at all. Drop it, and `portful` run from inside a worktree starts that
project's own `dev` script with `PORT` already set.

The same flow as a diagram (the second request lands on feature-y
without anything being restarted):

```mermaid
sequenceDiagram
    participant C as client (always :3000)
    participant P as portful proxy (:3000)
    participant X as api/feature-x (:3101)
    participant Y as api/feature-y (:3102)
    Note over X,Y: both kept running by portful serve
    C->>P: GET /todos
    P->>X: forward (active: feature-x)
    Note over C,Y: $ portful use api/feature-y (flips the active pointer)
    C->>P: GET /todos
    P->>Y: forward (active is re-read on every request)
```

The diagram shows ordinary HTTP requests; a WebSocket connection is
routed once, when it is opened (see Limitations).

The proxy is opt-in: when it isn't running, nothing occupies
`fixedPort`, and every other command keeps working the same way.

## Limitations and troubleshooting

Start with `portful doctor`: it's a quick, read-only pass over config,
ports, and state that catches most of what's below on its own.

- **WebSockets route on connect, not on switch.** An Upgrade request
  (Rails ActionCable, Vite/webpack HMR) is forwarded to whichever
  worktree is active at the moment it's opened, but an already-open
  connection doesn't move if `use` changes the active worktree
  afterward: only the next new connection picks it up. In practice
  this is rarely noticeable: ActionCable and HMR clients reconnect on
  their own, and land on the new worktree the moment they do. The 101
  handshake response is relayed as-is, so it does not carry an
  `X-Portful-Worktree` header the way ordinary HTTP responses do.
- **`status` reports process liveness, not reachability.** A server
  that failed to bind where portful expected (wrong port flag, wrong
  interface) still shows as running while the proxy answers 502. When
  `status` and reality disagree, `lsof -i :<port>` tells you who is
  actually listening.
- **Port probes can still be fooled.** The free-port check binds the
  IPv4 and IPv6 wildcard addresses, which catches a foreign process
  regardless of which interface it's on. What remains is the narrow
  window between that check and the new server's own bind: a sticky
  port stolen there can still make it die instantly with `EADDRINUSE`.
  If a server exits right within a couple of seconds of `portful serve`,
  the hint printed tells you whether the assigned port is now held by
  another process (per `lsof`) or whether this looks like the usual
  missing-`.env` / missing-`node_modules` case.
- **`stop` waits up to 2 seconds, then gives up loudly.** It sends
  `SIGTERM` and polls for the process to actually exit; if it's still
  alive after 2 seconds (traps `SIGTERM`, or is just shutting down
  slowly), its entry is deliberately kept: you'll keep seeing it in
  `portful status`, and `stop` exits `1` with a warning rather than
  silently pretending it worked.
- **Worktrees usually share a dev database.** Running branches with
  diverging migrations against the same database can break one of them;
  consider per-worktree database names if you switch heavily.
- **The proxy never verifies a backend's TLS certificate.** With
  `https.backend` set to `true`, requests to the worktree server go
  out over https, but certificate verification is deliberately skipped:
  mkcert's local CA isn't in Node's trust store, and this is loopback-only
  development traffic, so the friction of verifying it isn't worth it.
- **The `http://`/`https://` scheme in a `serve` template's
  `{<repo>.port}` reference is your responsibility.** portful substitutes
  only the port number; whether `API_URL=http://127.0.0.1:{api.port}`
  should actually read `https://` depends on how you set up `api`'s own
  `https` object, and portful has no way to check that for you.

## License

MIT: see [LICENSE](LICENSE).

---

[Japanese](README.ja.md)
