# Themes

Matching palettes for the tinkerglass console and DJI's stock UI on Goggles 3,
firmware 01.00.1600.

Choose **More → tinkerglass → Mods → Themes → Theme**:

| Theme | Accent | Surfaces |
|---|---|---|
| Original | Each UI's original | Unchanged |
| Tinkerglass | Teal | Blue-green black |
| Ember | Peach | Warm brown-black |
| Ocean | Blue | Navy |
| Violet | Lavender | Purple-black |
| Joshua | Blue violet (`#8A2BE2`) | Deep plum |
| Neon | Electric green (`#18FF62`) | Forest-black |
| Custom | Configurable | Configurable |

The web panel previews the active palette, switches themes, and exposes color
pickers for all 16 palette roles when **Custom** is chosen (stored in
`data/themes/custom.conf`). Changes apply live without restarting the goggles UI.
From the host CLI: `./tg config themes palette=Ember`. Removing the mod or
choosing **Original** restores stock colors cleanly.

Each line in `custom.conf` has the form `role=#RRGGBB`. Missing roles fall back to
the Tinkerglass palette; RGB changes preserve each role's existing opacity
(including translucent dividers). Diagnostic rows and error details retain
protected readable surfaces and inks.

## Rendering

The 16 core palette roles and stock color matches live in [contract.json](contract.json).
When a non-Original palette is active, the mod publishes a `tg_palette_file`
snapshot to `<run>/ui/palette` for the console and recolors DJI's stock Embedded
Wizard primitives/bitmaps in memory on the UI thread; choosing **Original** leaves
both UIs untouched and removes `<run>/ui/palette`.
