# VS Code Custom Themes

Personal collection of five VS Code color themes. The repository is the source of truth and is linked directly into the local VS Code extensions folder.

| Theme | Type | Editor background | Palette |
| --- | --- | --- | --- |
| **Blue Night (MJY)** | Dark | `#292D36` | Cyan, green, lavender, and gold accents |
| **Black Night (MJY)** | Dark | `#242424` | Mint strings, cyan functions, lavender control flow |
| **Black Night Modern (MJY)** | Dark | `#222222` | Dark Modern inspired colors with mint strings and lavender types |
| **Blue Light (MJY)** | Light | `#FFFFFF` | Blue roles with muted lavender-gray comments |
| **Gray Light (MJY)** | Light | `#FDFDFD` | Purple keywords, blue functions, teal types and constants, green strings, warm-gray comments |

Theme definitions live in `themes/`. After changing a theme, run **Developer: Reload Window** in VS Code. The local extension directory should remain symlinked to this repository:

```sh
ln -sfn "$(pwd)" "$HOME/.vscode/extensions/mjy.vscode-custom-themes-0.4.3"
```
