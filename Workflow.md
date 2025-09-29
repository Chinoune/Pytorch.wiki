## Créer le projet Github puis le cloner localement avec la commande Bash
git clone https://github.com/<ton-compte>/Pytorch.git

## Dans VS Code, ouvre le dossier Pytorch/ et créer la structure :

Pytorch/
  notebooks/
  scripts/
  data/
  images/
  README.md

Ajoute un fichier .gitignore (par ex. pour ignorer __pycache__/, gros datasets, etc.).

Commit et push.
Utilisation de Colab pour exécuter les notebooks

## Dans ton notebook Colab, tu peux monter le repo GitHub ou utiliser le bouton “Open in Colab” que tu ajoutes dans le README :

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<ton-compte>/Pytorch/blob/main/notebooks/01_tensors_basics.ipynb)

Ainsi tu continues à exécuter le code dans Colab, mais la source reste dans GitHub.

## resumé des commandes GIT
Key idea:

Stage = prepare changes.

Local = your personal copy with commits.

Remote = the shared copy on a server.

Origin = the default label for that remote you used to clone locally

## 🔹 Natural Chronological Order in Daily Work
1. **Start of session:**  
   ```bash
   git fetch origin
   git checkout feature/my-task
   git rebase origin/main   # keep branch up to date
2. **Develop: edit → stage → commit locally.**

3. **Before sharing:**

   ```bash
   git push origin feature/my-task

4. **If the team has pushed new changes while you were working:**

   ```bash
   git fetch origin
   git rebase origin/main   # or: git pull --rebase

5. **Finalize via Pull Request → reviewer merges into main.**

##   Key Points

fetch = see what’s new (safe, no change to your work).

commit = record your own progress locally.

push = publish your commits to the shared remote.

pull = fetch + merge the new shared work into your branch.

rebase = move your local commits on top of the latest base branch for a clean history.



| Category | Command | Description | Notes / Tips |
|----------|---------|-------------|--------------|
| **Setup & Config** | `git --version` | Check installed Git version | Run once to confirm install |
| | `git config --global user.name "Your Name"` | Set your name for commits | Do once per machine |
| | `git config --global user.email "you@example.com"` | Set your email for commits | Must match your GitHub email for contribution stats |
| | `git config --list` | View current Git configuration | Useful to verify setup |
| **Starting a Repo** | `git init` | Initialize a new Git repo in current folder | Used when starting a brand-new project |
| | `git clone <url>` | Clone an existing remote repo | Creates a local copy of a GitHub repo |
| **Basic Workflow** | `git status` | Show changed / untracked files | Run often to see repo state |
| | `git add <file>` | Stage a file for the next commit | Use `git add .` to stage all |
| | `git commit -m "message"` | Save staged changes with a message | Keep messages short & descriptive |
| | `git push origin main` | Upload local commits to the remote `main` branch | Requires remote and permissions |
| | `git pull origin main` | Fetch & merge changes from remote | Keeps your local repo up-to-date |
| **Branching** | `git branch` | List local branches | Current branch is marked with `*` |
| | `git branch <name>` | Create a new branch | Branch for each feature/fix |
| | `git checkout <branch>` | Switch to a branch | Move to another line of development |
| | `git checkout -b <branch>` | Create & switch to new branch | Shortcut for creating a branch |
| | `git merge <branch>` | Merge another branch into current branch | Resolve conflicts if they appear |
| | `git branch -d <branch>` | Delete a local branch | Use after merging |
| **Inspection & History** | `git log` | View full commit history | `--oneline` for compact view |
| | `git diff` | Show unstaged changes | Compare working files with last commit |
| | `git diff --staged` | Show staged changes | Before committing |
| | `git show <commit>` | Display details of a specific commit | Use commit hash |
| **Undo / Reset** | `git restore <file>` | Discard changes in a file (since last commit) | Careful — cannot be undone easily |
| | `git reset <file>` | Unstage a staged file | Does not change file contents |
| | `git reset --hard <commit>` | Reset repo to a previous commit | **Dangerous** — erases history |
| **Remote Management** | `git remote -v` | Show linked remote repositories | Usually `origin` points to GitHub |
| | `git remote add origin <url>` | Link local repo to remote GitHub repo | Needed after `git init` |
| **Tagging & Releases** | `git tag <tag>` | Add a lightweight tag to current commit | Good for marking versions |
| | `git push origin <tag>` | Push a tag to remote | Share tags with collaborators |

# `git rebase origin/main` **vs** `git pull --rebase` — Detailed Guide

## What each command does (in plain terms)
- **`git rebase origin/main`**  
  Replays *your local commits* on top of the latest `origin/main`. You run it **while you are on your feature branch**. It **does not** fetch by itself; you should `git fetch origin` first to ensure `origin/main` is up to date.

- **`git pull --rebase`**  
  A shorthand for **`git fetch` + `git rebase`** against your branch’s upstream (e.g., `origin/feature-x` if you’re on `feature-x`, or `origin/main` if you track main). It **updates your current branch** by rebasing it onto its remote-tracking counterpart **in one command**.

---

## Why rebase? (clean linear history)
- Keeps a **linear** commit history (no merge bubbles).
- Makes `git log --oneline --graph` easier to read.
- Great for **short-lived feature branches** and tidy PRs.

> ⚠️ Rebase **rewrites history** (changes commit IDs). Don’t rebase public/shared branches that teammates already pulled from.

---

## Typical safe workflow with explicit rebase
```bash
# 1) Make sure you have the latest remote refs
git fetch origin

# 2) Switch to your feature branch
git checkout feature/my-task

# 3) Replay your local commits on top of the latest main
git rebase origin/main

# 4) If conflicts happen, resolve files, then:
git add <resolved-files>
git rebase --continue

# (Or abort entirely if needed)
git rebase --abort

# 5) After a successful rebase, push history updates
git push --force-with-lease
```
**Why `--force-with-lease`?** It force-pushes **safely**: it refuses to overwrite remote work if it changed since your last fetch.

---

## Equivalent using `git pull --rebase`
When your feature branch tracks a remote branch (e.g., `origin/feature/my-task`), you can do:
```bash
# From your feature branch
git pull --rebase
# (This runs: fetch + rebase onto your tracked remote)
```
If you want to rebase on `origin/main` instead (to keep your feature in sync with main), explicitly set upstream or run the explicit sequence:
```bash
git fetch origin
git rebase origin/main
```

### Make pull always rebase by default
```bash
git config --global pull.rebase true
# Optional: autosetup rebase when creating tracking branches
git config --global branch.autosetuprebase always
```

---

## Commit graph intuition

Before rebase:
```
origin/main:   A --- B --- C
feature:                 \---- D --- E   (your commits)
```

Run `git fetch origin && git rebase origin/main` on `feature`:
```
origin/main:   A --- B --- C
feature (new):             \---- D' --- E'   (D/E replayed on top of C)
```
After rebase, you **must** update the remote feature branch history:
```bash
git push --force-with-lease
```

---

## Handling conflicts during rebase
1. Git pauses and marks conflicts.
2. Fix files manually.
3. `git add <files>`
4. `git rebase --continue`
5. Repeat if more conflicts.
6. If you’re stuck: `git rebase --abort` (restores branch to pre-rebase state).

**Tip:** Rebase often (small diffs) → fewer conflicts at once.

---

## `rebase` vs `pull --rebase` — when to use which?

| Situation | Prefer |
|---|---|
| You want full control (fetch separately, rebase onto a specific branch like `origin/main`) | `git fetch origin` + `git rebase origin/main` |
| You track a remote branch and just want your local branch rebased quickly | `git pull --rebase` |
| You’re cleaning up commits before a PR (squash, reword) | `git rebase -i <base>` (interactive rebase) |

**Interactive rebase** (local polish before pushing):
```bash
git rebase -i origin/main
# pick / squash / reword commits in your editor
```

---

## Best practices
- **Rebase early and often** on feature branches (keeps conflicts small).
- **Never** rebase a shared/public branch others already pulled from.
- Use **`--force-with-lease`** (not `--force`) after a rebase push.
- Enable **`pull.rebase=true`** for a consistent local workflow.
- Prefer **squash merge** when merging PRs into `main` for clean history.
- If you need to preserve merge structures during rebase, consider:
  ```bash
  git rebase --rebase-merges origin/main
  ```
- If you prefer to avoid history rewrite entirely, use:
  ```bash
  git pull --no-rebase     # or merge `origin/main` into your branch
  ```
  (You’ll get merge commits instead of a linear history.)

---

## Quick decision tree
- **Goal: keep feature up to date with `main` neatly?** → `fetch` + `rebase origin/main`.
- **Goal: just sync with your tracked remote branch?** → `git pull --rebase`.
- **Goal: tidy commits before PR?** → `git rebase -i <base>` then push with `--force-with-lease`.

---

## Summary cheat-sheet
```bash
# Daily sync (explicit & safe)
git fetch origin
git rebase origin/main

# Fast sync to upstream of current branch
git pull --rebase

# After rebase, update remote history safely
git push --force-with-lease

# Conflict management
git rebase --continue
git rebase --abort

# Make pull rebase by default
git config --global pull.rebase true
```
