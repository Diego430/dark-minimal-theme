# Dark Minimal Revived

Personal fork of "Dark Minimal Theme(SM)" by Siril M Philip (MIT, see LICENSE.txt), which was dropped from the `sirilmp.dark-theme-sm` extension in 3.11.x.

`original/` holds the untouched upstream theme. `build.js` adds the colors newer VS Code reads (Modern UI, chat, agents, tabs, menus) from the same palette and writes `themes/dark-minimal-color-theme.json`. Upstream colors always win over the added ones.

Rebuild and install:

```sh
node build.js
npx @vscode/vsce package --allow-missing-repository
code --install-extension dark-minimal-revived-1.0.0.vsix --profile React
```
