# echo_bot

Smallest possible glicord bot — replies `pong` whenever someone posts
`!ping`. Use it as a template for your own bot, or as a smoke test
when you change something in the parent library.

## Running

From this directory:

```sh
glide fetch                    # resolves the path dep on ../..
$env:DISCORD_TOKEN = "..."     # PowerShell — your bot token
# or, on Linux/macOS:
# export DISCORD_TOKEN=...
glide run
```

The bot requires the `MESSAGE_CONTENT` privileged intent enabled in
the Discord developer portal (it's set in `main.glide` along with
`GUILDS` and `GUILD_MESSAGES`).

## What it shows

- `Shard::connect` + intents bitwise OR
- draining `shard.events` with `if ev.kind.eq(...)` dispatch
- `ev.as_message()` / `ev.as_ready()` typed accessors
- `is_recoverable_close_code` + `reconnect` for the resume loop
- `RestClient::create_message` for outbound REST

## Layout

`glide.glide` declares glicord as a **path** dep against `../..`. Swap
that for a `Dep::git(...)` line if you want to test against a published
revision instead of the in-tree copy.
