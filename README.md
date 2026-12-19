# dotfiles
This repository contains my personal configuration files and scripts for optimizing my development environment. Includes settings for Bash, Vim, ZSH, and more. Easily back up, synchronize, and customize your environment.

## One command (macOS, Fedora and Ubuntu)

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/msprandel/dotfiles/main/bootstrap.sh)
```

Read [`bootstrap.sh`](bootstrap.sh) before you run it. It:

1. **backs up** every config it's about to replace to `~/.dotfiles-backup/<date>/` (nothing is deleted),
2. installs the tools with Homebrew (macOS, installed if missing), `dnf` (Fedora) or `apt` (Ubuntu): zsh, git, gh, tmux or herdr, fzf, zoxide, bat, ripgrep, fd, lazygit, podman (and VS Code, Ghostty + the Hack Nerd Font on a desktop),
3. clones this repo to `~/dotfiles` and links the dev configs (zsh, tmux or herdr, ghostty, kitty, lazygit, yazi, the prompts),
4. asks which **prompt** you want. All three look exactly the same:
   - **Powerlevel10k** (my prompt; on [very limited support](https://github.com/romkatv/powerlevel10k): no new features, most bugs won't be fixed)
   - **Starship** (`.config/starship/starship.toml`)
   - **Oh My Posh** (`.config/oh-my-posh/p10k-pure.omp.toml`)
5. asks for your Git name and email (never stored in this repo),
6. installs the tmux and zsh plugins and makes zsh your shell.

It's safe to run again. Options: `--prompt powerlevel10k|starship|oh-my-posh`, `--editor vscode|neovim|both`, `--multiplexer tmux|herdr|both`, `--name`, `--email`, `--yes` (no questions), `--no-gui`.

### Editor

VS Code is the default editor (`$EDITOR` is `code --wait`, so Git waits until you close the tab). Over SSH or without a desktop, the shell uses Neovim or Vim instead. Your VS Code settings and extensions are not touched.

Neovim and its config (`.config/nvim`) are optional: `--editor neovim` uses Neovim only, `--editor both` installs both and keeps VS Code as the default. The choice is remembered in `~/.local/state/dotfiles/editor`.

### Terminal multiplexer

tmux is the default. [Herdr](https://herdr.dev), a multiplexer built around coding agents, is an optional alternative: `--multiplexer herdr` installs it instead of tmux, `--multiplexer both` installs both. The choice is remembered in `~/.local/state/dotfiles/multiplexer`. Switching never uninstalls the other one.

Start it with `herdr`; <kbd>Ctrl</kbd>+<kbd>b</kbd> (or <kbd>Ctrl</kbd>+<kbd>a</kbd>) is the prefix and prefix + <kbd>q</kbd> detaches. Only `.config/herdr/config.toml` is linked; herdr's sessions stay in `~/.config/herdr`.

### macOS notes

- Apps and packages you already have are kept as they are.
- `podman` needs a VM: `podman machine init && podman machine start`.
- Ghostty's quick terminal (<kbd>Ctrl</kbd>+<kbd>`</kbd>) needs the Accessibility permission in System Settings.
- macOS-only Ghostty settings are in `.config/ghostty/macos.conf`.

Switch prompts later: `echo starship > ~/.local/state/dotfiles/prompt` (or `powerlevel10k`, `oh-my-posh`), then open a new terminal.

## Manual install with GNU Stow

You need Git, fzf, Stow and zsh.

```bash
git clone https://github.com/msprandel/dotfiles.git
cd dotfiles
stow .
```

This links everything, including the desktop configs (Sway, Waybar, Rofi), so it's meant for Linux. On a Mac, use `bootstrap.sh`.

The desktop configs also need: `sway`, `waybar`, `rofi` (the Wayland build; on older Ubuntu/Fedora it is the `rofi-wayland` package), `dunst`, `jq` (the notification center), `swaylock`, `swayidle`, Font Awesome 7 (Waybar and Rofi icons) and, optionally, `playerctl` (the power menu pauses media before suspend).

## Contributing

If you have any suggestions or find any bugs, please open an issue or pull request on GitHub.

## License

This repository is released under the [MIT License](LICENSE).
