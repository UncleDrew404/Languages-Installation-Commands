# GIT

A complete Git guide covering introduction, installation across operating systems (Linux, Windows, macOS/Homebrew), initial configuration, SSH/HTTPS authentication, everyday workflows, branching, merging, rebasing, undoing mistakes, advanced commands, and a quick-reference cheatsheet.

## Table of Contents

1. [Introduction](#introduction)
2. [Installation and Setup](#installation-and-setup)
    - [Windows](#windows)
    - [macOS](#macos)
    - [Linux](#linux)
    - [Initial Configuration](#initial-configuration)
    - [Authentication with SSH and HTTPS](#authentication-with-ssh-and-https)
3. [Creating and Cloning Repositories](#creating-and-cloning-repositories)
4. [Basic Workflow](#basic-workflow)
5. [Inspecting History and Changes](#inspecting-history-and-changes)
6. [Branching and Merging](#branching-and-merging)
7. [Working with Remotes](#working-with-remotes)
8. [Stashing and Cleaning](#stashing-and-cleaning)
9. [Undoing Changes and Recovery](#undoing-changes-and-recovery)
10. [Rebasing, Cherry-Picking, and Tags](#rebasing-cherry-picking-and-tags)
11. [Advanced Git Commands](#advanced-git-commands)
12. [Cheatsheet](#cheatsheet)
13. [Best Practices](#best-practices)

## Introduction

Git is a free and open-source distributed version control system (DVCS) created by Linus Torvalds in 2005 for managing the Linux kernel source code. It tracks changes to files over time, lets multiple developers work in parallel through lightweight branches, and preserves a complete history of every repository locally.

### The Four Areas of Git

Understanding where your files live makes every Git command predictable:

| Area | Description |
|:---|:---|
| Working Directory | Your project folder on disk where you edit files. |
| Staging Area (Index) | A snapshot of changes prepared with `git add` for the next commit. |
| Local Repository (`.git`) | Committed history stored permanently on your machine. |
| Remote Repository | A hosted copy of the repository on platforms like GitHub, GitLab, or Bitbucket. |

### Core Concepts

| Term | Description |
|:---|:---|
| Repository (Repo) | A project directory tracked by Git (contains a hidden `.git` folder). |
| Commit | An immutable snapshot of staged changes with a unique SHA hash, author, timestamp, and message. |
| Branch | A lightweight movable pointer to a commit, allowing isolated feature work. |
| `HEAD` | A pointer to your currently checked-out branch or commit. |
| Remote (`origin`) | A named bookmark to a remote repository URL (`origin` is the default name after cloning). |
| Merge | Combines commit history from one branch into another. |
| Rebase | Replays commits from one branch on top of another base commit for a linear history. |
| Tag | A named reference to a specific commit, usually used for version releases like `v1.0.0`. |

## Installation and Setup

### Windows

#### Official Installer (Recommended)

1. Download Git for Windows from [git-scm.com/download/win](https://git-scm.com/download/win).
2. Run the installer (includes **Git Bash**, **Git GUI**, and **Git Credential Manager**).
3. Recommended defaults:
   - Default branch name: `main`
   - PATH environment: **Git from the command line and also from 3rd-party software**
   - Line endings: **Checkout Windows-style, commit Unix-style line endings** (`core.autocrlf true`)

#### Winget

```powershell
winget install --id Git.Git -e --source winget
```

#### Chocolatey

```powershell
choco install git
```

#### Scoop

```powershell
scoop install git
```

### macOS

#### Homebrew (Recommended)

```bash
brew install git
```

#### Xcode Command Line Tools

macOS ships with a stub that installs Apple's Git via Xcode Command Line Tools:

```bash
xcode-select --install
```

### Linux

#### Ubuntu / Debian

```bash
sudo apt update
sudo apt install git
```

To install the newest Git release on Ubuntu via the official Git PPA:

```bash
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```

#### Fedora / RHEL / Rocky / AlmaLinux

```bash
sudo dnf install git
```

#### Arch Linux / Manjaro

```bash
sudo pacman -S git
```

#### openSUSE

```bash
sudo zypper install git
```

#### Alpine Linux

```bash
apk add git
```

### Verify Installation

```bash
git --version
```

### Initial Configuration

Set your identity once per machine so every commit records your name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Recommended global settings:

```bash
# Use "main" as the default branch for new repositories
git config --global init.defaultBranch main

# Set your preferred editor (example: VS Code)
git config --global core.editor "code --wait"

# Handle line endings cleanly across OSes
git config --global core.autocrlf true   # Windows
git config --global core.autocrlf input  # macOS / Linux

# Rebase by default when pulling (optional, avoids unnecessary merge commits)
git config --global pull.rebase false

# Automatically prune deleted remote-tracking branches on fetch
git config --global fetch.prune true
```

Inspect configuration and where each setting is defined:

```bash
git config --list --show-origin
```

Create helpful shortcuts (aliases):

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate --all"
```

### Authentication with SSH and HTTPS

#### SSH Keys (Recommended for CLI)

1. Generate an Ed25519 SSH key pair:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

2. Start the SSH agent and add your private key:

On Linux / macOS / Git Bash:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

On Windows PowerShell (Run as Administrator once to enable `ssh-agent`):

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

3. Copy your public key (`~/.ssh/id_ed25519.pub`) and add it in your GitHub/GitLab SSH Keys settings:

```bash
cat ~/.ssh/id_ed25519.pub
```

4. Test the connection:

```bash
ssh -T git@github.com
```

#### HTTPS Authentication

When cloning via HTTPS (`https://github.com/user/repo.git`), Git uses **Git Credential Manager** (bundled with Git for Windows and available on macOS/Linux) or you can authenticate using the GitHub CLI:

```bash
gh auth login
```

## Creating and Cloning Repositories

| Command | Description |
|:---|:---|
| `git init` | Initializes a new local Git repository in the current folder. |
| `git init -b main` | Initializes a repository explicitly with `main` as the initial branch. |
| `git clone <url>` | Clones a remote repository into a new folder. |
| `git clone <url> my-folder` | Clones a remote repository into a custom folder name. |
| `git clone -b develop <url>` | Clones and immediately checks out a specific branch. |
| `git clone --depth 1 <url>` | Shallow clone downloading only the latest commit (faster for large repos). |
| `git clone --recurse-submodules <url>` | Clones a repository along with all its submodules. |

## Basic Workflow

### Checking Status and Staging

| Command | Description |
|:---|:---|
| `git status` | Shows branch, staged files, modified files, and untracked files. |
| `git status -s` | Compact short-format status output. |
| `git add file.txt` | Stages a specific file. |
| `git add src/` | Stages all changes inside a directory. |
| `git add .` | Stages all new and modified files in the current directory and subdirectories. |
| `git add -A` | Stages all changes (new, modified, deleted) across the entire repository. |
| `git add -p` | Interactive patch staging — choose individual hunks inside a file to stage. |

### Committing Changes

| Command | Description |
|:---|:---|
| `git commit -m "Add user login"` | Commits staged changes with a message. |
| `git commit` | Opens your configured text editor for a multi-line commit message. |
| `git commit -am "Fix typo"` | Stages and commits all already-tracked modified files (skips untracked files). |
| `git commit --amend -m "New message"` | Replaces the most recent commit message (and includes any newly staged files). |
| `git commit --amend --no-edit` | Adds newly staged files to the last commit without changing its message. |

### Removing and Renaming Files

| Command | Description |
|:---|:---|
| `git rm file.txt` | Deletes a file from disk and stages the deletion. |
| `git rm --cached file.txt` | Stops tracking a file in Git while keeping it on your disk. |
| `git mv old.txt new.txt` | Renames or moves a tracked file and stages the change. |

### Ignoring Files (`.gitignore`)

Create a `.gitignore` file in the repository root to prevent build artifacts, dependencies, and secrets from being tracked:

```gitignore
# Environment variables and secrets
.env
.env.local

# Dependencies
node_modules/
.venv/
__pycache__/

# OS and IDE files
.DS_Store
Thumbs.db
.vscode/
```

If a file was committed before adding it to `.gitignore`, untrack it without deleting the local copy:

```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```

## Inspecting History and Changes

### Viewing Diffs

| Command | Description |
|:---|:---|
| `git diff` | Shows unstaged changes in the working directory. |
| `git diff --staged` | Shows changes staged for the next commit (alias: `--cached`). |
| `git diff HEAD` | Shows both staged and unstaged changes compared to the last commit. |
| `git diff main..feature` | Compares commits between two branches. |
| `git diff --stat` | Shows a summary of modified files and lines added/removed. |

### Viewing Logs and Commit Details

| Command | Description |
|:---|:---|
| `git log` | Full commit history for the current branch. |
| `git log --oneline` | One commit per line with short hash and subject. |
| `git log --oneline --graph --decorate --all` | Visual branch graph of all branches and tags. |
| `git log -n 5` | Shows only the last 5 commits. |
| `git log -p file.txt` | Shows commit history with full patch diffs for a specific file. |
| `git log --stat` | Lists changed files for each commit. |
| `git log --author="Alice"` | Filters commits by author name. |
| `git log --grep="fix"` | Searches commit messages matching a pattern. |
| `git log -S "calculateTax"` | Pickaxe search: finds commits that added or removed a specific string. |
| `git show <commit>` | Displays metadata and full diff for a specific commit. |
| `git blame file.txt` | Shows who last modified each line of a file and in which commit. |
| `git shortlog -sn` | Ranks contributors by commit count. |

## Branching and Merging

### Managing Branches

| Command | Description |
|:---|:---|
| `git branch` | Lists local branches (`*` marks the active branch). |
| `git branch -a` | Lists both local and remote-tracking branches. |
| `git branch -v` | Lists branches with their latest commit hash and message. |
| `git branch feature-auth` | Creates a new branch without switching to it. |
| `git switch feature-auth` | Switches to an existing branch (modern replacement for `checkout`). |
| `git switch -c feature-auth` | Creates and immediately switches to a new branch. |
| `git switch -` | Switches back to the previously active branch. |
| `git checkout -b feature-auth` | Classic syntax to create and switch to a new branch. |
| `git branch -m old-name new-name` | Renames a branch (`git branch -m new-name` renames the current branch). |
| `git branch -d feature-auth` | Safely deletes a merged branch. |
| `git branch -D feature-auth` | Force-deletes a branch even if unmerged. |

### Merging Branches

```bash
# Switch to the target branch and merge the feature branch into it
git switch main
git merge feature-auth
```

Useful merge options:

| Command | Description |
|:---|:---|
| `git merge feature-auth` | Standard merge (fast-forward if possible, otherwise creates a merge commit). |
| `git merge --no-ff feature-auth` | Always creates a merge commit to preserve branch history. |
| `git merge --squash feature-auth` | Combines all changes from `feature-auth` into staged changes without committing yet. |
| `git merge --abort` | Cancels an in-progress merge with conflicts and restores the pre-merge state. |

### Resolving Merge Conflicts

When Git cannot automatically combine edits on the same lines, it marks the file:

```text
<<<<<<< HEAD
const port = 3000;
=======
const port = 8080;
>>>>>>> feature-config
```

Steps to resolve:

1. Run `git status` to see which files have conflicts (`both modified`).
2. Edit each conflicted file, choose the right code, and remove all conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Stage the resolved files and finish the merge:

```bash
git add config.js
git commit
```

## Working with Remotes

| Command | Description |
|:---|:---|
| `git remote -v` | Lists configured remotes and their fetch/push URLs. |
| `git remote add origin <url>` | Links a local repository to a remote named `origin`. |
| `git remote set-url origin <new-url>` | Updates an existing remote URL (for example, switching HTTPS to SSH). |
| `git remote rename origin upstream` | Renames a remote. |
| `git remote remove origin` | Removes a remote link. |
| `git fetch` | Downloads remote commits and branch pointers without modifying local branches. |
| `git fetch --all --prune` | Fetches from all remotes and removes stale remote-tracking branches. |
| `git pull` | Fetches and merges changes from the tracked remote branch. |
| `git pull --rebase` | Fetches and replays local commits on top of remote changes. |
| `git push -u origin main` | Pushes `main` and sets `origin/main` as its upstream tracking branch. |
| `git push` | Pushes commits to the configured upstream branch. |
| `git push --force-with-lease` | Safer force-push that aborts if someone else pushed new commits first. |
| `git push origin --delete feature-auth` | Deletes a branch on the remote repository. |

## Stashing and Cleaning

### Stashing Unfinished Work

Stashing temporarily shelves modified files so you can switch branches cleanly:

| Command | Description |
|:---|:---|
| `git stash` | Stashes tracked modified and staged files. |
| `git stash push -m "WIP navbar"` | Stashes with a descriptive label. |
| `git stash -u` | Includes untracked files in the stash. |
| `git stash list` | Lists all saved stashes (`stash@{0}`, `stash@{1}`, ...). |
| `git stash show -p stash@{0}` | Shows the diff inside a stash. |
| `git stash pop` | Reapplies the latest stash and removes it from the stash list. |
| `git stash apply stash@{1}` | Reapplies a specific stash while keeping it in the stash list. |
| `git stash drop stash@{0}` | Deletes a single stash entry. |
| `git stash clear` | Deletes all stashes permanently. |

### Cleaning Untracked Files

| Command | Description |
|:---|:---|
| `git clean -n` | Dry run: previews which untracked files would be deleted. |
| `git clean -fd` | Permanently deletes untracked files and untracked directories. |
| `git clean -fdx` | Also deletes files ignored by `.gitignore` (use with caution). |

## Undoing Changes and Recovery

Choosing the right undo command:

| Goal | Command | Safe on Shared Branches? |
|:---|:---|:---|
| Discard unstaged edits in a file | `git restore file.txt` | Yes (local only) |
| Unstage a file without losing edits | `git restore --staged file.txt` | Yes (local only) |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` | Only before pushing |
| Undo last commit, keep changes unstaged | `git reset --mixed HEAD~1` | Only before pushing |
| Undo last commit and discard all edits | `git reset --hard HEAD~1` | Only before pushing (destructive) |
| Safely undo a pushed commit | `git revert <commit>` | Yes (creates a new inverse commit) |

### Recovering Lost Commits with `git reflog`

Even after a mistaken `git reset --hard` or deleted branch, Git keeps a local log of `HEAD` movements (typically for 90 days):

```bash
# View recent HEAD positions
git reflog

# Restore a lost commit by creating a branch at its hash or reflog entry
git switch -c recovered-work HEAD@{2}
```

## Rebasing, Cherry-Picking, and Tags

### Rebasing

Replay your feature branch commits onto the latest `main`:

```bash
git switch feature-auth
git fetch origin
git rebase origin/main
```

If conflicts occur during rebase:

```bash
# 1. Resolve conflicts in files
# 2. Stage resolved files
git add <file>
# 3. Continue rebasing
git rebase --continue
# Or cancel the entire rebase:
git rebase --abort
```

Interactive rebase to clean up local commits (squash, reword, reorder, drop) before opening a pull request:

```bash
git rebase -i HEAD~3
```

Common interactive rebase actions:

- `pick` (`p`): Keep the commit as-is.
- `reword` (`r`): Keep changes, edit the commit message.
- `squash` (`s`): Combine into the previous commit and edit the combined message.
- `fixup` (`f`): Combine into the previous commit and discard this commit's message.
- `drop` (`d`): Remove the commit.

### Cherry-Picking

Copy a specific commit from another branch onto your current branch:

```bash
git cherry-pick <commit-hash>

# Apply commit changes to working tree without committing immediately
git cherry-pick -n <commit-hash>
```

### Tags and Releases

| Command | Description |
|:---|:---|
| `git tag` | Lists all tags. |
| `git tag v1.0.0` | Creates a lightweight tag at `HEAD`. |
| `git tag -a v1.0.0 -m "Release 1.0.0"` | Creates an annotated tag with author, date, and message (recommended). |
| `git show v1.0.0` | Shows tag metadata and tagged commit. |
| `git push origin v1.0.0` | Pushes a single tag to `origin`. |
| `git push origin --tags` | Pushes all local tags to `origin`. |
| `git tag -d v1.0.0` | Deletes a local tag. |
| `git push origin --delete v1.0.0` | Deletes a tag on the remote repository. |

## Advanced Git Commands

### Finding Bugs with `git bisect`

Uses binary search across commit history to pinpoint the exact commit that introduced a bug:

```bash
git bisect start
git bisect bad                 # Current commit is broken
git bisect good v1.2.0         # Known working commit or tag
# Git checks out a midpoint commit; test it and mark:
git bisect good                # or: git bisect bad
# Repeat until Git identifies the offending commit, then exit:
git bisect reset
```

### Multiple Working Directories with `git worktree`

Work on two branches simultaneously in separate folders without cloning the repo again or stashing:

```bash
# Create a linked working tree for a hotfix branch
git worktree add ../project-hotfix -b hotfix/login main

# List active worktrees
git worktree list

# Remove the extra worktree when finished
git worktree remove ../project-hotfix
```

### Working with Submodules

```bash
# Add another repository as a submodule
git submodule add <repo-url> libs/shared

# Initialize and download submodules after cloning
git submodule update --init --recursive

# Pull latest changes for all submodules
git submodule update --remote
```

### Signing Commits with SSH

Sign commits so platforms like GitHub mark them as **Verified**:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

## Cheatsheet

### Setup and Creation

| Command | Description |
|:---|:---|
| `git config --global user.name "Name"` | Set global author name. |
| `git config --global user.email "Email"` | Set global author email. |
| `git init` | Start a new local repository. |
| `git clone <url>` | Clone a remote repository. |

### Daily Workflow

| Command | Description |
|:---|:---|
| `git status` | Check repository status. |
| `git add .` | Stage all changes. |
| `git commit -m "message"` | Record a commit. |
| `git diff` | View unstaged changes. |
| `git diff --staged` | View staged changes. |
| `git log --oneline --graph --all` | View compact visual commit history. |

### Branches and Remotes

| Command | Description |
|:---|:---|
| `git branch -a` | List all branches. |
| `git switch -c feature` | Create and switch to a branch. |
| `git switch main` | Switch to `main`. |
| `git merge feature` | Merge `feature` into current branch. |
| `git branch -d feature` | Delete a merged branch. |
| `git fetch --prune` | Download remote updates and clean stale branches. |
| `git pull` | Fetch and integrate remote updates. |
| `git push -u origin feature` | Push branch and set upstream tracking. |

### Stash, Undo, and Recovery

| Command | Description |
|:---|:---|
| `git stash` | Temporarily shelve changes. |
| `git stash pop` | Reapply and delete latest stash. |
| `git restore <file>` | Discard unstaged edits in a file. |
| `git restore --staged <file>` | Unstage a file. |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged. |
| `git revert <commit>` | Safely reverse a pushed commit. |
| `git reflog` | View history of `HEAD` movements for recovery. |

## Best Practices

- Make small, focused commits that represent one logical change each.
- Write clear commit messages in the imperative mood (for example, `Add password reset endpoint` or `Fix null check in billing service`).
- Never commit secrets, API keys, `.env` files, or large build artifacts — configure `.gitignore` before your first commit.
- Never rewrite or force-push history (`rebase`, `reset`, `commit --amend`) on shared branches like `main`; use `git revert` instead.
- Prefer `git push --force-with-lease` over `git push --force` when updating your own rebased feature branch.
- Run `git status` and `git diff --staged` before committing to review exactly what is going into the snapshot.
- Pull or fetch frequently from `main` so merge conflicts stay small and easy to resolve.
- Delete feature branches after they are merged to keep the repository clean.
