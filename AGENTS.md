# Dark Minimal Revived

Personal VS Code color theme. It is a fork of "Dark Minimal Theme(SM)" from the `sirilmp.dark-theme-sm` extension (MIT, Siril M Philip). Upstream dropped Dark Minimal from the theme list in 3.11.x, although the JSON file still ships, so the theme is no longer maintained there. The goal is to keep it as it was and add the colors newer VS Code reads (Modern UI, chat, agents), which the upstream theme never defined.

## Files

- `original/dark-minimal-theme-color-theme.json`: upstream theme, untouched. Don't edit it.
- `build.js`: the palette (`p`) and the `added` color map. It writes `themes/dark-minimal-color-theme.json`. Upstream colors always override `added`, so the original look is preserved. Change colors here, never in the generated file.
- `package.json`: an extension that contributes the theme only, with no code. Published on the VS Code Marketplace as `Diego430.dark-minimal-revived`.
- `icon.svg`: icon source ("Rinascita"). `icon.png` is the 128px export the Marketplace shows; the SVG stays out of the package.
- `README.md`: the public Marketplace page, with credits to the original theme.
- `LICENSE.txt`: MIT, with the upstream copyright line (Siril M Philip, 2022) and Diego430's (2026). Keep both.

## Build and release

```sh
node build.js
npx @vscode/vsce package
```

To release, bump `version` in `package.json`, rebuild and repackage, then upload the `.vsix` by hand at marketplace.visualstudio.com/manage (publisher `Diego430` → the extension → Update). There's no publish token, so `vsce publish` doesn't work. Tag each release (`vX.Y.Z`) and push the tag.

To try a build locally before releasing: `code --install-extension dark-minimal-revived-<version>.vsix --profile <name>`, then reload the window.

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

- 1.0.0 is published on the Marketplace and tagged `v1.0.0`. The README has no screenshot yet.
- VS Code 1.151.1. The remaining profiles are Default, React, ReactNative Expo, VUE and the built-in Agents. The theme is installed and active in all of them except Agents, and `sirilmp.dark-theme-sm` is uninstalled everywhere. Default and React also have `workbench.experimental.modernUI: true` and `window.density.layout: "compact"`.
- The 198 added keys are the keys built-in `2026-dark.json` ("VS Code Dark") defines and upstream lacks. To check coverage again after a VS Code update, diff the color keys of the generated theme against `<VS Code install>/resources/app/extensions/theme-defaults/themes/2026-dark.json`, following its `include` chain.
- Not reviewed on screen yet. The added colors for tabs, menus, the command center, chat and agents are a first pass that need checking visually with the Modern UI on.
- Git repository on `main`, pushed to the public GitHub repo `Diego430/dark-minimal-theme`.
