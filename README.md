# VS Code Custom Themes

Personal collection of five VS Code color themes. The repository is the source of truth and is linked directly into the local VS Code extensions folder.

| Theme | Type | Editor background | Palette |
| --- | --- | --- | --- |
| **Blue Night (MJY)** | Dark | `#242424` | Cool gray syntax and UI with an azure accent and periwinkle-gray literals, in the editor and terminal |
| **Black Night (MJY)** | Dark | `#242424` | Neutral monochrome with a cyan accent and lavender-gray literals; monochrome + cyan terminal |
| **Blue Light (MJY)** | Light | `#FFFFFF` | Blue roles with muted lavender-gray comments |
| **Gray Light (MJY)** | Light | `#FDFDFD` | Neutral gray scale with bold deep-cyan keywords and lavender-gray literals; matching UI and terminal |
| **Gray Night (MJY)** | Dark | `#242424` | Pure monochrome syntax, UI, and terminal; keywords set apart by bold weight |

Theme definitions live in `themes/`. After changing a theme, run **Developer: Reload Window** in VS Code. The local extension directory should remain symlinked to this repository:

```sh
ln -sfn "$(pwd)" "$HOME/.vscode/extensions/mjy.vscode-custom-themes-0.4.3"
```
