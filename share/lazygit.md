# Lazygit

Git client TUI using Vim motions.

## See also

- [GitHub - jesseduffield/lazygit](https://github.com/jesseduffield/lazygit)
  - [Config.md](https://github.com/jesseduffield/lazygit/blob/master/docs/Config.md)
- [YouTube - The Best Way To Use Git On The Terminal](https://www.youtube.com/watch?v=Ihg37znaiBo)

## Table of contents

- [Install](#install)
- [Configure](#configure)
- [Usage](#usage)
- [Tips](#tips)
  - [Alias](#alias)
  - [VSCode extension](#vscode-extension)

---

## Install

```sh
brew install lazygit git-delta
```

- `git-delta`: Better `git diff`.

---

## Configure

Inside `~/.config/lazygit/config.yml`:

```yml
# yaml-language-server: $schema=https://raw.githubusercontent.com/jesseduffield/lazygit/master/schema/config.json
notARepository: "quit"
gui:
  sidePanelWidth: 0.25
  # 90 degree border corners
  border: single
  showCommandLog: false
  # 7 digits are enough
  commitHashLength: 7
git:
  # fetch but don't fast forward
  autoForwardBranches: none
  # use `git-delta` for diff view
  diffRenderers:
    - command: delta --dark --paging=never
  # log views for all branches
  branchLogs:
    - customLogCommand: git log --graph --all --color=always --abbrev-commit --decorate --date=relative --pretty=medium
    - {}
```

> Above is my personal configuration. Not mandatory.

---

## Usage

아, 귀찮아...

---

## Tips

### Alias

Inside `~/.zshrc`:

```sh
alias lg='lazygit --use-config-file ~/.config/lazygit/config.yml'
```

- Start lazygit with `lg` instead of full `lazygit` command.
- Use config with `--use-config-file` option.

Apply changes to current shell:

```sh
source ~/.zshrc
```

Oneshot command:

```sh
echo "alias lg='lazygit --use-config-file ~/.config/lazygit/config.yml'" >> ~/.zshrc && . ~/.zshrc
```

- `>> ~/.zshrc`: Append stdout to file.
- `&&`: If previous command succeeds run next.
- `.`: Same as `source`.

### VSCode extension

[stefanhaller/vscode-lazygit](https://github.com/stefanhaller/vscode-lazygit):
Lazygit in VSCode tab

- Activate with `Option + Command + G`
