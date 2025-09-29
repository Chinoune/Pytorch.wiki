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

3. ** Before sharing:**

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
