# dotfiles

My personal dotfiles managed with chezmoi.

## Prerequisites

- [chezmoi](https://www.chezmoi.io/) — `brew install chezmoi` / `mise use chezmoi`
- [mise](https://mise.jdx.dev/) — the toolchain manager for everything else:
  ```sh
  curl https://mise.run | sh
  ```
  This installs to `~/.local/bin/mise`, which `dot_zprofile.tmpl` activates unconditionally on every platform.

## Platforms

- **macOS**: Homebrew supplements mise for GUI-adjacent things. The `dot_brewleaves` file contains the Homebrew packages; to install them:
  ```sh
  xargs brew install < .brewleaves
  ```
  macOS-only paths (brew shellenv, `/Applications/*`, ffmpeg build flags, postgres) are gated behind `{{ if eq .chezmoi.os "darwin" }}` blocks in the `.tmpl` files.

- **Linux**: no Homebrew. mise handles the tools; anything still missing will be sorted out when onboarding the first Linux machine.

## Oh My Tmux
Install oh my tmux using the following:

```sh
curl -fsSL "https://github.com/gpakosz/.tmux/raw/refs/heads/master/install.sh#$(date +%s)" | bash
```

This will create `$HOME/.config/tmux/tmux.conf.local` for you to overwrite.
