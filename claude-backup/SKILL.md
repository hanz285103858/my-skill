---
name: claude-backup
description: One-click backup of all user-developed skills and global Claude Code settings, managed by git. Use this skill whenever the user mentions backing up Claude config, saving skills, exporting settings, or wants a versioned snapshot of their Claude Code customization. Also trigger on "backup", "save my skills", "export config", "backup claude", or any mention of preserving/restoring Claude configuration.
---

# Claude Backup

Back up all user-developed skills and global Claude Code configuration files into a git-managed repository, providing versioned snapshots that can be restored at any time.

## What gets backed up

| Source | Description |
|--------|-------------|
| `~/.claude/skills/` | All user-developed skills (each skill folder with SKILL.md and bundled resources) |
| `~/.claude/settings.json` | Global settings (env vars, hooks, enabled plugins, etc.) |
| `~/.claude/settings.local.json` | Local settings overrides |
| `~/.claude/keybindings.json` | Custom keybindings (if exists) |

## Backup location

All backups go into `~/.claude/backup-repo/`, a git repository that stores the mirrored file structure. This directory is separate from `~/.claude/backups/` (which Claude Code uses internally for session snapshots).

## Procedure

### Step 1: Initialize the backup repo (first run only)

If `~/.claude/backup-repo/` does not exist or is not a git repo:

```bash
mkdir -p ~/.claude/backup-repo
cd ~/.claude/backup-repo
git init
```

### Step 2: Sync files

Copy the source files into the backup repo, preserving directory structure:

```bash
BACKUP_DIR="$HOME/.claude/backup-repo"

# Sync user-developed skills (rsync preserves structure, deletes removed skills)
rsync -a --delete "$HOME/.claude/skills/" "$BACKUP_DIR/skills/"

# Sync global settings
cp "$HOME/.claude/settings.json" "$BACKUP_DIR/settings.json"
cp "$HOME/.claude/settings.local.json" "$BACKUP_DIR/settings.local.json"

# Sync keybindings if exists
if [ -f "$HOME/.claude/keybindings.json" ]; then
  cp "$HOME/.claude/keybindings.json" "$BACKUP_DIR/keybindings.json"
fi
```

The `rsync --delete` ensures that skills removed from the source are also removed from the backup, keeping the mirror accurate.

### Step 3: Commit

```bash
cd "$BACKUP_DIR"
git add -A

# Check if there are changes to commit
if git diff --cached --quiet; then
  echo "No changes to back up."
else
  TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
  SKILL_COUNT=$(find "$BACKUP_DIR/skills/" -mindepth 1 -maxdepth 1 -type d 2>/dev/null | wc -l)
  git commit -m "backup: $TIMESTAMP ($SKILL_COUNT skills)"
  echo "Backup committed: $TIMESTAMP"
fi
```

### Step 4: Report status

After the commit, show the user a summary:

```
Backup complete.
- Skills backed up: <count> (<list names>)
- Settings: settings.json, settings.local.json
- Total commits in repo: <git log --oneline | wc -l>
```

Also show `git log --oneline -5` so the user can see recent backup history.

## Restoring from backup

If the user asks to restore, reverse the sync direction:

```bash
BACKUP_DIR="$HOME/.claude/backup-repo"

# Restore skills
rsync -a --delete "$BACKUP_DIR/skills/" "$HOME/.claude/skills/"

# Restore settings
cp "$BACKUP_DIR/settings.json" "$HOME/.claude/settings.json"
cp "$BACKUP_DIR/settings.local.json" "$HOME/.claude/settings.local.json"

# Restore keybindings if exists
if [ -f "$BACKUP_DIR/keybindings.json" ]; then
  cp "$BACKUP_DIR/keybindings.json" "$HOME/.claude/keybindings.json"
fi
```

Warn the user before restoring: this overwrites current files. Suggest they run a backup first to save the current state.

## Listing backups

Show backup history with `git log`:

```bash
cd ~/.claude/backup-repo
git log --oneline --date=short --format="%h %ad %s"
```

To inspect what changed in a specific backup: `git show <hash> --stat`.
To diff between two backups: `git diff <hash1> <hash2>`.

## Pushing to remote (optional)

If the user wants off-machine backup, help them add a remote:

```bash
cd ~/.claude/backup-repo
git remote add origin <user-provided-url>
git push -u origin main
```

After that, each backup commit can be pushed with `git push`.
