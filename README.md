# Git Complete Reference Guide

> Every Command You Need — From Basics to Advanced · For GitHub Repositories

[![Git](https://img.shields.io/badge/Git-Reference-F05032?logo=git&logoColor=white)](https://git-scm.com/doc)
[![GitHub](https://img.shields.io/badge/GitHub-Workflows-181717?logo=github&logoColor=white)](https://docs.github.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Table of Contents

1. [Introduction to Git](#1-introduction-to-git)
2. [Setup & Configuration](#2-setup--configuration)
   - [Installing Git](#21-installing-git)
   - [Initial Configuration](#22-initial-configuration)
   - [Custom Aliases](#23-custom-aliases)
3. [Core Workflow Commands](#3-core-workflow-commands)
   - [Initializing & Cloning](#31-initializing--cloning)
   - [Staging & Committing](#32-staging--committing)
   - [Viewing History & Diffs](#33-viewing-history--diffs)
4. [Branching & Merging](#4-branching--merging)
   - [Branch Management](#41-branch-management)
   - [Switching Branches](#42-switching-branches)
   - [Merging](#43-merging)
5. [Working with Remotes](#5-working-with-remotes)
   - [Remote Management](#51-remote-management)
   - [Fetch, Pull & Push](#52-fetch-pull--push)
   - [Reset to Remote State](#53-reset-to-remote-state)
6. [Undoing Changes](#6-undoing-changes)
   - [Reset](#61-reset)
   - [Revert (Safe Undo)](#62-revert-safe-undo)
   - [Restore & Checkout](#63-restore--checkout)
7. [Stashing](#7-stashing)
8. [Rebasing](#8-rebasing)
   - [Basic Rebase](#81-basic-rebase)
   - [Interactive Rebase](#82-interactive-rebase)
9. [Advanced Commands](#9-advanced-commands)
   - [Cherry-pick](#91-cherry-pick)
   - [Bisect (Bug Hunting)](#92-bisect-bug-hunting)
   - [Clean](#93-clean)
   - [Tags](#94-tags)
   - [Submodules](#95-submodules)
10. [GitHub Workflows](#10-github-workflows)
    - [SSH Key Setup](#101-ssh-key-setup)
    - [Standard Feature Branch Workflow](#102-standard-feature-branch-workflow)
    - [Syncing a Fork](#103-syncing-a-fork)
11. [.gitignore](#11-gitignore)
12. [Quick Reference Cheat Sheet](#12-quick-reference-cheat-sheet)

---

## 1. Introduction to Git

Git is a distributed version control system that tracks changes to files over time, enabling collaboration across teams. Unlike centralized version control systems, every Git repository is a full copy of the project history — so every developer works with the complete codebase locally.

**Key Concepts:**

| Term | Definition |
|------|-----------|
| **Repository (repo)** | The project folder tracked by Git |
| **Commit** | A snapshot of changes |
| **Branch** | A parallel line of development |
| **Remote** | A version of the repo hosted elsewhere (e.g., GitHub) |

---

## 2. Setup & Configuration

### 2.1 Installing Git

| Command | Description |
|---------|-------------|
| `git --version` | Check if Git is installed and see its version |

Download from [https://git-scm.com/downloads](https://git-scm.com/downloads) for Windows/macOS, or install via your package manager on Linux:

```bash
# Ubuntu / Debian
sudo apt install git

# Fedora
sudo dnf install git

# macOS (Homebrew)
brew install git
```

---

### 2.2 Initial Configuration

Before making any commits, configure your identity. This information is embedded in every commit you create.

```bash
# Set your name and email globally
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set preferred editor (VS Code example)
git config --global core.editor 'code --wait'

# View all config settings
git config --list

# View a specific setting
git config user.name
```

---

### 2.3 Custom Aliases

`git config --global alias.` lets you create shortcuts for frequently used commands, saving time on repetitive typing.

```bash
# Create alias: 'git st' instead of 'git status'
git config --global alias.st status

# Create alias: 'git co' instead of 'git checkout'
git config --global alias.co checkout

# Create alias: 'git lg' for a pretty log graph
git config --global alias.lg "log --graph --oneline --decorate --all"

# Create alias: 'git last' to see the last commit
git config --global alias.last "log -1 HEAD"

# Use the aliases
git st          # same as: git status
git co main     # same as: git checkout main
git lg          # pretty commit history
```

---

## 3. Core Workflow Commands

### 3.1 Initializing & Cloning

| Command | Description |
|---------|-------------|
| `git init` | Initialize a new Git repository in the current directory |
| `git init <directory>` | Create a new repo in a specific folder |
| `git clone <url>` | Clone a remote repository to your local machine |
| `git clone <url> <dir>` | Clone into a specific directory name |
| `git clone --depth 1 <url>` | Shallow clone — only the latest snapshot (faster for CI) |

```bash
# Initialize a new project
mkdir my-project && cd my-project
git init

# Clone an existing GitHub repo
git clone https://github.com/user/repo.git

# Clone into a custom folder name
git clone https://github.com/user/repo.git my-folder
```

---

### 3.2 Staging & Committing

Git uses a two-step commit process: you first **stage** (add to the index) files you want to include, then **commit** the staged snapshot.

| Command | Description |
|---------|-------------|
| `git status` | Show working tree status — staged, unstaged, and untracked files |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changes in the current directory |
| `git add -p` | Interactively stage chunks (hunks) of changes |
| `git commit -m "msg"` | Commit staged changes with an inline message |
| `git commit` | Open editor to write a detailed commit message |
| `git commit -am "msg"` | Stage all tracked files AND commit in one step |
| `git commit --amend` | Modify the most recent commit (message or content) |

```bash
# Standard workflow
git status                          # see what changed
git add index.html                  # stage one file
git add src/                        # stage a directory
git add .                           # stage everything
git commit -m "feat: add login page"

# Shortcut: stage tracked files + commit in one command
git commit -am "fix: correct typo in README"

# Amend the last commit — change message only
git commit --amend -m "fix: correct typo in README (updated)"

# Amend the last commit — add a forgotten file
git add forgotten-file.js
git commit --amend --no-edit        # keeps the original message
```

> ⚠️ **Warning:** `git commit --amend` rewrites history. If you've already pushed, you'll need `git push --force`. Never amend commits that teammates have already pulled.

---

### 3.3 Viewing History & Diffs

| Command | Description |
|---------|-------------|
| `git log` | Full commit history with author, date, and message |
| `git log --oneline` | Compact one-line history |
| `git log --graph --oneline --decorate` | Visual branch graph in the terminal |
| `git log -n 5` | Show only the last 5 commits |
| `git log --author="Name"` | Filter commits by author |
| `git log --since="2 weeks ago"` | Filter commits by date range |
| `git log -- <file>` | Show history for a specific file |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes (ready to commit) |
| `git diff <branch1> <branch2>` | Compare two branches |
| `git show <commit>` | Show details and diff of a specific commit |
| `git blame <file>` | Show who last modified each line of a file |

```bash
# The most useful log command — pretty graph
git log --graph --oneline --decorate --all

# Filter by author and date
git log --author="Alice" --since="1 month ago" --oneline

# Show what changed in the last commit
git show HEAD

# Who wrote line 42 in app.js?
git blame app.js

# Compare your branch with main
git diff main..my-feature
```

---

## 4. Branching & Merging

### 4.1 Branch Management

| Command | Description |
|---------|-------------|
| `git branch` | List all local branches (* marks current) |
| `git branch -a` | List all branches including remote tracking branches |
| `git branch <name>` | Create a new branch (does not switch to it) |
| `git branch -d <name>` | Delete a merged branch safely |
| `git branch -D <name>` | Force-delete a branch (even if unmerged) |
| `git branch -m <newname>` | Rename the current branch |
| `git branch -m <old> <new>` | Rename a specific branch |

```bash
# List all branches
git branch -a

# Create and switch to a new feature branch
git checkout -b feature/login

# or with modern Git:
git switch -c feature/login

# Rename 'master' to 'main'
git branch -m master main

# Delete a feature branch after merging
git branch -d feature/login

# Force delete (unmerged branch)
git branch -D feature/experiment
```

---

### 4.2 Switching Branches

| Command | Description |
|---------|-------------|
| `git checkout <branch>` | Switch to an existing branch |
| `git checkout -b <branch>` | Create and switch to a new branch |
| `git checkout -` | Switch back to the previously active branch instantly |
| `git switch <branch>` | Modern command to switch branches (Git 2.23+) |
| `git switch -c <branch>` | Create and switch (modern syntax) |

```bash
# Switch to main
git checkout main

# Quickly toggle between two branches
git checkout feature/login
# ...do some work...
git checkout -          # back to main instantly
git checkout -          # back to feature/login

# Modern syntax (Git 2.23+)
git switch main
git switch -c feature/new-idea
```

---

### 4.3 Merging

| Command | Description |
|---------|-------------|
| `git merge <branch>` | Merge a branch into the current branch |
| `git merge --no-ff <branch>` | Force a merge commit (preserves branch history) |
| `git merge --squash <branch>` | Squash all branch commits into one before merging |
| `git merge --abort` | Abort an in-progress merge |
| `git mergetool` | Open a visual merge conflict resolution tool |

```bash
# Merge feature into main
git checkout main
git merge feature/login

# Merge with explicit merge commit
git merge --no-ff feature/login -m "Merge feature/login"

# Squash all feature commits into one
git merge --squash feature/login
git commit -m "feat: complete login feature"

# If merge conflict occurs:
# 1. Edit the conflicted files
# 2. git add <resolved-file>
# 3. git commit
# Or abort entirely:
git merge --abort
```

---

## 5. Working with Remotes

### 5.1 Remote Management

| Command | Description |
|---------|-------------|
| `git remote -v` | List all remotes with their URLs |
| `git remote add <name> <url>` | Add a new remote (usually 'origin') |
| `git remote remove <name>` | Remove a remote |
| `git remote rename <old> <new>` | Rename a remote |
| `git remote set-url <name> <url>` | Change the URL of an existing remote |

```bash
# Add origin (first time pushing to GitHub)
git remote add origin https://github.com/user/repo.git

# Check remotes
git remote -v

# Change remote URL (e.g., switch to SSH)
git remote set-url origin git@github.com:user/repo.git
```

---

### 5.2 Fetch, Pull & Push

| Command | Description |
|---------|-------------|
| `git fetch` | Download remote changes without merging |
| `git fetch --all` | Fetch from all remotes |
| `git pull` | Fetch + merge remote changes into current branch |
| `git pull --rebase` | Fetch + rebase instead of merge (cleaner history) |
| `git push` | Push commits to the tracked remote branch |
| `git push -u origin <branch>` | Push and set upstream tracking (first push) |
| `git push --force` | Force-push, overwriting remote history |
| `git push --force-with-lease` | Force-push only if no one else pushed (safer) |
| `git push origin --delete <branch>` | Delete a remote branch |

```bash
# First-time push: set upstream
git push -u origin main

# Regular push after that
git push

# Force push after amending or rebasing
git push --force

# Safer force push (fails if others pushed)
git push --force-with-lease

# Delete a remote branch
git push origin --delete feature/old-branch
```

> 💡 **Tip:** Use `--force-with-lease` instead of `--force` when possible. It refuses to overwrite remote commits that you haven't seen yet, preventing accidental data loss in team settings.

---

### 5.3 Reset to Remote State

To completely discard local changes and reset your branch to exactly match the remote, use `git fetch` followed by `git reset --hard`:

```bash
# Fetch latest remote state
git fetch origin

# Hard reset local branch to match remote
git reset --hard origin/main

# Remove all untracked files after reset
git clean -fd
```

> ⚠️ **Warning:** `git reset --hard` destroys all local uncommitted changes permanently. Make sure you've stashed or committed anything you want to keep.

---

## 6. Undoing Changes

### 6.1 Reset

| Command | Description |
|---------|-------------|
| `git reset HEAD <file>` | Unstage a file (keep changes in working dir) |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --mixed HEAD~1` | Undo last commit, keep changes unstaged (default) |
| `git reset --hard HEAD~1` | Undo last commit, discard changes permanently |
| `git reset --hard <commit>` | Reset to a specific commit hash |

```bash
# Unstage a file you accidentally added
git reset HEAD index.html

# Undo last commit but keep your changes staged
git reset --soft HEAD~1

# Undo last 3 commits and discard all changes
git reset --hard HEAD~3

# Reset to a specific commit
git reset --hard a3f8c12
```

---

### 6.2 Revert (Safe Undo)

`git revert` creates a new commit that inverts the changes from a previous commit. Unlike `reset`, revert is **safe for shared branches** because it doesn't rewrite history.

| Command | Description |
|---------|-------------|
| `git revert <commit>` | Create an undo-commit for a specific commit |
| `git revert HEAD` | Revert the most recent commit |
| `git revert HEAD~3..HEAD` | Revert the last 3 commits |
| `git revert --no-commit <commit>` | Stage the revert without committing |

```bash
# Revert the last commit (creates a new commit)
git revert HEAD

# Revert a specific commit by hash
git revert a3f8c12

# Revert multiple commits (newest first)
git revert HEAD~2..HEAD

# Revert without auto-committing (review first)
git revert --no-commit a3f8c12
git status                                      # check the staged revert
git commit -m "revert: undo broken payment changes"
```

---

### 6.3 Restore & Checkout

| Command | Description |
|---------|-------------|
| `git restore <file>` | Discard unstaged changes in a file (Git 2.23+) |
| `git restore --staged <file>` | Unstage a file (Git 2.23+) |
| `git checkout -- <file>` | Discard changes to a file (older syntax) |
| `git checkout <commit> -- <file>` | Restore a file from a specific commit |

```bash
# Discard all changes to a file
git restore index.html

# Unstage a file
git restore --staged index.html

# Recover a deleted file from last commit
git checkout HEAD -- deleted-file.js

# Get a specific file version from a commit
git checkout a3f8c12 -- src/app.js
```

---

## 7. Stashing

`git stash` temporarily shelves (stashes) changes in your working directory so you can switch context without committing incomplete work. Your changes are saved on a stack and can be reapplied later.

| Command | Description |
|---------|-------------|
| `git stash` | Stash all staged and unstaged changes |
| `git stash save "message"` | Stash with a descriptive label |
| `git stash list` | List all stashes on the stack |
| `git stash pop` | Apply the most recent stash and remove it from stack |
| `git stash apply` | Apply the most recent stash but keep it on stack |
| `git stash apply stash@{2}` | Apply a specific stash by index |
| `git stash drop stash@{1}` | Delete a specific stash |
| `git stash clear` | Delete all stashes |
| `git stash branch <branch>` | Create a branch from a stash |
| `git stash -u` | Stash including untracked files |

```bash
# Stash current work-in-progress
git stash

# Stash with a meaningful name
git stash save "half-finished login form"

# See all stashes
git stash list
# Output:
# stash@{0}: On main: half-finished login form
# stash@{1}: WIP on feature: abc123 quick fix

# Apply and remove the latest stash
git stash pop

# Apply a specific stash (keep it on the stack)
git stash apply stash@{1}

# Apply latest stash but keep it saved
git stash apply

# Create a branch from a stash
git stash branch fix/emergency-patch stash@{0}
```

> 💡 **Tip:** `git stash pop` = `git stash apply` + `git stash drop`. Use `pop` when you're done with the stash; use `apply` when you might need to apply it to multiple branches.

---

## 8. Rebasing

### 8.1 Basic Rebase

Rebasing replays your commits on top of another base commit, producing a linear history. It's an alternative to merging.

| Command | Description |
|---------|-------------|
| `git rebase <branch>` | Rebase current branch on top of another branch |
| `git rebase --continue` | Continue rebase after resolving conflicts |
| `git rebase --abort` | Abort the rebase and return to original state |
| `git rebase --skip` | Skip the current conflicting commit |

```bash
# Rebase feature branch on top of main
git checkout feature/login
git rebase main

# If conflict occurs:
# 1. Resolve the conflict in editor
git add <resolved-file>
git rebase --continue

# or skip this commit's changes:
git rebase --skip

# or give up entirely:
git rebase --abort
```

---

### 8.2 Interactive Rebase

`git rebase -i` (interactive rebase) opens an editor where you can reorder, squash, edit, or drop commits before they become part of the permanent history. Ideal for cleaning up messy work-in-progress commits before submitting a PR.

| Command | Description |
|---------|-------------|
| `git rebase -i HEAD~3` | Interactively rebase the last 3 commits |
| `git rebase -i <commit>` | Rebase from a specific commit onwards |
| `git rebase -i --autosquash` | Auto-apply `fixup!` and `squash!` commits |

**Interactive rebase commands** (used in the editor that opens):

| Command | Description |
|---------|-------------|
| `pick` | Keep the commit as-is |
| `reword (r)` | Keep commit but edit its message |
| `edit (e)` | Pause rebase to amend the commit |
| `squash (s)` | Merge into previous commit, combining messages |
| `fixup (f)` | Merge into previous commit, discard this message |
| `drop (d)` | Remove the commit entirely |

```bash
# Squash the last 4 commits into one
git rebase -i HEAD~4

# In the editor that opens:
pick   a1b2c3 feat: add user model
squash d4e5f6 wip: user validation
squash 7g8h9i wip: fix typo
squash 0j1k2l wip: tests

# Git will then prompt for the combined commit message

# --- Using autosquash ---
# While working, create a fixup commit:
git commit -m "fixup! feat: add user model"

# Later, autosquash will automatically organize it:
git rebase -i --autosquash HEAD~5
```

> ⚠️ **Warning:** Never rebase commits that have been pushed to a shared remote branch. Only rebase local commits or branches only you are working on.

---

## 9. Advanced Commands

### 9.1 Cherry-pick

Apply a specific commit from one branch to another without merging the whole branch.

| Command | Description |
|---------|-------------|
| `git cherry-pick <commit>` | Apply a single commit to the current branch |
| `git cherry-pick A..B` | Apply a range of commits |
| `git cherry-pick --no-commit <commit>` | Apply changes without auto-committing |

```bash
# Apply a specific commit (e.g., a hotfix) to main
git checkout main
git cherry-pick a3f8c12

# Cherry-pick a range of commits
git cherry-pick abc123..def456
```

---

### 9.2 Bisect (Bug Hunting)

`git bisect` performs an automated binary search through your commit history to find the exact commit that introduced a bug. It cuts the search space in half with each step.

| Command | Description |
|---------|-------------|
| `git bisect start` | Begin the bisect session |
| `git bisect bad` | Mark the current commit as buggy |
| `git bisect good <commit>` | Mark a known-good commit |
| `git bisect good` | Mark the current commit as working |
| `git bisect bad` | Mark the current commit as broken |
| `git bisect reset` | End the bisect session and return to HEAD |
| `git bisect run <script>` | Automate bisect with a test script |

```bash
# Start bisecting
git bisect start

# Mark current HEAD as broken
git bisect bad

# Mark a known-good commit (e.g., a tag or hash)
git bisect good v1.4.0

# Git checks out the midpoint commit
# Test if the bug exists, then:
git bisect good    # this commit is fine
# or:
git bisect bad     # this commit has the bug

# Repeat until Git identifies the culprit commit

# Automate with a test script (0 = good, 1 = bad)
git bisect run npm test

# Always reset when done
git bisect reset
```

---

### 9.3 Clean

`git clean` removes untracked files from your working directory. Useful for cleaning up build artifacts, log files, or generated files that are not tracked by Git.

| Command | Description |
|---------|-------------|
| `git clean -n` | Dry run — show what would be deleted (no actual deletion) |
| `git clean -f` | Delete untracked files |
| `git clean -fd` | Delete untracked files and directories |
| `git clean -fdx` | Delete untracked files, directories, and ignored files |
| `git clean -fX` | Delete ONLY ignored files (e.g., build output) |

```bash
# Always preview first!
git clean -n

# Remove untracked files
git clean -f

# Remove untracked files and folders
git clean -fd

# Remove everything including .gitignored files
git clean -fdx

# Remove only build artifacts (.gitignored files)
git clean -fX
```

> ⚠️ **Warning:** Always run `git clean -n` (dry run) before `git clean -f`. There is no undo — deleted files cannot be recovered from Git.

---

### 9.4 Tags

| Command | Description |
|---------|-------------|
| `git tag` | List all tags |
| `git tag <name>` | Create a lightweight tag at HEAD |
| `git tag -a <name> -m "msg"` | Create an annotated tag with a message |
| `git tag -a <name> <commit>` | Tag a specific past commit |
| `git push origin <tag>` | Push a specific tag to remote |
| `git push origin --tags` | Push all tags to remote |
| `git tag -d <name>` | Delete a local tag |
| `git push origin --delete <tag>` | Delete a remote tag |

```bash
# Tag a release
git tag -a v2.0.0 -m "Version 2.0.0 — stable release"

# Push the tag to GitHub
git push origin v2.0.0

# Tag a past commit
git tag -a v1.9.9 a3f8c12 -m "Retroactive patch tag"
```

---

### 9.5 Submodules

| Command | Description |
|---------|-------------|
| `git submodule add <url>` | Add a repository as a submodule |
| `git submodule init` | Initialize submodule configuration |
| `git submodule update` | Fetch and checkout submodules |
| `git submodule update --init --recursive` | Init and update all nested submodules |
| `git submodule foreach git pull` | Pull latest for all submodules |

```bash
# Add an external library as a submodule
git submodule add https://github.com/lib/lib.git libs/lib

# After cloning a project with submodules:
git submodule update --init --recursive
```

---

## 10. GitHub Workflows

### 10.1 SSH Key Setup

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "you@example.com"

# Add to SSH agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copy public key (then add to GitHub → Settings → SSH Keys)
cat ~/.ssh/id_ed25519.pub

# Test connection
ssh -T git@github.com
```

---

### 10.2 Standard Feature Branch Workflow

```bash
# 1. Start from an up-to-date main
git checkout main
git pull origin main

# 2. Create a feature branch
git checkout -b feature/user-auth

# 3. Work and commit
git add .
git commit -m "feat: implement JWT authentication"

# 4. Push and open PR
git push -u origin feature/user-auth
# Open a Pull Request on GitHub

# 5. After PR is merged, clean up
git checkout main
git pull origin main
git branch -d feature/user-auth
```

---

### 10.3 Syncing a Fork

```bash
# Add the original repository as 'upstream'
git remote add upstream https://github.com/original/repo.git

# Fetch upstream changes
git fetch upstream

# Merge upstream/main into your local main
git checkout main
git merge upstream/main

# Push the updated main to your fork
git push origin main
```

---

## 11. .gitignore

The `.gitignore` file tells Git which files and directories to ignore — never tracking them in version control. Common examples include build artifacts, dependency folders, environment files, and logs.

```gitignore
# .gitignore example

# Dependencies
node_modules/
vendor/

# Build output
dist/
build/
*.o
*.class

# Environment & secrets
.env
.env.local
*.pem

# OS files
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/

# Logs
*.log
logs/
```

| Command | Description |
|---------|-------------|
| `git rm --cached <file>` | Stop tracking a file that was already committed |
| `git check-ignore -v <file>` | Debug which .gitignore rule is ignoring a file |

```bash
# If you accidentally committed .env and want to remove it
git rm --cached .env
git commit -m "chore: untrack .env file"

# Find out why a file is being ignored
git check-ignore -v build/output.js
```

---

## 12. Quick Reference Cheat Sheet

| Command | Description |
|---------|-------------|
| `git init` | Initialize a new repo |
| `git clone <url>` | Clone a remote repo |
| `git status` | Check working tree status |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Commit with message |
| `git commit -am "msg"` | Stage tracked files + commit |
| `git commit --amend` | Edit the last commit |
| `git push` | Push to remote |
| `git push -u origin <branch>` | Push + set upstream |
| `git push --force` | Force overwrite remote |
| `git push --force-with-lease` | Safe force push |
| `git pull` | Fetch + merge |
| `git pull --rebase` | Fetch + rebase |
| `git fetch origin` | Download remote changes |
| `git reset --hard origin/main` | Reset local to remote state |
| `git checkout -b <name>` | Create + switch branch |
| `git checkout -` | Switch to previous branch |
| `git branch -m <name>` | Rename current branch |
| `git merge <branch>` | Merge a branch |
| `git rebase <branch>` | Rebase on a branch |
| `git rebase -i HEAD~N` | Interactive rebase last N commits |
| `git revert <commit>` | Safe undo (new commit) |
| `git reset --hard HEAD~1` | Undo last commit (destructive) |
| `git stash` | Stash changes |
| `git stash pop` | Apply + remove top stash |
| `git stash save "msg"` | Named stash |
| `git stash list` | List stashes |
| `git stash apply` | Apply without removing |
| `git log --graph --oneline --decorate` | Visual commit history |
| `git bisect start/good/bad` | Binary search for bugs |
| `git cherry-pick <commit>` | Apply specific commit |
| `git clean -fd` | Remove untracked files/dirs |
| `git config --global alias.<x>` | Create a command alias |
| `git tag -a v1.0 -m "msg"` | Create annotated tag |
| `git submodule update --init` | Init and fetch submodules |

---

*Happy committing!*

**Further reading:**
- Official Git docs: [https://git-scm.com/doc](https://git-scm.com/doc)
- GitHub docs: [https://docs.github.com](https://docs.github.com)
