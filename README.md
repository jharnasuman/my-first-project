# my-first-projectGitHub Step‑by‑Step (Bangla + English)

A practical, copy‑paste friendly guide to get you from zero → pushing code → collaboration → Pages website.


---

0) Prerequisites

A GitHub account → https://github.com (free)

A terminal/command prompt



---

1) Sign up & basic profile

1. Go to github.com → Sign up


2. Verify email → set public display name, bio, optional avatar




---

2) Install Git

Windows: Download & install → https://git-scm.com/download/win  (accept defaults)

macOS: In Terminal:

xcode-select --install   # if prompted
brew install git         # if you use Homebrew

Linux (Debian/Ubuntu):

sudo apt update && sudo apt install -y git

Verify:

git --version


---

3) Configure Git (one time)

git config --global user.name "Your Name"
git config --global user.email "you@example.com"
# Optional: set default branch name to main
git config --global init.defaultBranch main

SSH (recommended) or HTTPS (simpler) — choose one below.


---

4) Create a new repository (on GitHub)

1. Top‑right + → New repository


2. Name: my-first-project


3. Public/Private → tick Add a README (optional)


4. Create repository



Copy the repo URL you’ll see (HTTPS or SSH).


---

5) Start a local project & first commit

# create a folder and enter it
mkdir my-first-project && cd my-first-project

git init

echo "# My First Project" > README.md

echo -e "node_modules\n.env\n_pycache_/\n.DS_Store" > .gitignore

# stage everything, then commit
git add .
git commit -m "chore: initial commit"


---

6) Connect to GitHub & push

Option A — HTTPS (simple)

git remote add origin https://github.com/<username>/my-first-project.git
git push -u origin main

> First time, GitHub may ask for a Personal Access Token (PAT) instead of password:
Settings → Developer settings → Personal access tokens (classic) → Generate → scopes: repo → copy & use as password.



Option B — SSH (recommended after setup)

1. Generate a key (press Enter for defaults):



ssh-keygen -t ed25519 -C "you@example.com"

2. Start agent & add key:



eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

3. Copy public key & add to GitHub → Settings → SSH and GPG keys → New SSH key:



cat ~/.ssh/id_ed25519.pub

4. Use SSH remote:



git remote add origin git@github.com:<username>/my-first-project.git
git push -u origin main


---

7) Daily workflow (solo)

# see what changed
git status
# stage files
git add <file>   # or: git add .
# commit with a clear message
git commit -m "feat: add navbar and hero section"
# sync with GitHub
git pull --rebase
git push


---

8) Branching & Pull Requests (team‑friendly)

# create and switch to a new branch
git checkout -b feature/navbar
# work, then commit
# push the branch
git push -u origin feature/navbar

Now open the repo on GitHub → Compare & pull request → add description → Create PR → get review → Merge → optionally Delete branch.


---

9) Clone an existing repo

git clone https://github.com/<owner>/<repo>.git
cd <repo>

If you forked:

# add upstream to sync with original project
git remote add upstream https://github.com/<original-owner>/<repo>.git
# update local default branch
git checkout main
git fetch upstream
git rebase upstream/main


---

10) Publish a website with GitHub Pages (free)

Simple (root site):

1. Repo name → <username>.github.io


2. Add index.html to the root


3. Repo → Settings → Pages → Source: Deploy from a branch → Branch: main → / (root) → Save
Your site: https://<username>.github.io



Project site (any repo): Place your static site in the repo root → Settings → Pages → choose main and / (root).


---

11) Useful .gitignore snippets

Node.js

node_modules
.env
npm-debug.log*

Python

_pycache_/
*.py[cod]
.env


---

12) Common errors → quick fixes

Authentication failed (HTTPS): use a PAT (not your password) or switch to SSH.

Non‑fast‑forward / rejected: git pull --rebase then git push.

Detached HEAD: git checkout main (or your branch) before committing.

Wrong default branch (master vs main): git branch -M main then push.

LF will be replaced by CRLF: on Windows → git config core.autocrlf true.



---

13) GitHub Desktop (GUI alternative)

1. Install GitHub Desktop → File → Clone / Add local repo


2. Make changes → Commit to main


3. Push origin → Create branch → Create Pull Request




---

14) Team hygiene (best practices)

Small, focused commits with descriptive messages

Branch per feature → PR → review → squash & merge

Keep main protected (require PR + CI checks)

Use Issues & Projects for task tracking



---

15) Bonus CLI tips

# rename current branch to main
git branch -M main
# undo last commit but keep changes staged
git reset --soft HEAD~1
# see commit graph
git log --oneline --graph --decorate --all


---

Need a tailored setup (Windows/Mac/Linux) or GitHub Pages template? Tell me your OS and I’ll adapt the exact commands.
