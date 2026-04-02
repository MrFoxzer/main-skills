---
name: git-cleanup
description: Clean up git branches, stale worktrees, and repo maintenance. Use when tidying up git history or managing branches.
---

# Git Cleanup & Maintenance

## 1. Branch Cleanup

- List all local branches: `git branch`
- List merged branches: `git branch --merged main`
- Delete merged local branches (except main): `git branch --merged main | grep -v 'main' | xargs git branch -d`
- List remote branches: `git branch -r`
- Prune stale remote refs: `git remote prune origin`

## 2. Worktree Cleanup

- List worktrees: `git worktree list`
- Remove stale worktrees: `git worktree prune`
- Remove specific worktree: `git worktree remove <path>`

## 3. Repo Health

- Check repo size: `git count-objects -vH`
- Find large files: `git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | sort -k3 -n -r | head -20`
- Verify integrity: `git fsck`

## 4. Safe Operations

- Always confirm with user before deleting branches
- Never force-delete (`-D`) without explicit permission
- Never rewrite history on shared branches
- Always check if branches have unmerged work before deleting

## 5. Stale File Cleanup

- Find untracked files: `git status --short`
- List ignored files: `git status --ignored`
- DO NOT run `git clean` without explicit user approval

## Output

Report what was cleaned up, what was skipped (and why), and current repo status after cleanup.
