# Development

[portful](../../README.md)

## Development

```sh
npm install
npm test        # node:test; the suite never touches your real config or state
npm run archstrict        # module boundaries and the layer order in archstrict.config.ts
npm run build && npm run test:scenarios   # the nukadoko scenario in features/, against dist/cli.js
```

`npm run test:scenarios` runs the switch this tool exists for as a
[nukadoko](https://github.com/meganemura/nukadoko) scenario: two
worktrees served on their own ports, the proxy on the fixed port, and
`portful use` moving the next request from one to the other. It runs the
built `dist/cli.js` with scratch config and state directories. CI runs the
type check, the tests, `archstrict`, the build, and the scenario on Node 24
and 26.

From a checkout the CLI runs the TypeScript in `src/` directly via tsx,
so an edit takes effect without a build. `npm run build` exists for
publishing alone: tsup bundles `src/cli.ts` and every dependency into a
single `dist/cli.js`, which is the only thing the npm package ships.
`npm run type-check` runs `tsc --noEmit`, and `prepublishOnly` runs the
type check, the tests, and the build in that order. `src/commands/*.ts` hold one subcommand handler each;
`src/proxy.ts` is the reverse-proxy implementation itself
(`src/commands/proxy.ts` is its thin CLI wrapper). `src/portRefs.ts`
resolves `{<repo>.port}` references, `src/tasks.ts` holds the wiring-
mismatch and task-matching logic, and `src/picker.ts` is the worktree
picker shared by `use` and `task add` (the `picker` command, else
auto-detected peco/fzf, else the numbered prompt). `src/overview.ts`
collects the data behind both `status` and `status --json`; `src/mux.ts`
implements the multiplexer adapters `portful ui` opens `serve`/`proxy start`
through; `src/ui/` holds `portful ui`'s row-model, key-dispatch, and
rendering logic (`src/commands/ui.ts` is its thin terminal/event-loop
wrapper). `src/prune.ts` detects state entries left behind by worktrees
that no longer exist, shared by `portful prune`, `portful doctor`'s
state section, and `status`/`ui`'s "(worktree gone)" marker. Runtime
state lives in `$XDG_STATE_HOME/portful/state.json` (default
`~/.local/state/portful/state.json`).

`src/dispatch.ts` holds the reserved command names and the rule that
decides whether a first word is a repo name or a command, kept out of
`src/cli.ts` because that module runs the CLI at import time.
`src/startCommand.ts` finds the `package.json` script and the package
manager for a worktree with no `serve` template. `src/config.ts` merges
the user-level `config.json` with each repo's own `portful.json` and
`package.json` key. `docs/portless-alignment.md` records which parts of
portless's surface this tool adopted, and why `alias` stays unadopted.

---

[Japanese](README.ja.md)
