# MyLinuxConfig

A personal Vim, Bash, and Linux desktop configuration.

## Setup

Install the required tools:

```bash
sudo apt update
sudo apt install vim git curl
```

Clone the repository and run the setup script:

```bash
cd ~
git clone https://github.com/dtisoy/MyLinuxConfig.git
cd MyLinuxConfig
chmod +x setup.sh
./setup.sh
```

`setup.sh` expects the repository to be at `~/MyLinuxConfig`. It creates Vim directories, installs vim-plug, links the Vim configuration, and configures an Oh My Posh theme.

> Back up existing Vim or Bash configuration before running the script. It may replace `~/.vimrc` with a symbolic link and append theme initialization to `~/.bashrc`.

After setup:

```bash
exec bash
vim
```

Then run `:PlugInstall` inside Vim.

## Configuration

- [`myVim/.vimrc`](myVim/.vimrc) — Vim options, Gruvbox colorscheme, and cursor behavior.
- [`myVim/.vim/config_files/plugins.vim`](myVim/.vim/config_files/plugins.vim) — vim-plug plugins.
- [`myVim/.vim/config_files/shortcuts.vim`](myVim/.vim/config_files/shortcuts.vim) — custom Vim shortcuts.
- [`myBash/.bashrc`](myBash/.bashrc) — Bash prompt, history, and completion settings.
- [`myBash/.bash_aliases`](myBash/.bash_aliases) — Git and Python aliases.

### Bash aliases

| Alias | Purpose |
|---|---|
| `ggl` | Show a compact Git commit graph |
| `gpo` | Push the current branch and set upstream |
| `gcm` | Commit with a message |
| `gc` | Commit changes |
| `gs` | Show Git status |
| `gm` | Merge a branch |
| `gwt` | Manage Git worktrees |
| `gplo` | Pull from origin |
| `pserver` | Start a local Python HTTP server |
| `pfr` | Write installed Python packages to `requirements.txt` |

## Vim

The space bar is the leader key.

- `jj` — exit insert mode
- `F6` — open a terminal pane
- `Ctrl+s` — save from insert or visual mode
- `Ctrl+n` — open NERDTree
- `Ctrl+t` — toggle NERDTree
- `Ctrl+f` — find the current file in NERDTree
- `<Leader>w` — save
- `<Leader>q` — quit
- `<Leader>Q` — quit without saving

## Desktop notes

These shortcuts are specific to my Xubuntu/Linux Lite setup:

| Shortcut | Action |
|---|---|
| `Alt+Backspace` | Delete window |
| `Super+Up` | Maximize window |
| `Shift+Alt+PageDown` | Lower window |
| `Ctrl+Alt+Left` / `Right` | Move workspace |
| `Super+Left` / `Right` | Tile window |
| `Ctrl+Alt+PageUp` / `PageDown` | Move to left/right workspace |
