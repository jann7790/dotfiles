# dotfiles

My personal dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## 🚀 One-line setup on a new machine

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply https://github.com/jann7790/dotfiles
```

Installs chezmoi and applies all dotfiles in one shot.

## 📦 Managed files

| File | Description |
|------|-------------|
| `~/.claude/settings.json` | Claude Code settings |
| `~/.inputrc` | Readline keybindings (↑↓ history search) |

## 🔄 Daily workflow

```bash
# Edit a dotfile
chezmoi edit ~/.inputrc

# Apply changes to home directory
chezmoi apply

# Push to GitHub
chezmoi cd
git add . && git commit -m "update" && git push
```

## 📋 Useful commands

| Command | Description |
|---------|-------------|
| `chezmoi add <file>` | Track a new file |
| `chezmoi edit <file>` | Edit a tracked file |
| `chezmoi apply` | Apply repo → home |
| `chezmoi diff` | Show pending changes |
| `chezmoi update` | Pull from GitHub and apply |
