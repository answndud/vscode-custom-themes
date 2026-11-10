# Personal workflow

- This repository is a personal VS Code theme extension; it is not intended for publication.
- The repository is the source of truth. Keep `~/.vscode/extensions/mjy.vscode-custom-themes-0.4.3` symlinked to this repository and never edit an installed copy directly.
- Theme changes are applied with **Developer: Reload Window**. Reselect the theme if needed.
- Do not duplicate theme colors in `workbench.colorCustomizations`; those settings override the theme files.
- Keep VS Code's default modern UI and connected-tab settings. Do not patch installed workbench files.
- Do not build VSIX packages or add marketplace and release workflows unless explicitly requested.
- If the symlink is missing, recreate it with `ln -sfn "$(pwd)" "$HOME/.vscode/extensions/mjy.vscode-custom-themes-0.4.3"`.
