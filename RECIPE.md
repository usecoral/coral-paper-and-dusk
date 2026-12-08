# Paper and Dusk

Coral's own window that follows the Mac: the Paper theme in Light, Dusk in Dark, with one blue accent for both.

## What it holds

- `layouts/paper-and-dusk.json`, API 2: Coral's own arrangement (the sidebar on the left; the top bar over the canvas and the inspector).
- On the root: `"theme": { "dark": "dusk", "light": "paper" }`, `"colors": { "accent": "#3f7fd8" }`, `"terminal_padding": [10, 8]`.
- The sidebar and the top bar list Coral's own items, as in Coral's default.
- `themes/paper.json` and `themes/dusk.json` beside it (see their recipes for the colors).

## Check

Switch the Mac between Light and Dark: the terminal changes between cream and indigo, and the accent stays the same blue.
