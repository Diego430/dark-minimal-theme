# Dark Minimal Revived

Personal VS Code color theme. It is a fork of "Dark Minimal Theme(SM)" from the `sirilmp.dark-theme-sm` extension (MIT, Siril M Philip). Upstream dropped Dark Minimal from the theme list in 3.11.x, although the JSON file still ships, so the theme is no longer maintained there. The goal is to keep it as it was and add the colors newer VS Code reads (Modern UI, chat, agents), which the upstream theme never defined.

## Files

- `original/dark-minimal-theme-color-theme.json`: upstream theme, untouched. Don't edit it.
- `build.js`: the palette (`p`) and the `added` color map. It writes `themes/dark-minimal-color-theme.json`. Upstream colors always override `added`, so the original look is preserved. Change colors here, never in the generated file.
- `package.json`: an extension that contributes the theme only, with no code. Publisher is `diego-local` and it isn't published anywhere.
- `LICENSE.txt`: upstream MIT license. Keep it.

## Build and install

```sh
node build.js
npx @vscode/vsce package --allow-missing-repository
code --install-extension dark-minimal-revived-1.0.0.vsix --profile React
```

Bump `version` in `package.json` before repackaging so VS Code picks up the update. Then reload the window.

## Palette

| Role | Color |
| --- | --- |
| Shadow | `#11141A` |
| Chrome (sidebar, panels, title and status bars) | `#1A1F28` |
| Editor | `#212733` |
| Widgets | `#272D38` |
| Hover | `#303540` |
| Borders and selection | `#343D4A` |
| Faint | `#3D4752` |
| Text | `#D9D7CE` |
| Muted text | `#738699` |
| Dim text | `#516170` |
| Accent | `#7FE9DE` |
| Red | `#F07178` |
| Yellow | `#FFD580` |
| Green | `#95E6CB` |

The editor is lighter than the chrome, which is the opposite of VS Code's own dark themes. Tabs follow this: the active tab uses the editor color and inactive tabs use the chrome color.

## Status (2026-12-21)

- VS Code 1.151.1. The theme is installed and active in the **React** profile, which also has `workbench.experimental.modernUI: true` and `window.density.layout: "compact"`. `sirilmp.dark-theme-sm` was uninstalled from React only, since other profiles may still use it.
- The 198 added keys are the keys built-in `2026-dark.json` ("VS Code Dark") defines and upstream lacks. To check coverage again after a VS Code update, diff the color keys of the generated theme against `<VS Code install>/resources/app/extensions/theme-defaults/themes/2026-dark.json`, following its `include` chain.
- Not reviewed on screen yet. The added colors for tabs, menus, the command center, chat and agents are a first pass that need checking visually with the Modern UI on.
- Git repository on `main`, pushed to the private GitHub repo `Diego430/dark-minimal-theme`.
