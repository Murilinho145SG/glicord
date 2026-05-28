# glicord

A low-level **core** for talking to Discord, written in [Glide](https://github.com/glide-lang).
glicord ships the raw Gateway + REST plumbing and stops there. Command dispatchers,
slash registries, caches, and other framework features belong in downstream
libraries that depend on this one.

> **Status:** v0.1 — Gateway (single shard) and REST only. Voice, sharding
> manager, and a cache trait are deliberately out of scope until the core
> stabilises.

## Install

Add the dep with the CLI:

```sh
glide add glicord https://github.com/Murilinho145SG/glicord main
```

…or edit your `glide.glide` manifest directly:

```glide
let manifest: Package = Package {
    name: "your_bot",
    // ...
    deps: vec_of(
        Dep::git("glicord", "https://github.com/Murilinho145SG/glicord", "main"),
    ),
};
```

Then `glide fetch` to pull and `import glicord::gateway::*;` in your code.

## Quickstart

```glide
import stdlib::env::*;
import glicord::gateway::*;
import glicord::rest::*;

fn main() -> i32 {
    let token: string = env_get("DISCORD_TOKEN");
    let intents: i32 = Intents::guilds()
                     | Intents::guild_messages()
                     | Intents::message_content();

    let rs: !*Shard = Shard::connect(token, intents);
    if !rs.ok { println!("connect:", rs.err); return 1; }
    let shard: *Shard = rs.val;

    let rest: *RestClient = RestClient::new(token);

    loop {
        let ev: *GatewayEvent = shard.events.recv();
        if ev.kind.eq("__closed__") { break; }
        if ev.kind.eq("MESSAGE_CREATE") {
            // ev.data is the raw JSON payload; pass through model::Message
            // when you want the structured form.
        }
    }
    rest.free();
    return 0;
}
```

## What's in the box

| Module             | What it gives you                                                 |
| ------------------ | ----------------------------------------------------------------- |
| `glicord::model`   | Typed `User` / `Channel` / `Message` / `Ready` with `JsonBind`    |
| `glicord::gateway` | `Shard`, `Intents` bitflags, `OpCode` constants, `GatewayEvent`   |
| `glicord::rest`    | `RestClient` with 429 retry + handful of common routes            |

The Gateway exposes events through a `chan<*GatewayEvent>` so consumers can
drive their own loop instead of registering callbacks. Synthetic event kinds
(`"__hello__"`, `"__closed__"`, `"__reconnect__"`, `"__invalid_session__"`)
surface control frames alongside the real Discord dispatch events.

## What's *not* in the box (and why)

- **Command/slash framework** — opinions about a routing layer change every
  six months; build yours on top.
- **Cache** — different bots want different policies (LRU, TTL, hot keys
  only); glicord stays neutral.
- **Voice** — UDP + opus + DAVE protocol is a substantial second project.
  Planned for after the core stabilises.
- **Sharding manager** — single-shard `Shard::connect` first; a manager that
  honours `max_concurrency` lands next.

## Versioning

Pre-1.0, expect minor versions to break source compatibility. Gateway opcode
constants and event kind strings are considered stable; struct layouts are
not.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). The short version: open an issue
before any non-trivial PR, run `glide check` and `glide lint` on every file
you touch, follow [AGENTS.md](AGENTS.md) for the language conventions.

## License

[MIT](LICENSE).
