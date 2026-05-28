# Contributing to glicord

Thanks for considering a contribution. glicord is a small, opinionated core
library — the bar for additions is "does the Discord protocol require this,
or can it live in a downstream framework?". If it's the latter, please open
an issue first so we can discuss whether to land it here or point you at the
right place.

## Ground rules

- **Open an issue before any non-trivial PR.** A 10-minute discussion saves
  hours of rework if your design and ours diverge.
- **Stay in scope.** Core means Gateway, REST, and the typed model layer.
  Command frameworks, caches, plugin systems, and CLI tooling belong in
  downstream libraries. Voice and sharding-manager work is on the roadmap
  but coordinate before starting.
- **Keep the public surface small.** Every `pub` item is a long-term
  commitment. If you only need it inside a module, leave it unexported.

## Development setup

You need a working [Glide](https://github.com/glide-lang) toolchain. Once it
is on `PATH`:

```sh
glide check src/glicord.glide src/glicord/model.glide \
            src/glicord/gateway.glide src/glicord/rest.glide
glide lint  src/glicord.glide src/glicord/model.glide \
            src/glicord/gateway.glide src/glicord/rest.glide
```

Both commands must exit clean (`ok` / `0 errors, 0 warnings`) before you
push. CI mirrors this exactly.

### About `glide fmt`

`glide fmt --write` currently performs a handful of semantic-changing
rewrites — most notably it turns `spawn_thread` into `spawn`, which would
stall the M:N scheduler on the gateway's blocking TLS reads. **Do not run
`glide fmt --write` blindly on this repo.** If you do, double-check the diff
before committing.

## Language conventions

Read [`AGENTS.md`](AGENTS.md) — every contributor (human or AI) is expected
to follow it. Highlights:

- `!T` / `?T` for errors and options; never throw / catch.
- String comparison uses `s.eq(other)`, not `==`.
- `m.lock(); defer m.unlock();` immediately, every time.
- `spawn_thread` for code paths that touch sync I/O (TLS reads, file reads).
- Allocate with `malloc(sizeof(T)) as *T` and pair with a `defer free(...)`
  unless ownership transfers (e.g. into a struct field).

## Commits

Atomic, one logical change per commit. Conventional Commits–style prefixes
(`feat`, `fix`, `docs`, `chore`, `refactor`, `test`) are preferred but not
enforced; clarity beats convention. Don't add `Co-authored-by:` trailers
unless you actually pair-coded with the named person on that specific
commit.

Commit messages should explain **why**, not restate the diff. A reviewer
reading `git log` six months from now should understand the motivation
without opening the patch.

## Pull requests

- One feature or fix per PR. If you find a drive-by cleanup while working,
  send it as a separate PR.
- Reference the issue: `Closes #42`. If there is no issue, write a short
  problem statement at the top of the PR body.
- Include a `## Test plan` section. For glicord this usually means:
  - which `glide check` / `glide lint` invocations you ran;
  - a manual smoke test against a real bot token if your change touches the
    wire format (Gateway IDENTIFY/RESUME, REST endpoints).

## Security

If you discover something that could compromise bots using glicord (token
leakage, predictable nonces, TLS misuse, etc.), do **not** open a public
issue. Email the maintainer instead — contact details on the GitHub
profile.

## Code of conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
