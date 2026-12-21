# Dark Minimal Revived

A calm, low-contrast dark theme for VS Code: slate-blue surfaces, warm off-white text and a single aqua accent (`#7FE9DE`).

This is a continuation of **Dark Minimal Theme(SM)** by [Siril M Philip](https://github.com/sirilmp). That theme shipped in the [Dark Theme](https://marketplace.visualstudio.com/items?itemName=SIRILMP.dark-theme-sm) extension until version 3.11, which dropped it from the theme list. Dark Minimal Revived keeps the original colors and syntax highlighting as they were, so people who used it can keep using it.

## What's different from the original

- **Same look.** All 162 original UI colors and every syntax highlighting rule are unchanged.
- **Colors for newer VS Code.** The original predates the Modern UI, so VS Code drew parts of it with its default colors. This version adds about 200 of the colors that are new since then: tabs, menus, the command center, quick pick, status bar, notifications, Git decorations, sticky scroll, chat and the Agents window. They all come from the original palette.

## Install

1. Open the Extensions view (`Ctrl+Shift+X`, or `Cmd+Shift+X` on macOS) and search for **Dark Minimal Revived**. You can also run `ext install Diego430.dark-minimal-revived` from Quick Open (`Ctrl+P`).
2. Open the Color Theme picker (`Ctrl+K Ctrl+T`) and choose **Dark Minimal Revived**.

If you still have the original Dark Theme extension installed, you can uninstall it. This extension doesn't depend on it.

## Recommended settings

The theme is tuned for the Modern UI:

```jsonc
"workbench.experimental.modernUI": true,
"window.density.layout": "compact"
```

## Palette

| Role | Color |
| --- | --- |
| Side bar, panels, title and status bars | `#1A1F28` |
| Editor | `#212733` |
| Widgets and pop-ups | `#272D38` |
| Borders and selection | `#343D4A` |
| Text | `#D9D7CE` |
| Muted text | `#738699` |
| Accent | `#7FE9DE` |
| Error | `#F07178` |
| Warning, modified | `#FFD580` |
| Added | `#95E6CB` |

## Feedback

Found a color that looks off, or a part of VS Code the theme misses? [Open an issue](https://github.com/Diego430/dark-minimal-theme/issues). A screenshot and the color id (from **Developer: Inspect Editor Tokens and Scopes**, or the theme color reference) help a lot.

## Credits and license

- Original theme: **Dark Minimal Theme(SM)** by Siril M Philip, from [sirilmp/dark-theme-vscode](https://github.com/sirilmp/dark-theme-vscode), MIT License.
- Dark Minimal Revived is released under the same [MIT License](LICENSE.txt), which keeps the original copyright notice.

This project is not affiliated with or endorsed by the original author.

## Development

`original/` holds the upstream theme file, untouched. `build.js` holds the palette and the added colors, and writes `themes/dark-minimal-color-theme.json`. Upstream colors always win over the added ones.

```sh
node build.js
npx @vscode/vsce package
code --install-extension dark-minimal-revived-1.0.0.vsix
```
