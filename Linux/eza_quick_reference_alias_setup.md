# `eza` Quick Reference & Alias Setup Guide

`eza` is a modern, actively maintained replacement for `ls` that enhances directory listings with color-coding, file icons, Git integration, and built-in tree views.

---

## Quick Reference Guide

| Command / Flag | Description |
| :--- | :--- |
| `eza` | Basic horizontal grid listing (replaces `ls`). |
| `eza -l` | Long vertical list with permissions, file size, modified date, and owner. |
| `eza -la` | Long list including hidden dotfiles (`-a`). |
| `eza --icons` | Displays file and folder icons (requires a Nerd Font in your terminal). |
| `eza --group-directories-first` | Lists all folders at the top before individual files. |
| `eza -l --git` | Adds a Git status column (`M` modified, `N` new, `-` unmodified). |
| `eza --git-ignore` | Hides files and folders ignored by `.gitignore` (such as `node_modules`). |
| `eza --tree --level=2` | Renders a directory tree up to 2 levels deep (replaces `tree -L 2`). |
| `eza -l --sort=modified` | Sorts entries by last modified timestamp (also supports `size`, `name`, `ext`). |

---

## Setting Up Permanent Aliases

### 1. Add Aliases to Your Shell Configuration

In Ubuntu WSL 2 (which uses Bash by default), append your `eza` aliases to `~/.bashrc` (or `~/.zshrc` if you use Zsh).

You can run this one-liner to append them automatically:

```bash
cat << 'EOF' >> ~/.bashrc

# eza (modern ls replacement)
alias ls="eza --icons --group-directories-first"
alias ll="eza -la --icons --git --group-directories-first"
alias lt="eza --tree --level=2 --icons --git-ignore"
alias lta="eza -a --tree --level=2 --icons"
EOF
```

### 2. Reload Your Shell Configuration

Apply the changes to your current terminal session without restarting WSL:

```bash
source ~/.bashrc
```

### 3. Verify the Setup

1. Run `alias ll` to confirm the alias is registered.
2. Run `ls`, `ll`, or `lt` inside a project directory to view the formatted output.

> **Tip (Missing Icons):** If file and folder icons render as empty boxes (`□`) or question marks (`?`), configure your terminal emulator (such as Windows Terminal) to use a **Nerd Font** like `CaskaydiaCove Nerd Font` or `JetBrainsMono Nerd Font`.