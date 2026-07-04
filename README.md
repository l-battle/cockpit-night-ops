# Cockpit: Night Ops

A dark VS Code theme styled after a fighter jet cockpit at night.

## Palette

| Role | Color | Cockpit inspiration |
| --- | --- | --- |
| Background | `#0A0E0C` | Instrument panel black |
| Keywords / operators | `#4AF626` | Phosphor HUD green |
| Strings / numbers | `#FFB000` / `#FFC94A` | Amber caution lights |
| Functions / types | `#3BD6E8` / `#7FE9F5` | Cyan multi-function displays |
| Errors / invalid | `#FF453A` | Master warning light |
| Decorators | `#C67FE0` | The one weird purple annunciator |
| Comments | `#4E6055` italic | Dimmed panel lighting |

## Try it

Open this folder in VS Code and press **F5** — an Extension Development Host
window launches with the theme available. Select it via
`Cmd+K Cmd+T` → "Cockpit: Night Ops". Edits to
`themes/cockpit-night-ops-color-theme.json` reload live in that window.

## Install locally

```bash
ln -s "$(pwd)" ~/.vscode/extensions/cockpit-night-ops
```

Then restart VS Code and pick the theme with `Cmd+K Cmd+T`.

## Package / publish

```bash
npx @vscode/vsce package   # produces a .vsix you can share or install
```
