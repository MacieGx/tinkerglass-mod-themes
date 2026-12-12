# Template (`template`)

The smallest useful tinkerglass mod; copy it to start a new one.
Set `platforms` in `mod.json` to the DJI platforms the mod supports, each with a SemVer range of firmware versions.

Copy the template sources (without `.git`) to the platform checkout's
`mods-external/my_mod`, then set the ID in `mod.json` and `TG_MOD("my_mod")`.
From the platform checkout:

```sh
./tg dev build --only=my_mod
./tg dev push my_mod                       # RAM install, gone after a reboot
./tg logs -f --mod my_mod
```

Rules for code that runs inside `dji_glasses` are in the platform's
[mod documentation](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/mods.md).

Its `home` in mod.json gives it a row on the goggles' Home (glyph, the reading while it is not
loaded); `template.c` writes `run/template/status` with `tg_status_store` once it runs, so the row
shows it live. [Home](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/mods.md#home) has the rest: cards, pills, footer
and logs.
