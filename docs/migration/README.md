# Migrate from portless

[portful](../../README.md)

## Coming from portless

[portless](https://github.com/vercel-labs/portless) gives each app a
named `.localhost` URL and routes to it by hostname. portful keeps one
fixed port per repo and routes by which worktree is active, re-read on
every request. The two answer different questions, so many people want
both: point a portless alias at portful's fixed port, and the name comes
from portless while the switching comes from portful.

Commands that mean the same thing carry the same name:

| portless | portful |
| --- | --- |
| `portless` | `portful` |
| `portless run` | `portful run` |
| `portless <name> <cmd...>` | `portful <repo> <cmd...>` |
| `portless list` | `portful list` |
| `portless proxy start` / `stop` | `portful proxy start` / `stop` |
| `portless doctor` | `portful doctor` |
| `portless prune` | `portful prune` |
| `portless clean` | `portful clean` |
| `portless trust` | portful uses the certificates that you configure for its proxy |
| `portless hosts sync` / `hosts clean` | portful routes through its configured fixed ports |
| `portless service install` | run `portful proxy start` in a terminal for each proxy |
| `portless proxy start --lan` / `--tailscale` / `--ngrok` | portful binds the loopback addresses only |
| `portless alias <name> <port>` | `portful use <repo>/<worktree>` selects a worktree by name |
| change each portless alias for a multi-repo context | `portful task add` / `task use` stores and selects that context |
| change to the worktree directory and run the command | `portful exec <repo>/<worktree> <cmd...>` |
| use the portless commands for each operation | `portful ui` provides an interactive terminal interface |
| identify the current app from the directory and `portless list` | `portful whoami` reports the current repo and worktree |
| run the app outside portless, on whatever port it binds | `portful serve --direct` binds the fixed port for one run, with no proxy in front |

The extra portless commands install or update machine resources, such as a CA,
host entries, a service, or network exposure. On the portful side, the extra commands pick
the worktree or the multi-repo context to use now, and act inside it.

Config follows the same layout: a `portful.json` in the repo, or a
`"portful"` key in `package.json`, with the same precedence portless
uses. `PORT`, `HOST`, and `PORTFUL_URL` reach the child process, so a
server that already reads `PORT` starts with no template at all.

Four things stay different, deliberately:

- **The address is a port, not a name.** That is the whole point: a
  client that already holds `http://127.0.0.1:3000` keeps working across
  a switch, cookies included.
- **No privileged port, no CA, no `/etc/hosts`.** portful writes to its
  own config and state directories and binds the ports you configure. A
  managed work laptop can run it without an administrator.
- **`proxy start` runs in the foreground.** One tab per proxy keeps the
  request log visible and makes `Ctrl-C` the stop button.
- **`alias` is absent.** In portless it adds another hostname route; here
  it would have to mean "ignore the active worktree", which is a
  different action. `portful <repo> <cmd...>` covers reaching a server
  portful did not start.

Both tools can switch a client to another worktree while its URL and cookies
stay unchanged. With portless, run `portless list`, copy the assigned port from
the 4000-4999 range, then run `portless alias <name> <port> --force`. With
portful, `portful use` accepts the worktree name and resolves its port internally.

---

[Japanese](README.ja.md)
