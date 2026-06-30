# Git & GitHub Mastery: A Production-Grade Reference Book
### For Pratham — Pxtitan Studio

> **Who this is for:** You already know `add`, `commit`, `push`, `pull`, `clone`. This book takes you to senior-engineer level: managing history cleanly, designing branch strategies, resolving conflicts without panic, setting up CI/CD from scratch, and recovering from every disaster scenario. Every concept has runnable commands and realistic output.

---

## Table of Contents

1. [How Git Actually Works](#chapter-1)
2. [Setup & Configuration](#chapter-2)
3. [The Staging Area & Committing](#chapter-3)
4. [Branching Strategies](#chapter-4)
5. [Merging vs Rebasing](#chapter-5)
6. [Resolving Merge Conflicts](#chapter-6)
7. [Undoing Things](#chapter-7)
8. [Working with Remotes](#chapter-8)
9. [The Fork & Pull Request Workflow](#chapter-9)
10. [GitHub-Specific Features](#chapter-10)
11. [GitHub Actions & CI/CD](#chapter-11)
12. [Cleaning Sensitive Data & History Rewriting](#chapter-12)
13. [Advanced Git Tools](#chapter-13)
14. [Git for a Solo Freelancer](#chapter-14)
15. [Tips, Tricks & Gotchas](#chapter-15)
16. [Cheat Sheet](#chapter-16)

---

<a name="chapter-1"></a>
## Chapter 1 — How Git Actually Works (Mental Model First)

Most Git confusion comes from treating it like Dropbox with commands. It isn't. Once you understand what Git *actually stores*, every command makes immediate sense.

### 1.1 — Git is a Content-Addressable Filesystem

Git doesn't store *changes* (diffs). It stores **snapshots of file content**, addressed by the SHA hash of that content. That phrase "content-addressable" means: the address (the SHA hash) is derived from the content itself. Same content → same hash, always, on any machine on the planet.

When you run `git add`, Git takes the content of your file, hashes it with SHA-1 (or SHA-256 in newer Git), and stores it as an **object** in `.git/objects/`. If you have two files with identical content, Git stores the object *once*. This is why Git repositories are often smaller than you'd expect.

### 1.2 — The Three Trees

Git manages three distinct "trees" (tree here means a collection of file states, not a directory tree):

```
Working Directory    →    Staging Area (Index)    →    Repository (Commits)
  (your files)              (.git/index)              (.git/objects/)

   git add ────────────────────▶
                                   git commit ────────────────────▶
   git restore ◀───────────────
                                   git restore --staged ◀─────────
```

| Tree | What it contains | Where it lives |
|---|---|---|
| **Working Directory** | Your actual files on disk | Your project folder |
| **Staging Area** | Files you've `git add`-ed, ready for next commit | `.git/index` |
| **Repository** | All committed snapshots | `.git/objects/` |

Every Git command moves content between these three trees. Once you know which tree a command touches, the command's behavior becomes predictable.

### 1.3 — What a Commit Actually Is

A commit is **not a diff**. It is a complete snapshot of your entire project at that moment.

Here's what actually happens when you run `git commit`:

1. Git creates a **blob object** for each changed file (stores raw file content)
2. Git creates a **tree object** that maps filenames to blob hashes (represents the directory structure)
3. Git creates a **commit object** containing:
   - A pointer to the root tree object
   - A pointer to the parent commit(s)
   - Author, committer, timestamp
   - Your commit message

```bash
# You can inspect any Git object with:
git cat-file -p HEAD

# Output:
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
parent a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2
author Pratham <pratham@pxtitan.tech> 1719700000 +0530
committer Pratham <pratham@pxtitan.tech> 1719700000 +0530

feat: add hero section animation
```

```bash
# Inspect the tree object that commit points to:
git cat-file -p 4b825dc642cb6eb9a060e54bf8d69288fbee4904

# Output:
100644 blob e69de29bb2d1d6434b8b29ae775ad8c2e48c5391    index.html
100644 blob 3b18e512dba79e4c8300dd08aeb37f8e728b8dad    src/main.tsx
040000 tree 83baae61804e65cc73a7201a7252750c76066a30    src/components
```

Each blob stores the raw file content. Each tree stores a directory listing. Commits chain together via parent pointers, forming the history.

### 1.4 — What a Branch Actually Is

**A branch is just a text file containing a commit hash.** That's it. A 41-byte file.

```bash
cat .git/refs/heads/main
# a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2
```

When you make a new commit, Git writes the new commit hash into that file. The branch "moves" to the new commit. There are no file copies. No duplicated content. Just a pointer that advances.

This single insight removes 80% of Git confusion:
- Branching is free (just creates a 41-byte file)
- Switching branches doesn't copy files (Git swaps which objects it checks out)
- Merging is just connecting two pointer chains

### 1.5 — HEAD: Where You Are Right Now

`HEAD` is a special pointer that tells Git "you are here." It typically points to a branch, which points to a commit.

```bash
cat .git/HEAD
# ref: refs/heads/main
# (HEAD points to the main branch)
```

**Detached HEAD** happens when HEAD points directly to a commit instead of a branch:

```bash
git checkout a1b2c3d  # checkout a specific commit hash

cat .git/HEAD
# a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2
# HEAD is now "detached" — not on any branch
```

In detached HEAD state, any new commits you make won't belong to any branch. If you switch branches without saving your work, those commits become orphaned (still exist in the object store, reachable via `reflog`, but not via any branch). To escape detached HEAD: `git switch -c new-branch-name` to keep the work, or `git switch main` to abandon it.

### 1.6 — The Git Object Model

There are four object types in Git:

| Object | What it stores | Example |
|---|---|---|
| **blob** | Raw file content | Content of `src/App.tsx` |
| **tree** | Directory listing (filename → blob/tree hash) | Contents of `src/` directory |
| **commit** | Snapshot pointer + metadata | A commit with message, author, parent |
| **tag** | Annotated reference to any object | A version tag like `v1.0.0` |

```bash
# See all objects in the repo
git cat-file --batch-all-objects --batch-check

# Output:
a1b2c3d4 commit 253
4b825dc6 tree 112
e69de29b blob 0
3b18e512 blob 18
```

### 1.7 — The .git Folder Walkthrough

```
.git/
├── HEAD              # Where you are (current branch or detached commit)
├── config            # Repo-level git config
├── index             # The staging area (binary file)
├── COMMIT_EDITMSG    # Last commit message (used by editor hooks)
├── objects/          # All blobs, trees, commits, tags
│   ├── a1/           # First 2 chars of hash = subfolder
│   │   └── b2c3d4... # Remaining 38 chars = filename
│   ├── pack/         # Packed objects (compressed for efficiency)
│   └── info/
├── refs/
│   ├── heads/        # Local branches (one file per branch)
│   │   ├── main
│   │   └── feature/hero-section
│   ├── remotes/      # Remote-tracking branches
│   │   └── origin/
│   │       └── main
│   └── tags/         # Tags
├── logs/
│   ├── HEAD          # Reflog for HEAD
│   └── refs/heads/   # Reflogs for each branch
└── hooks/            # Git hook scripts
```

> 💡 **Tip:** Run `git log --oneline` and then open `.git/refs/heads/main` in any text editor. You'll see exactly the hash of the first commit in that log. Git is transparent — everything is just files.

---

<a name="chapter-2"></a>
## Chapter 2 — Setup & Configuration

### 2.1 — git config Levels

Git config has three levels, each overriding the previous:

```bash
git config --system   # /etc/gitconfig — applies to all users on machine
git config --global   # ~/.gitconfig — applies to your user account
git config --local    # .git/config — applies to this repo only (default)
```

```bash
# View all config and where each setting comes from:
git config --list --show-origin

# Output:
file:/home/pratham/.gitconfig    user.name=Pratham
file:/home/pratham/.gitconfig    user.email=pratham@pxtitan.tech
file:.git/config                 core.repositoryformatversion=0
```

### 2.2 — Essential Configuration

```bash
# Identity (required for commits)
git config --global user.name "Pratham"
git config --global user.email "pratham@pxtitan.tech"

# Default branch name for new repos
git config --global init.defaultBranch main

# Set VS Code as commit message editor
git config --global core.editor "code --wait"

# Better diff output (shows word-level changes)
git config --global diff.colorMoved zebra

# Always rebase on pull (recommended — see Chapter 8)
git config --global pull.rebase true

# Autocorrect typos (waits 3 seconds before running the "correct" command)
git config --global help.autocorrect 30
```

Your `~/.gitconfig` will look like:

```gitconfig
[user]
    name = Pratham
    email = pratham@pxtitan.tech
[init]
    defaultBranch = main
[core]
    editor = code --wait
[pull]
    rebase = true
[diff]
    colorMoved = zebra
```

### 2.3 — SSH Key Setup for GitHub

Password authentication is deprecated on GitHub. SSH keys are the standard.

```bash
# 1. Generate a new ED25519 key (faster and more secure than RSA)
ssh-keygen -t ed25519 -C "pratham@pxtitan.tech"
# When prompted for a file: press Enter (uses default ~/.ssh/id_ed25519)
# When prompted for passphrase: add one for extra security

# 2. Start the SSH agent
eval "$(ssh-agent -s)"
# Output: Agent pid 12345

# 3. Add your key to the agent
ssh-add ~/.ssh/id_ed25519

# 4. Copy the public key
cat ~/.ssh/id_ed25519.pub
# Output: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... pratham@pxtitan.tech

# 5. Go to GitHub → Settings → SSH and GPG Keys → New SSH Key
# Paste the output above

# 6. Test the connection
ssh -T git@github.com
# Output: Hi Pratham! You've successfully authenticated,
#         but GitHub does not provide shell access.
```

### 2.4 — GPG Commit Signing

Signed commits show a "Verified" badge on GitHub, proving the commit genuinely came from you.

```bash
# 1. Install GPG (on Windows: https://gpg4win.org/, on Mac: brew install gnupg)

# 2. Generate a GPG key
gpg --full-generate-key
# Choose: RSA and RSA, 4096 bits, key doesn't expire
# Enter your name and GitHub email exactly

# 3. List your keys to get the key ID
gpg --list-secret-keys --keyid-format=long
# Output:
# sec   rsa4096/3AA5C34371567BD2 2024-01-01 [SC]
#       XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
# uid   [ultimate] Pratham <pratham@pxtitan.tech>

# 4. Export the public key and add it to GitHub
gpg --armor --export 3AA5C34371567BD2
# Copy output → GitHub → Settings → SSH and GPG Keys → New GPG Key

# 5. Configure Git to use this key
git config --global user.signingkey 3AA5C34371567BD2
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# 6. On Windows, you may also need:
git config --global gpg.program "C:/Program Files (x86)/GnuPG/bin/gpg.exe"
```

Now all your commits will show as "Verified" on GitHub.

### 2.5 — .gitignore

`.gitignore` tells Git which files to never track. Patterns use glob syntax.

```gitignore
# Node / React / Vite project .gitignore

# Dependencies
node_modules/
.pnp
.pnp.js

# Build output
dist/
build/
out/
.next/
.nuxt/

# Environment files — NEVER commit these
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# IDE/Editor files
.vscode/
!.vscode/extensions.json    # Exception: DO track this file
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db
desktop.ini

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
*.log

# TypeScript
*.tsbuildinfo

# Testing
coverage/
```

**Gitignore not working on already-tracked files?** See Chapter 15, tip #2.

**Global gitignore** — for OS/editor files you never want in *any* repo:

```bash
git config --global core.excludesfile ~/.gitignore_global

# ~/.gitignore_global:
.DS_Store
Thumbs.db
.idea/
*.swp
```

### 2.6 — .gitattributes

`.gitattributes` controls how Git handles files — especially line endings and binary files.

```gitattributes
# .gitattributes for a React/Vite/TS project

# Set default behavior
* text=auto

# Force LF line endings for source files (prevents Windows CRLF issues)
*.ts   text eol=lf
*.tsx  text eol=lf
*.js   text eol=lf
*.jsx  text eol=lf
*.json text eol=lf
*.css  text eol=lf
*.md   text eol=lf
*.yml  text eol=lf
*.yaml text eol=lf

# Binary files — tell Git not to try to diff or merge these
*.png  binary
*.jpg  binary
*.jpeg binary
*.gif  binary
*.ico  binary
*.svg  text    # SVGs are XML text, diff them
*.woff binary
*.woff2 binary
*.pdf  binary
```

### 2.7 — Useful Aliases

```bash
# Short status
git config --global alias.st status

# One-line log with graph
git config --global alias.lg "log --oneline --graph --all --decorate"

# Pretty full log
git config --global alias.ll "log --pretty=format:'%C(yellow)%h%Creset %C(blue)%an%Creset %C(green)%ar%Creset %s' --graph"

# Undo last commit (keep changes staged)
git config --global alias.undo "reset --soft HEAD~1"

# Switch to previous branch
git config --global alias.back "switch -"

# List branches sorted by most recent
git config --global alias.br "branch --sort=-committerdate"

# Stage only tracked files (not new untracked)
git config --global alias.au "add -u"

# Amend without editing message
git config --global alias.amend "commit --amend --no-edit"
```

After adding these, `git lg` gives you a beautiful graph view. Make it a habit.

---

<a name="chapter-3"></a>
## Chapter 3 — The Staging Area & Committing (Beyond the Basics)

### 3.1 — git add -p (Patch Mode)

This is one of the most important Git skills most self-taught devs skip. It lets you stage *parts* of a file, not the whole thing. This is how you write atomic commits even when you've made multiple unrelated changes in one editing session.

```bash
git add -p src/components/HeroSection.tsx

# Git will show you each "hunk" (contiguous block of changes) and ask:
# Stage this hunk [y,n,q,a,d,/,e,?]?
```

The options:
- `y` — stage this hunk
- `n` — don't stage this hunk (skip it)
- `q` — quit (don't stage this or any remaining hunks)
- `a` — stage this and all remaining hunks in this file
- `d` — don't stage this or any remaining hunks in this file
- `s` — split this hunk into smaller hunks (if possible)
- `e` — manually edit the hunk in your editor
- `?` — print help

**Real example:** You fixed a bug and also added a new feature in the same file. Stage only the bug fix first:

```bash
git add -p src/App.tsx
# Review each hunk, 'y' for bug fix lines, 'n' for feature lines
git commit -m "fix: correct null check in user loader"

git add src/App.tsx
git commit -m "feat: add dark mode toggle"
```

Two clean commits instead of one messy "fix stuff and add feature" commit.

### 3.2 — Reading git status

```bash
git status

# Output:
On branch feature/hero-section
Your branch is up to date with 'origin/feature/hero-section'.

Changes to be committed:       ← Staged (in index, will be in next commit)
  (use "git restore --staged <file>..." to unstage)
        modified:   src/components/HeroSection.tsx

Changes not staged for commit: ← Modified but not yet staged
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/App.tsx

Untracked files:               ← New files Git has never seen
  (use "git add <file>..." to include in what will be committed)
        src/components/ContactForm.tsx
```

### 3.3 — git diff vs git diff --staged

```bash
git diff              # Working directory vs staging area (unstaged changes)
git diff --staged     # Staging area vs last commit (what will be committed)
git diff HEAD         # Working directory vs last commit (all changes)
git diff main..feature/hero-section  # Compare two branches
```

> 💡 **Tip:** If `git diff` shows nothing but you know you have changes, they're probably already staged. Run `git diff --staged` instead.

### 3.4 — Writing Good Commit Messages

Use the **Conventional Commits** format. It creates a machine-readable, human-friendly history that can auto-generate changelogs.

**Format:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat:` — new feature (corresponds to MINOR in semver)
- `fix:` — bug fix (corresponds to PATCH)
- `docs:` — documentation only
- `style:` — formatting, no logic change
- `refactor:` — code restructure, no feature/fix
- `test:` — adding or fixing tests
- `chore:` — build process, dependencies, config
- `perf:` — performance improvement
- `ci:` — CI/CD changes
- `BREAKING CHANGE:` — in footer, marks a breaking API change

**Real examples:**

```
feat(hero): add scroll-triggered fade animation

Uses Intersection Observer API for better performance than scroll events.
Animation triggers once then is removed from observer.

Closes #14
```

```
fix: prevent crash when user object is undefined on initial load

The user slice could be undefined on first render before the auth
check completed. Added optional chaining throughout UserProfile component.

Fixes #22
```

```
chore: upgrade vite from 4.5.0 to 5.1.0

See https://vitejs.dev/blog/announcing-vite5 for migration notes.
No breaking changes for this project.
```

### 3.5 — Why Atomic Commits Matter

An **atomic commit** does exactly one thing. Not "cleaned up some stuff and also fixed the nav," but "fix: nav dropdown closes on outside click."

**Before (anti-pattern):**
```
a3f1b2c fix stuff
9d2e4a1 wip
bb3c1d8 more changes
7a4f2e3 done for now
```

**After (clean atomic history):**
```
a3f1b2c fix: nav dropdown closes on outside click (#18)
9d2e4a1 feat: add mobile hamburger menu animation
bb3c1d8 style: update nav spacing to match Figma v3
7a4f2e3 chore: remove unused NavLink component
```

The second history is reviewable, revertable per change, and self-documenting.

### 3.6 — git commit --amend

Fix the last commit — either the message, or add missed files.

```bash
# Fix the commit message
git commit --amend
# Opens editor with the last commit message, edit and save

# Add a forgotten file to the last commit
git add src/styles/hero.css     # Stage the forgotten file
git commit --amend --no-edit    # Add it to the last commit, keep the message
```

**⚠️ Danger:** `--amend` rewrites the commit and creates a new SHA. If you've already pushed this commit, amending it and pushing will require `--force`. Never amend commits others have already pulled. Only amend commits that are still local.

### 3.7 — git commit -v

See the full diff in your editor while writing the commit message. Helps you write accurate commit messages.

```bash
git commit -v
# Opens editor with the diff below the message area
# Lines starting with # are ignored (including the diff)
```

---

<a name="chapter-4"></a>
## Chapter 4 — Branching Strategies (Complete)

### 4.1 — Branch Naming Conventions

```bash
feature/hero-section-animation
feature/contact-form-validation
fix/nav-dropdown-mobile
fix/image-loading-lag
chore/upgrade-vite-5
chore/update-dependencies
release/v2.0.0
hotfix/broken-deploy-script
docs/update-readme
```

Good branch names are:
- Lowercase with hyphens
- Prefixed with type (`feature/`, `fix/`, `chore/`, `hotfix/`, `release/`, `docs/`)
- Descriptive enough to understand without opening the PR
- Under 50 characters

### 4.2 — Branch Commands: Modern vs Legacy

```bash
# Create and switch to new branch (modern, Git 2.23+)
git switch -c feature/hero-section

# Switch to existing branch
git switch main

# Create branch without switching
git branch feature/hero-section

# List local branches
git branch

# List all branches (including remote-tracking)
git branch -a

# Delete a merged branch (safe — Git checks if it's merged)
git branch -d feature/hero-section

# Force-delete an unmerged branch (dangerous — you'll lose commits)
git branch -D feature/hero-section

# Legacy equivalent of switch -c (still works, just older)
git checkout -b feature/hero-section
```

**✅ Best Practice:** Use `git switch` and `git restore` (introduced in Git 2.23) instead of the overloaded `git checkout`. The newer commands have clear, single purposes.

### 4.3 — Git Flow

Git Flow defines a strict branching model originally designed for release-based software:

```
main         ──────────────────────────────────────────────────▶
              ↑                      ↑ hotfix/       ↑ release/
develop      ────────────────────────────────────────────────▶
              ↑ feature/* ↑ feature/*    ↑ feature/*
```

**Branches:**
- `main` — production code only, always stable
- `develop` — integration branch, features merge here
- `feature/*` — branch from `develop`, merge back to `develop`
- `release/*` — branch from `develop` when ready for release, merge to `main` + `develop`
- `hotfix/*` — branch from `main` for production bugs, merge to `main` + `develop`

**When Git Flow makes sense:** Large teams, versioned software (mobile apps, libraries), scheduled releases, multiple versions in production simultaneously.

**When it's overkill:** Solo freelance projects, web apps that deploy continuously, anything where "release" just means "merge to main and deploy."

### 4.4 — GitHub Flow

Simpler. Better for web dev and solo/small-team work.

```
main ──────────●───────────────────────────────●──────▶
               ↑ PR merged                     ↑ PR merged
feature/A ─────●──●──●──●
                              feature/B ───●──●──●──●
```

**Rules:**
1. `main` is always deployable
2. Branch off `main` for every feature/fix
3. Commit to your branch regularly with good messages
4. Open a PR when ready (or as a draft while in progress)
5. After review (even self-review for solo work), merge to `main`
6. Deploy immediately after merging

**This is the right strategy for Pxtitan Studio.** It's simple, visible, and every merge to `main` can trigger a deployment automatically (Chapter 11).

### 4.5 — Trunk-Based Development

Everyone commits directly to `main` (the "trunk") or uses very short-lived branches (under a day). Feature flags hide incomplete features in production. Used by large-scale orgs like Google, Facebook. Requires very mature CI/CD and test coverage. Not practical for solo freelance work.

### 4.6 — Recommendation for Pratham's Workflow

**Use GitHub Flow** with these additions:
- Draft PRs for work-in-progress (so you have a PR visible even when not ready for merge)
- Squash-and-merge all PRs into `main` (clean, linear history — more on this in Chapter 5)
- Tag `main` after milestone deliveries to a client (`v1.0`, `v1.1-revision-2`)
- For solo client projects: `main` + feature branches. No `develop` branch needed.

### 4.7 — Branch Protection Rules on GitHub

Go to your repo → Settings → Branches → Add Rule:

```
Branch name pattern: main

Protect matching branches:
✅ Require a pull request before merging
   ✅ Require approvals: 1  (for team repos)
✅ Require status checks to pass before merging
   ✅ Add specific status checks (your CI workflow)
✅ Require branches to be up to date before merging
✅ Do not allow bypassing the above settings
```

Even for solo repos, enabling "Require status checks" means you can't accidentally merge a broken build into `main`.

---

<a name="chapter-5"></a>
## Chapter 5 — Merging vs Rebasing (THE Chapter Most Devs Never Learn Properly)

This is the chapter that separates developers who fight Git from developers who master it. Read it twice.

### 5.1 — Merging

#### Fast-Forward Merge

When the branch you're merging into hasn't changed since you branched off, Git can just move the pointer forward. No merge commit created.

```
Before:
main:    A──B
                 └─C──D  ← feature/hero

After git merge feature/hero (from main):
main:    A──B──C──D
```

```bash
git switch main
git merge feature/hero-section

# Output:
Updating a1b2c3d..e5f6a7b
Fast-forward
 src/components/HeroSection.tsx | 45 +++++++++++++++++++
 src/styles/hero.css            | 23 +++++++++
 2 files changed, 68 insertions(+)
```

The branch pointer moved forward. No merge commit. History is linear.

#### Three-Way Merge

When both branches have diverged (both have commits the other doesn't have), Git creates a **merge commit** that has *two parents*.

```
Before:
main:    A──B──E──F
                  └─C──D  ← feature/hero

After git merge feature/hero (from main):
main:    A──B──E──F──M   ← M is the merge commit, has parents F and D
                  └─C──D─┘
```

```bash
git switch main
git merge feature/hero-section

# Output:
Merge made by the 'ort' strategy.
 src/components/HeroSection.tsx | 45 ++++++++++++
 1 file changed, 45 insertions(+)

# Git log shows:
git log --oneline --graph
* a8f3c2d (HEAD -> main) Merge branch 'feature/hero-section'
|\
| * 4d1e9ab feat: add parallax scroll to hero
| * 2c3f7a1 feat: hero section layout
* | 7b2d4e3 fix: update meta description
|/
* 1a2b3c4 feat: initial project setup
```

#### --no-ff (No Fast-Forward)

Forces a merge commit even when a fast-forward would be possible. Preserves the fact that a feature branch existed.

```bash
git merge --no-ff feature/hero-section -m "feat: merge hero section"
```

Many teams use `--no-ff` on `main` to make the branch history visible in `git log --graph`. GitHub's "Create a merge commit" option does this.

### 5.2 — Rebasing

#### What git rebase Does

Rebase takes commits from your branch and **replays them on top of another branch**, as if you'd branched off from there. It rewrites history — the replayed commits get **new SHAs** even if the content is identical.

```
Before:
main:    A──B──E──F
              └─C──D  ← feature/hero (branched off B)

After git rebase main (run from feature/hero):
main:    A──B──E──F
                   └─C'──D'  ← feature/hero (C and D replayed on F)
                              (C' and D' are NEW commits with new SHAs)
```

```bash
git switch feature/hero-section
git rebase main

# Output:
Successfully rebased and updated refs/heads/feature/hero-section.

# Now the feature branch sits cleanly on top of main
git log --oneline
d7e8f9a (HEAD -> feature/hero-section) feat: add parallax scroll to hero
c6d7e8f feat: hero section layout
a1b2c3d (main) fix: update footer links
...
```

#### Step-by-Step Worked Example: Feature Branch Behind Main

```bash
# Scenario: You're working on feature/contact-form.
# Meanwhile, two commits were pushed to main by another team member (or yourself on another machine).

# 1. Check the situation
git log --oneline --graph --all
* 9a1b2c3 (main) chore: update dependencies
* 7d8e9f0 (origin/main) fix: mobile nav z-index
| * 4c5d6e7 (HEAD -> feature/contact-form) feat: add form validation
| * 2a3b4c5 feat: contact form layout
|/
* 1b2c3d4 feat: initial project

# 2. Rebase your feature branch onto current main
git switch feature/contact-form
git rebase main

# Output:
First, rewinding head to replay your work on top of it...
Applying: feat: contact form layout
Applying: feat: add form validation

# 3. The graph is now clean and linear
git log --oneline --graph --all
* e7f8a9b (HEAD -> feature/contact-form) feat: add form validation
* d6e7f8a feat: contact form layout
* 9a1b2c3 (main) chore: update dependencies
* 7d8e9f0 (origin/main) fix: mobile nav z-index
* 1b2c3d4 feat: initial project

# 4. Now merge (or PR) into main — it will be a clean fast-forward
git switch main
git merge feature/contact-form
# Fast-forward — no merge commit needed
```

#### Resolving Conflicts During Rebase

When replaying commits causes conflicts, rebase pauses and tells you:

```bash
git rebase main

# Output:
CONFLICT (content): Merge conflict in src/components/Nav.tsx
error: could not apply 4c5d6e7... feat: contact form layout
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

Fix the conflict in the file, then:

```bash
git add src/components/Nav.tsx
git rebase --continue     # Continues replaying remaining commits

# OR, if you want to abandon the rebase entirely:
git rebase --abort        # Returns to state before rebase started
```

#### Interactive Rebase — The Most Powerful Git Tool

`git rebase -i` (interactive rebase) lets you rewrite history: squash, reorder, split, rename, or drop commits before sharing them.

```bash
# Rebase the last 5 commits interactively
git rebase -i HEAD~5

# OR rebase all commits since branching off main
git rebase -i main
```

This opens your editor with a list of commits:

```
pick 2a3b4c5 feat: contact form layout
pick 4c5d6e7 feat: add email validation
pick 6e7f8a9 wip
pick 8a9b0c1 fix typo
pick 0c1d2e3 actually fix validation
pick 1d2e3f4 done for now

# Rebase 1b2c3d4..1d2e3f4 onto 1b2c3d4 (6 commands)
#
# Commands:
# p, pick <commit> = use commit as-is
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = meld into previous commit, keep both messages
# f, fixup <commit> = meld into previous commit, discard this message
# d, drop <commit> = remove commit entirely
# x, exec <command> = run shell command after this commit
```

**Squashing 5 messy WIP commits into one clean commit:**

Change the file to:
```
pick 2a3b4c5 feat: contact form layout
squash 4c5d6e7 feat: add email validation
fixup 6e7f8a9 wip
fixup 8a9b0c1 fix typo
fixup 0c1d2e3 actually fix validation
fixup 1d2e3f4 done for now
```

Save and close. Git opens another editor to write the final commit message for the squashed result. You'll write:

```
feat(contact): add contact form with email validation

- Layout with name, email, message fields
- Client-side email regex validation
- Error states with accessible aria-invalid attributes
- Responsive mobile layout

Closes #8
```

Result: One clean, meaningful commit instead of six messy ones.

**Rewording a commit message:**
```
reword 2a3b4c5 feat: contact form layout
```
Git pauses and lets you edit just that commit's message.

**Reordering commits:** Just drag the lines into the desired order in the editor.

**Dropping a commit:** Change `pick` to `drop` (or just delete the line entirely).

**Splitting a commit into two:**
```
edit 4c5d6e7 feat: add email validation
```
Git pauses at that commit. You're now *inside* the commit's state:
```bash
# Undo the commit, keep changes staged
git reset HEAD~1

# Stage only part of the changes for first commit
git add -p src/components/ContactForm.tsx   # stage validation logic
git commit -m "feat: add email validation regex"

# Stage the rest for second commit
git add src/components/ContactForm.tsx
git commit -m "feat: add validation error UI"

# Resume the rebase
git rebase --continue
```

### 5.3 — Merge vs Rebase: When to Use Which

| Aspect | `git merge` | `git rebase` |
|---|---|---|
| History shape | Preserves true branching history | Creates linear history |
| Merge commits | Creates merge commits | No merge commits |
| SHA preservation | Commits keep original SHAs | Replayed commits get new SHAs |
| Conflict resolution | Resolve once at merge time | Resolve per-commit during replay |
| Safety on shared branches | Safe — never rewrites shared history | **Dangerous** — rewrites history |
| Readability | Can be noisy with many branches | Clean, easy to read |
| Reverting a feature | `git revert` the merge commit | Harder to isolate |
| `git bisect` | Works well | Works well (linear history) |

#### The Golden Rule of Rebasing

> **⚠️ Never rebase commits that have been pushed to a shared branch.**

Why? When you rebase, Git creates new commit objects (new SHAs). If collaborators have already pulled the original commits and you force-push the rewritten history, their local history diverges from the remote. When they try to push, Git sees a conflict between two different "versions" of history. It becomes a mess of duplicate commits and confusion.

**Safe to rebase:**
- Local commits you haven't pushed yet
- Commits on your personal feature branch (if you're the only one working on it)
- After coordinating with your team to re-clone

**Never rebase:**
- `main`, `develop`, or any branch others are working from
- Any commits already in someone else's local repo

#### "Rebase Local, Merge Shared" Rule

This is the clean workflow:
1. **Local feature branch:** Rebase aggressively. Squash WIP commits. Reorder for clarity. Your branch is yours until you open a PR.
2. **Merging into shared branches:** Use merge (or squash-merge via GitHub PR) — this never rewrites history others have already seen.

#### Squash-and-Merge on GitHub

GitHub's "Squash and merge" PR option squashes all commits in the PR into a single commit on `main`. This is the cleanest option for maintaining `main` history:

```
Before merge:
main:     A──B──C
feature:      └─D──E──F──G──H  (5 WIP commits)

After squash-merge:
main:     A──B──C──X   (X is one squashed commit with a clean message)
```

**✅ Best Practice for Solo Freelance:** Enable "Squash and merge" as the default merge strategy in GitHub repo settings, and disable the other two options. Then write a clean PR title that becomes the squashed commit message. Result: `main` is a clean, readable changelog.

### 5.4 — Cherry-Picking

Apply a specific commit from one branch to another, without merging the entire branch.

```bash
# Find the commit hash you want
git log --oneline feature/payment-system
# a1b2c3d fix: critical null check in payment processor
# ...

# Apply just that commit to main
git switch main
git cherry-pick a1b2c3d

# Output:
[main 7e8f9a0] fix: critical null check in payment processor
 Date: Mon Jun 30 14:22:00 2026 +0530
 1 file changed, 3 insertions(+), 1 deletion(-)
```

**Real use case:** A critical bug fix was committed on `feature/payment-system` which isn't ready to merge yet. You need that specific fix on `main` today. Cherry-pick just that commit.

**Cherry-pick with conflicts:**
```bash
git cherry-pick a1b2c3d
# CONFLICT — resolve manually, then:
git add <resolved-files>
git cherry-pick --continue

# Or abandon:
git cherry-pick --abort
```

> 💡 **Tip:** Cherry-pick creates a *copy* of the commit with a new SHA. When the original branch eventually merges, you'll have duplicate changes. Git is usually smart enough to detect this, but be aware it can occasionally cause confusion.

---

<a name="chapter-6"></a>
## Chapter 6 — Resolving Merge Conflicts (Hands-On, No Fear)

### 6.1 — Why Conflicts Happen

Git merges automatically when it can unambiguously determine the correct result. It checks:
1. If only one branch changed a section → apply that change
2. If both branches changed the same lines → **conflict** — Git can't decide for you

Git operates on lines. If you and a teammate edit the same line differently, conflict. If you edit line 12 and they edit line 40, no conflict.

### 6.2 — Reading Conflict Markers

When a conflict occurs, Git writes special markers into the file:

```tsx
// src/components/Nav.tsx

function Nav() {
  return (
    <nav className="nav">
<<<<<<< HEAD
      <div className="nav-logo">Pxtitan</div>
      <ul className="nav-links desktop-only">
=======
      <div className="nav-brand">Pxtitan Studio</div>
      <ul className="nav-links">
>>>>>>> feature/nav-redesign
        <li><a href="/">Home</a></li>
        <li><a href="/work">Work</a></li>
      </ul>
    </nav>
  );
}
```

- `<<<<<<< HEAD` — beginning of your current branch's version
- `=======` — divider between the two versions
- `>>>>>>> feature/nav-redesign` — end of the incoming branch's version

Your job: decide what the final code should look like, delete the markers, and save.

**Possible resolutions:**

```tsx
// Option 1: Keep HEAD's version
<div className="nav-logo">Pxtitan</div>
<ul className="nav-links desktop-only">

// Option 2: Keep incoming version
<div className="nav-brand">Pxtitan Studio</div>
<ul className="nav-links">

// Option 3: Combine both (custom resolution)
<div className="nav-brand">Pxtitan</div>
<ul className="nav-links desktop-only">
```

### 6.3 — Resolving in VS Code

VS Code's merge editor shows the conflict inline with four buttons:

- **Accept Current Change** — take your branch's version
- **Accept Incoming Change** — take the other branch's version
- **Accept Both Changes** — append both (sometimes useful for code additions)
- **Compare Changes** — side-by-side view

For complex conflicts, open VS Code's full merge editor: click "Open Merge Editor" at the top of the conflict. This shows a three-panel view: your version, incoming version, and the result you're constructing.

### 6.4 — Full Terminal Conflict Walkthrough

```bash
# Scenario: merging feature/nav-redesign into main causes a conflict

git switch main
git merge feature/nav-redesign

# Output:
Auto-merging src/components/Nav.tsx
CONFLICT (content): Merge conflict in src/components/Nav.tsx
Automatic merge failed; fix conflicts and then commit the result.

# Check what's conflicted:
git status
# Output:
Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   src/components/Nav.tsx

# See the three-way diff during conflict:
git diff

# Edit the file, resolve the conflict, remove ALL markers
# Then mark as resolved:
git add src/components/Nav.tsx

# Verify no remaining conflicts:
git status
# Output:
Changes to be committed:
        modified:   src/components/Nav.tsx

# Complete the merge:
git commit
# Git opens editor with a pre-filled merge commit message:
# "Merge branch 'feature/nav-redesign'"
# Save and close to complete the commit.
```

### 6.5 — Whole-File Conflict Strategies

When one branch completely rewrote a file and you know which version is correct:

```bash
# Keep your current branch's version of the file entirely
git checkout --ours src/components/Nav.tsx
git add src/components/Nav.tsx

# Keep the incoming branch's version entirely
git checkout --theirs src/components/Nav.tsx
git add src/components/Nav.tsx
```

### 6.6 — Aborting a Conflicted Merge

```bash
git merge --abort
# Returns your branch to the state it was in before the merge started
```

### 6.7 — Full Worked Scenario: React Component Conflict

**Setup:** You and a client-requested revision both modified `HeroSection.tsx`.

Your branch (`main`) changed the title and subtitle:
```tsx
<h1 className="hero-title">Crafting digital experiences</h1>
<p className="hero-sub">Frontend development for bold brands</p>
```

Incoming branch (`feature/client-copy-revision`) changed the same lines:
```tsx
<h1 className="hero-title">Building products that matter</h1>
<p className="hero-sub">Full-stack solutions for growing businesses</p>
```

```bash
git merge feature/client-copy-revision
# CONFLICT in src/components/HeroSection.tsx

# Open file, see:
<<<<<<< HEAD
<h1 className="hero-title">Crafting digital experiences</h1>
<p className="hero-sub">Frontend development for bold brands</p>
=======
<h1 className="hero-title">Building products that matter</h1>
<p className="hero-sub">Full-stack solutions for growing businesses</p>
>>>>>>> feature/client-copy-revision

# Decision: use the client's revision (incoming)
# Edit to:
<h1 className="hero-title">Building products that matter</h1>
<p className="hero-sub">Full-stack solutions for growing businesses</p>

# Save the file, mark resolved, commit
git add src/components/HeroSection.tsx
git commit -m "merge: accept client copy revision for hero section"
```

---

<a name="chapter-7"></a>
## Chapter 7 — Undoing Things (Every Recovery Scenario)

### 7.1 — git restore (Modern Discard)

```bash
# Discard changes in working directory (unstaged changes)
git restore src/components/HeroSection.tsx

# Restore a file to how it looked in a specific commit
git restore --source HEAD~2 src/components/HeroSection.tsx

# Unstage a file (move from staging back to working directory)
git restore --staged src/components/HeroSection.tsx

# Unstage all staged files
git restore --staged .
```

**⚠️ Danger:** `git restore` on an unstaged file is **permanent**. Your changes are gone. There's no undo (unless you had the file open in an editor with undo history).

### 7.2 — git reset

`git reset` moves the HEAD (and current branch pointer) backwards. Three modes, three different levels of "undo":

```
Command                     HEAD    Staging Area    Working Directory
────────────────────────────────────────────────────────────────────
git reset --soft HEAD~1     moves   unchanged       unchanged
git reset --mixed HEAD~1    moves   cleared         unchanged        ← DEFAULT
git reset --hard HEAD~1     moves   cleared         cleared
```

**`--soft`** — Uncommit but keep everything staged. Good for rewording a commit message or recombining commits.

```bash
git reset --soft HEAD~1
# Last commit undone. Changes are still staged, ready to recommit.
git commit -m "better message"
```

**`--mixed`** (default) — Uncommit and unstage, but keep files. Good for "I want to re-think what I committed."

```bash
git reset HEAD~1
# or
git reset --mixed HEAD~1
# Last commit undone. Changes are in working directory, unstaged.
git add -p    # Re-stage what you want
git commit -m "better, atomic commit"
```

**`--hard`** — Uncommit, unstage, and **delete changes from files**.

**⚠️ Danger:** This is destructive. Working directory changes are gone. Only use when you're certain.

```bash
git reset --hard HEAD~1
# Everything from that last commit is gone from your working directory
```

### 7.3 — git revert (Safe Undo for Shared History)

`git revert` creates a **new commit** that undoes the changes of a specific commit. It doesn't rewrite history — it adds to it. This is the safe way to undo changes that have already been pushed/shared.

```bash
# Revert the last commit
git revert HEAD

# Revert a specific commit (doesn't have to be the last one)
git revert a1b2c3d

# Revert without immediately committing (lets you review first)
git revert --no-commit a1b2c3d
git revert --continue   # after reviewing

# Output:
[main 4e5f6a7] Revert "feat: add broken animation"
 1 file changed, 8 deletions(-)
```

**When to use revert vs reset:**

| Scenario | Use |
|---|---|
| Undo local commit not yet pushed | `git reset` (rewrites history, fine when local) |
| Undo a pushed commit | `git revert` (safe, adds to history) |
| Undo on a shared/protected branch | `git revert` always |

### 7.4 — git reflog: The Safety Net

Reflog is a local log of everywhere HEAD has been in the last 90 days. It records every checkout, commit, rebase, reset — even "lost" commits.

```bash
git reflog

# Output:
a1b2c3d (HEAD -> main) HEAD@{0}: commit: feat: hero animation
7d8e9f0 HEAD@{1}: checkout: moving from feature/hero to main
4c5d6e7 HEAD@{2}: commit: wip: hero layout
2a3b4c5 HEAD@{3}: rebase (finish): returning to refs/heads/feature/hero
2a3b4c5 HEAD@{4}: rebase (pick): feat: contact form
1f2e3d4 HEAD@{5}: reset: moving to HEAD~3
```

**Recovering from a bad `git reset --hard`:**

```bash
# You ran: git reset --hard HEAD~3 and lost 3 commits
git reflog
# Find the SHA before the reset: HEAD@{1}
git reset --hard HEAD@{1}
# Your commits are back.
```

**Recovering a deleted branch:**

```bash
# You ran: git branch -D feature/hero-section by accident
git reflog
# Find the last commit on that branch: a1b2c3d HEAD@{3}: commit: ...
git switch -c feature/hero-section a1b2c3d
# Branch is restored.
```

> 💡 **Tip:** Reflog is **local only**. It doesn't exist on GitHub's servers. If you delete your local repo and clone fresh, the reflog is gone. This is why pushing your branches regularly is a good backup habit.

### 7.5 — git stash

Stash saves your uncommitted changes (both staged and unstaged) to a temporary stack and reverts your working directory to a clean state. Good for quickly switching context.

```bash
# Stash everything (saves staged + unstaged changes)
git stash

# Stash with a descriptive name
git stash push -m "wip: hero section parallax experiment"

# Also stash untracked files (new files not yet git add-ed)
git stash push -u

# List all stashes
git stash list
# Output:
# stash@{0}: On feature/hero: wip: hero section parallax experiment
# stash@{1}: WIP on main: fix mobile nav

# Apply the most recent stash (keeps stash in the list)
git stash apply

# Apply a specific stash
git stash apply stash@{1}

# Apply and remove from list
git stash pop

# Remove a specific stash
git stash drop stash@{0}

# Remove all stashes
git stash clear

# See what's in a stash before applying
git stash show -p stash@{0}
```

### 7.6 — git clean

Remove untracked files (files Git has never seen, not in staging or commits).

```bash
# Dry run: show what WOULD be deleted without deleting
git clean -n
git clean --dry-run

# Remove untracked files
git clean -f

# Remove untracked files AND directories
git clean -fd

# Remove ignored files too (careful!)
git clean -fdx
```

**⚠️ Danger:** Files removed by `git clean` are gone. They're not staged, not committed, no safety net. Always run `-n` first.

### 7.7 — Disaster Recovery Scenarios

#### "I committed to the wrong branch"

```bash
# You committed feat/hero to main instead of feature/hero-section
# Check your situation:
git log --oneline -3

# Move the commit to the right branch:
git switch feature/hero-section
git cherry-pick main       # Cherry-pick the latest commit from main

# Remove it from main:
git switch main
git reset --hard HEAD~1    # Remove last commit (it's not pushed yet)
```

If it WAS already pushed to main:
```bash
git switch feature/hero-section
git cherry-pick main~0     # Cherry-pick the commit (use its hash to be safe)
git switch main
git revert HEAD            # Safely undo it on main with a new commit
git push origin main
```

#### "I force-pushed and broke something"

```bash
# Check reflog to find the last good state
git reflog

# Reset to the good commit
git reset --hard HEAD@{2}   # or whatever reflog shows

# Force-push the correct history back
git push --force-with-lease origin main
```

If others already pulled the bad force-push, they need to:
```bash
git fetch origin
git reset --hard origin/main
```

#### "I accidentally deleted a branch with unmerged work"

```bash
git reflog
# Find the SHA of the last commit on that branch
git switch -c recovered-branch <sha>
# The branch and all its commits are back.
```

#### "I need to undo the last 3 commits but keep the changes"

```bash
git reset --soft HEAD~3
# The last 3 commits are undone.
# All their changes are now staged, ready for you to recommit differently.
```

---

<a name="chapter-8"></a>
## Chapter 8 — Working with Remotes

### 8.1 — Managing Remotes

```bash
# List remotes
git remote -v
# Output:
# origin  git@github.com:pxtitan/studio-website.git (fetch)
# origin  git@github.com:pxtitan/studio-website.git (push)

# Add a remote
git remote add origin git@github.com:pxtitan/studio-website.git

# Add an upstream (for forks)
git remote add upstream git@github.com:original-owner/repo.git

# Rename a remote
git remote rename origin old-origin

# Remove a remote
git remote remove upstream

# Change the URL of a remote
git remote set-url origin git@github.com:pxtitan/new-repo-name.git
```

### 8.2 — origin vs upstream Convention

| Remote | Points to | Use case |
|---|---|---|
| `origin` | Your fork/copy of the repo | Your personal remote (you push here) |
| `upstream` | The original source repo | Syncing your fork with the original |

For your own repos (not forks), you'll only have `origin`. `upstream` is for the fork workflow (Chapter 9).

### 8.3 — git fetch vs git pull

```bash
# FETCH: Downloads commits from remote to remote-tracking branches.
# Does NOT touch your working directory or local branches.
git fetch origin

# After fetch, you can inspect without committing to anything:
git log origin/main --oneline
git diff main..origin/main

# PULL: Fetch + merge/rebase into your current branch
git pull origin main

# PULL with rebase (recommended — avoids unnecessary merge commits)
git pull --rebase origin main
```

**Why `pull --rebase` is better than plain `pull`:**

Plain `git pull` when your local branch has commits ahead of the remote creates a merge commit like "Merge branch 'main' of github.com:..." — this is noise. With `--rebase`, your local commits are replayed on top of the fetched commits, keeping history linear.

```bash
# Set rebase as the default pull behavior globally:
git config --global pull.rebase true
```

### 8.4 — git push --force vs --force-with-lease

**⚠️ Danger: `git push --force`** overwrites the remote branch with your local branch. If someone pushed commits to that remote branch after your last fetch, those commits are silently obliterated. You'll never know.

**✅ Best Practice: `git push --force-with-lease`** is the safe version. It refuses to overwrite the remote if someone else has pushed commits you haven't seen yet:

```bash
git push --force-with-lease origin feature/hero-section

# If someone pushed to the remote since your last fetch:
# Output:
# error: failed to push some refs to 'origin'
# hint: Updates were rejected because the tip of your current branch is behind
# its remote counterpart. Integrate the remote changes (e.g.
# hint: 'git pull ...') before pushing again.

# If no one has pushed since your last fetch (safe to proceed):
# Output:
# To github.com:pxtitan/studio-website.git
#  + a1b2c3d...7e8f9a0 feature/hero-section -> feature/hero-section (forced update)
```

**When you legitimately need to force-push:** After `git rebase` or `git commit --amend` on a branch you've already pushed. Always use `--force-with-lease`.

### 8.5 — Tracking Branches

A tracking relationship tells Git which remote branch corresponds to your local branch. It's what makes `git push` (without arguments) and `git pull` (without arguments) work.

```bash
# Set upstream tracking on first push:
git push -u origin feature/hero-section
# Equivalent to:
git push --set-upstream origin feature/hero-section

# Now just git push / git pull works without specifying remote/branch

# Check tracking relationships:
git branch -vv
# Output:
# * feature/hero-section  a1b2c3d [origin/feature/hero-section] feat: hero layout
#   main                  7d8e9f0 [origin/main] chore: update deps
```

### 8.6 — Cleaning Up Remote-Tracking Branches

When branches are deleted on GitHub (after merging PRs), your local Git still knows about them as `origin/feature/old-branch`. Clean them up:

```bash
# Remove remote-tracking branches that no longer exist on the remote
git fetch --prune
# or
git remote prune origin

# See which remote-tracking branches are stale:
git remote prune origin --dry-run

# Automatically prune on every fetch:
git config --global fetch.prune true
```

---

<a name="chapter-9"></a>
## Chapter 9 — The Fork & Pull Request Workflow

### 9.1 — Forking vs Direct Access

**Fork:** Create a copy of someone else's repo under your own GitHub account. You push to your fork, then open a PR to the original. Used for open-source contributions.

**Direct access:** You have write access to the repo. Push feature branches directly, open PRs from `feature/branch` → `main`. This is what you do on your own repos.

### 9.2 — Setting Up for Open Source Contribution

```bash
# 1. Fork on GitHub (click Fork button on the original repo)

# 2. Clone YOUR fork
git clone git@github.com:pxtitan/awesome-library.git
cd awesome-library

# 3. Add the original as upstream
git remote add upstream git@github.com:original-author/awesome-library.git

git remote -v
# origin    git@github.com:pxtitan/awesome-library.git (fetch/push)
# upstream  git@github.com:original-author/awesome-library.git (fetch/push)
```

### 9.3 — Syncing Your Fork

```bash
# Fetch latest from the original
git fetch upstream

# Merge (or rebase) into your main
git switch main
git merge upstream/main
# or for clean linear history:
git rebase upstream/main

# Push the updated main to your fork
git push origin main
```

### 9.4 — Creating a Quality Pull Request

A PR is a conversation, not just a code dump. Write it like a technical document:

**Good PR description template:**
```markdown
## What
Brief description of what this PR does.

## Why
Context: why is this change needed? Link to the issue/ticket.
Closes #14

## How
Brief explanation of the technical approach, especially if non-obvious.

## Testing
How to verify this works. Screenshots for UI changes.

## Checklist
- [x] Tests pass
- [x] No console errors
- [x] Mobile tested
- [x] Accessibility checked
```

### 9.5 — Draft PRs

Open a PR as a "Draft" when work is in progress but you want:
- Early feedback on approach
- A visible record of in-progress work
- CI to run on every push

```bash
# Via GitHub CLI:
gh pr create --draft --title "feat: hero section" --body "WIP - starting hero animation work"

# Convert to ready when done:
gh pr ready <pr-number>
```

### 9.6 — Responding to Review Comments

```bash
# Reviewer requested changes. Make the changes, commit:
git add src/components/HeroSection.tsx
git commit -m "fix: address PR review - use opacity transition instead of visibility"

# Push to the same branch — the PR updates automatically
git push origin feature/hero-section
```

Don't create new PRs for review feedback. Push to the same branch.

### 9.7 — Resolving PR Conflicts

**Option 1: GitHub's web editor** — for simple conflicts in markdown/config files, GitHub's web interface lets you resolve inline.

**Option 2: Locally (preferred for code conflicts):**
```bash
git switch feature/hero-section
git fetch origin
git rebase origin/main    # Or merge origin/main, your choice

# Resolve any conflicts, then:
git push --force-with-lease origin feature/hero-section
# The PR updates with the resolved conflicts
```

---

<a name="chapter-10"></a>
## Chapter 10 — GitHub-Specific Features

### 10.1 — Issues

**Labels** — create your own for projects:
- `bug`, `feature`, `enhancement`, `client-feedback`, `blocked`, `revision-1`, `revision-2`

**Milestones** — group issues into deliverables:
- `Phase 1 - Launch`, `Client Review Round 1`, `v2.0`

**Issue templates** — go to `.github/ISSUE_TEMPLATE/`:

```markdown
---
name: Client Revision Request
about: Track a revision from client feedback
labels: client-feedback
---

**Revision Description**
What needs to change:

**Reference**
Link to Figma, email, or document:

**Acceptance Criteria**
How we know it's done:
```

### 10.2 — Linking Commits & PRs to Issues

Magic keywords in commit messages and PR bodies that auto-close issues when merged to `main`:

```
Closes #12
Fixes #12
Resolves #12

# Multiple issues:
Closes #12, closes #14

# Cross-repo:
Closes pxtitan/other-repo#5
```

### 10.3 — GitHub Projects

GitHub's built-in kanban board. For solo freelance, set up one board per client:

Columns: `Backlog` → `In Progress` → `In Review` → `Done`

Add issues as cards. When you close an issue, it auto-moves to Done (configure automation in board settings).

### 10.4 — README Best Practices

```markdown
# Project Name

Brief, honest one-line description.

![Build Status](https://github.com/pxtitan/repo/actions/workflows/build.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-blue)

## Overview
What this project does and who it's for. 2-3 sentences.

## Stack
- React 18 + Vite 5
- TypeScript 5
- Tailwind CSS 3
- Deployed on GitHub Pages

## Local Development
```bash
git clone git@github.com:pxtitan/repo.git
cd repo
npm install
npm run dev
```

## Deployment
Deployed automatically via GitHub Actions on push to `main`.
Live at: https://pxtitan.tech

## License
MIT
```

### 10.5 — GitHub Pages Setup

Three ways to deploy GitHub Pages:

1. **From `main` branch, `/ (root)` folder** — simplest, for static HTML
2. **From `main` branch, `/docs` folder** — for documentation sites
3. **From GitHub Actions** — recommended for Vite/React apps (Chapter 11 covers this)

For Vite projects: use GitHub Actions deploy (Chapter 11.3 Workflow #2) — it handles the build step correctly.

### 10.6 — Releases & Tags

```bash
# Lightweight tag (just a pointer, no extra metadata)
git tag v1.0.0

# Annotated tag (recommended — has its own object, message, tagger)
git tag -a v1.0.0 -m "Version 1.0.0 — initial client delivery"

# List tags
git tag

# Push a specific tag to GitHub
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete a tag locally
git tag -d v1.0.0

# Delete a tag remotely
git push origin --delete v1.0.0
```

On GitHub: go to Releases → Create Release → choose a tag → write release notes → publish. This creates a downloadable archive and a visible milestone in the repo.

### 10.7 — GitHub CLI (gh)

```bash
# Install (Windows via winget):
winget install --id GitHub.cli

# Authenticate
gh auth login

# Common commands:
gh repo clone pxtitan/studio-website
gh pr create --title "feat: hero section" --body "Adds animated hero"
gh pr list
gh pr view 5
gh pr checkout 5          # Check out PR #5 locally to test
gh pr merge 5 --squash    # Squash-merge PR #5
gh issue create --title "Mobile nav fix" --label bug
gh issue list
gh issue close 12
gh release create v1.0.0 --title "v1.0 — Launch" --notes "Initial delivery"
```

---

<a name="chapter-11"></a>
## Chapter 11 — GitHub Actions & CI/CD (Complete Introduction)

This is the other chapter to study deeply. Most self-taught devs copy-paste YAML without understanding it. After this chapter, you'll write it from scratch.

### 11.1 — What CI/CD Actually Means

**Continuous Integration (CI):** Every push to GitHub automatically triggers a build and test run. If it fails, you know immediately — before deploying. The goal: never let a broken build reach `main`.

**Continuous Deployment (CD):** When CI passes on `main`, automatically deploy to production. Zero manual steps between "merged PR" and "live on the internet."

**Why it matters for a solo freelancer:**
- A client clicks your link 10 minutes after you pushed a typo fix — CI caught the broken build, the old working version is still live
- You sleep at night knowing every merge to `main` is deployable
- You stop manually running `npm run build && npm run deploy` — the machine does it

### 11.2 — GitHub Actions Fundamentals

#### Workflow File Anatomy

All workflow files live in `.github/workflows/` and use YAML.

```yaml
name: CI                           # Display name in GitHub UI

on:                                # TRIGGERS — when does this run?
  push:
    branches: [main]               # Run on push to main
  pull_request:
    branches: [main]               # Run on PRs targeting main
  workflow_dispatch:               # Manual trigger button in GitHub UI

jobs:                              # Groups of steps that run together
  build:                           # Job name (you choose)
    runs-on: ubuntu-latest         # The runner (virtual machine environment)
    
    steps:                         # Sequential tasks within the job
      - name: Checkout code        # Step display name
        uses: actions/checkout@v4  # Use a pre-built action

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'       # Parameters for the action

      - name: Install dependencies
        run: npm ci                # Run a shell command

      - name: Run build
        run: npm run build
```

#### Triggers Deep Dive

```yaml
on:
  push:
    branches: [main, 'release/**']
    paths: ['src/**', 'package.json']   # Only trigger if these paths changed

  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

  schedule:
    - cron: '0 9 * * 1'                 # Every Monday at 9 AM UTC

  workflow_dispatch:
    inputs:
      environment:
        description: 'Deploy to which environment?'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]
```

#### Jobs, Steps, and Parallelism

```yaml
jobs:
  lint:                        # Job 1: runs in parallel with 'test'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint

  test:                        # Job 2: runs in parallel with 'lint'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test

  deploy:
    runs-on: ubuntu-latest
    needs: [lint, test]        # WAIT for lint and test to pass before deploying
    if: github.ref == 'refs/heads/main'    # Only deploy from main
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - run: npm run deploy
```

### 11.3 — Real Workflows (Full YAML, Line by Line)

#### Workflow 1: Lint + Build Check on Every PR

```yaml
# .github/workflows/ci.yml

name: CI — Lint & Build

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  lint-and-build:
    name: Lint, Type Check & Build
    runs-on: ubuntu-latest

    steps:
      # 1. Check out the code at the commit/branch that triggered this run
      - name: Checkout
        uses: actions/checkout@v4

      # 2. Set up Node.js — use 'lts/*' to always use current LTS version
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'            # Built-in npm cache (faster than manual caching)

      # 3. Install dependencies
      # 'npm ci' is for CI: installs from package-lock.json exactly, fails if lock is out of date
      # Faster and more reliable than 'npm install' in CI
      - name: Install dependencies
        run: npm ci

      # 4. Run ESLint
      - name: Lint
        run: npm run lint

      # 5. TypeScript type check (without emitting output)
      - name: Type check
        run: npx tsc --noEmit

      # 6. Build — confirms production bundle compiles without errors
      - name: Build
        run: npm run build
        env:
          # Vite env variables for build (if needed)
          VITE_API_URL: ${{ vars.VITE_API_URL }}
```

Add this to your `package.json` if you haven't:
```json
{
  "scripts": {
    "lint": "eslint . --ext .ts,.tsx --report-unused-disable-directives --max-warnings 0",
    "build": "tsc && vite build"
  }
}
```

Now every PR gets a green/red check next to each commit. You can configure branch protection to require this check to pass before merging.

#### Workflow 2: Deploy to GitHub Pages on Push to Main

This is the key workflow for your pxtitan.tech, ARMCS, and Kofi projects.

```yaml
# .github/workflows/deploy.yml

name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:           # Allow manual deployment from GitHub UI

# Required permissions to deploy to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow only one deployment at a time — cancels previous in-progress deploys
concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build
        env:
          # If your Vite app uses a custom base path (e.g., /repo-name/ for project pages)
          # For a custom domain (pxtitan.tech), base should be '/'
          VITE_BASE_URL: '/'

      # The built output is in ./dist by default for Vite
      - name: Setup Pages
        uses: actions/configure-pages@v4

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: './dist'         # Your Vite build output directory

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

**One-time setup in GitHub repo settings:**
- Settings → Pages → Source: select "GitHub Actions" (not a branch)

For custom domain (`pxtitan.tech`):
- Settings → Pages → Custom Domain: enter `pxtitan.tech`
- Create a `CNAME` file in your `public/` folder containing `pxtitan.tech`

#### Workflow 3: Run Tests on Every Push (Vitest)

```yaml
# .github/workflows/test.yml

name: Tests

on:
  push:
    branches: [main, 'feature/**']
  pull_request:
    branches: [main]

jobs:
  test:
    name: Unit Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test -- --run     # --run: non-interactive, exit after tests
        
      # Optional: generate coverage report
      - name: Run tests with coverage
        run: npm test -- --run --coverage
        
      # Optional: upload coverage to Codecov
      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
```

Your `package.json`:
```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

#### Workflow 4: Deploy to Vercel/Netlify

Most Vercel/Netlify projects auto-deploy via their platform integrations (connect your GitHub repo in their dashboard). For manual control via Actions:

```yaml
# .github/workflows/deploy-vercel.yml

name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

> 💡 **Tip:** For most solo projects, let Vercel/Netlify handle deployment via their GitHub App integration. It's zero-config. Use the manual Actions approach only when you need custom build steps or deployment conditions.

### 11.4 — Secrets & Environment Variables

**Secrets:** Encrypted values stored in GitHub, injected into workflow runs. Never visible in logs.

**Setting secrets:**
- Repo → Settings → Secrets and variables → Actions → New repository secret

**Using secrets in workflows:**
```yaml
steps:
  - name: Deploy
    run: npm run deploy
    env:
      API_KEY: ${{ secrets.API_KEY }}
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

**Variables (non-secret configuration):**
```yaml
# Repository variables (not secret, visible in logs)
env:
  VITE_API_URL: ${{ vars.VITE_API_URL }}
  VITE_SITE_NAME: ${{ vars.VITE_SITE_NAME }}
```

**Environment-specific secrets:**
Create GitHub Environments (Settings → Environments) like `staging` and `production`, each with their own secrets. Reference in workflows:

```yaml
jobs:
  deploy:
    environment: production          # Uses production environment's secrets
    steps:
      - run: deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}   # 'production' environment's API_KEY
```

**⚠️ Danger: If you accidentally commit a secret:**
1. Immediately rotate/revoke the secret (change the API key, token, password — assume it's compromised)
2. Remove it from history (see Chapter 12)
3. Add the `.env` file to `.gitignore`
4. Commit the updated `.gitignore`
Rewriting history alone is **not enough** if the commit was ever pushed — GitHub's cache and any forks/clones may still have it.

### 11.5 — Caching for Faster Builds

Without caching, every workflow run installs all `node_modules` fresh — often 30-60 seconds. With caching, subsequent runs skip the install step if `package-lock.json` hasn't changed.

The `actions/setup-node@v4` action has built-in caching support (the simplest approach):

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 'lts/*'
    cache: 'npm'           # Automatically caches ~/.npm
```

For manual cache control with `actions/cache`:

```yaml
- name: Cache node modules
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

The `key` includes a hash of `package-lock.json`. If lockfile changes, cache is invalidated and recreated. Typically saves 45-90 seconds per run.

### 11.6 — Status Badges

Add a build status badge to your README:

```markdown
![CI](https://github.com/pxtitan/studio-website/actions/workflows/ci.yml/badge.svg)
![Deploy](https://github.com/pxtitan/studio-website/actions/workflows/deploy.yml/badge.svg)
```

Get the badge URL from GitHub: Actions → select workflow → three-dot menu → Create status badge.

---

<a name="chapter-12"></a>
## Chapter 12 — Cleaning Sensitive Data & History Rewriting

### 12.1 — The Problem with "Just Delete It"

```bash
# You accidentally committed your .env file:
git add .env    # Oops
git commit -m "initial setup"

# Realized the mistake. This does NOT help:
git rm .env
git commit -m "remove .env"
```

The `.env` file is still in the commit history. Anyone with access to the repo can run `git log` and `git show <old-commit-hash>` to retrieve it. If the repo was ever public or was pushed to GitHub, **GitHub may have cached the content**. Assume the secret is compromised. Rotate it immediately.

### 12.2 — git filter-repo (Modern Tool)

`git filter-repo` is the currently recommended tool (the old `git filter-branch` is deprecated and dangerous).

```bash
# Install (Python required):
pip install git-filter-repo
# or on Windows:
pip3 install git-filter-repo

# Remove a file from ALL history:
git filter-repo --path .env --invert-paths

# Remove a folder from all history:
git filter-repo --path secrets/ --invert-paths

# Remove a file matching a pattern:
git filter-repo --path-regex '.*\.env.*' --invert-paths
```

**⚠️ Warning:** `filter-repo` rewrites every commit. All commit SHAs change. If others have cloned this repo, they need to re-clone. You cannot simply pull the new history.

After running `filter-repo`:
```bash
# Verify the file is gone from all history:
git log --all --full-history -- .env
# Should return nothing

# Force-push the rewritten history to GitHub:
git push origin --force --all
git push origin --force --tags
```

Then immediately:
1. Go to GitHub → repo Settings → and clear GitHub's caches
2. Contact GitHub Support if the repo was public (they can purge cached data)
3. **Rotate the compromised secret** — the AWS key, API token, password — revoke the old one and generate a new one

### 12.3 — BFG Repo-Cleaner

Alternative to `filter-repo`, often faster for large repositories.

```bash
# Download: https://rtyley.github.io/bfg-repo-cleaner/
# Requires Java

# Remove a specific file from all history
java -jar bfg.jar --delete-files .env

# Remove all files larger than 50MB from history
java -jar bfg.jar --strip-blobs-bigger-than 50M

# Replace text content in history (for passwords committed in code)
echo "my-secret-password" > passwords.txt
java -jar bfg.jar --replace-text passwords.txt

# After BFG, run Git's garbage collection:
git reflog expire --expire=now --all
git gc --prune=now --aggressive

git push origin --force --all
```

### 12.4 — Preventing Future Incidents

Install `git-secrets` or `gitleaks` as pre-commit hooks to catch secrets before they're committed:

```bash
# Using husky + detect-secrets:
npm install --save-dev husky
npx husky init
echo "npx detect-secrets-hook --baseline .secrets.baseline" > .husky/pre-commit
```

Or use GitHub's built-in **Secret Scanning** (Settings → Code security → Secret scanning) — it scans every push and alerts you if it detects common secret patterns.

---

<a name="chapter-13"></a>
## Chapter 13 — Advanced Git Tools

### 13.1 — git bisect

Binary search through your commit history to find which commit introduced a bug.

```bash
# Scenario: The site looks wrong but you don't know which commit broke it.
# You know it worked 2 weeks ago.

# Start bisect
git bisect start

# Mark current state as bad (has the bug)
git bisect bad

# Mark a known-good commit (2 weeks ago, before the bug)
git bisect good v1.0.0
# or by hash:
git bisect good a1b2c3d

# Git checks out a commit halfway between good and bad.
# Output:
# Bisecting: 8 revisions left to test after this (roughly 3 steps)
# [4e5f6a7] feat: update hero animation timing

# Test the site. Is the bug present?
# If YES (still bad):
git bisect bad

# If NO (this commit is fine):
git bisect good

# Git continues halving the range. After ~3-4 rounds:
# Output:
# a1b2c3d is the first bad commit
# commit a1b2c3d...
# Author: Pratham <pratham@pxtitan.tech>
# Date:   Mon Jun 23 14:00:00 2026 +0530
#     chore: upgrade tailwind to v4

# End bisect and return to HEAD
git bisect reset
```

Git bisect turns "which of 100 commits broke this?" into 7 tests. Invaluable for debugging regressions.

### 13.2 — git blame

See who last changed each line of a file, and when.

```bash
git blame src/components/Nav.tsx

# Output:
a1b2c3d4 (Pratham          2026-06-20 14:22:00 +0530  1) import React from 'react';
7d8e9f0a (Pratham          2026-06-25 09:15:00 +0530  2) 
4c5d6e7f (Pratham          2026-06-28 11:30:00 +0530  3) function Nav() {
# ...

# See blame with commit message context:
git log -p src/components/Nav.tsx

# See all commits that touched a file:
git log --oneline --follow src/components/Nav.tsx

# See blame ignoring whitespace changes:
git blame -w src/components/Nav.tsx

# See blame for a specific range of lines:
git blame -L 10,25 src/components/Nav.tsx
```

### 13.3 — git log Mastery

```bash
# Basic graph
git log --oneline --graph --all --decorate

# Show commits by a specific author
git log --author="Pratham" --oneline

# Show commits since a date
git log --since="2026-06-01" --oneline

# Show commits before a date
git log --until="2026-06-30" --oneline

# Search commit messages for a keyword
git log --grep="hero" --oneline

# Show commits that changed a specific file
git log --follow --oneline src/components/Nav.tsx

# Show the actual diff for each commit
git log -p src/components/Nav.tsx

# Custom format
git log --pretty=format:"%C(yellow)%h%Creset %C(cyan)%an%Creset %C(green)%ar%Creset %s"

# Count commits per author
git shortlog -sn

# Show files changed in each commit
git log --stat --oneline
```

### 13.4 — git worktree

Check out multiple branches simultaneously in separate folders, without stashing.

```bash
# Scenario: You're deep in feature/hero work. A client urgently needs a hotfix on main.
# Instead of stashing and switching, add a worktree:

git worktree add ../hotfix-workspace main
# Creates a new directory ../hotfix-workspace with main checked out

cd ../hotfix-workspace
# Make the hotfix
git add .
git commit -m "fix: footer email link on production site"
git push origin main

# Back in your main workspace, nothing changed
cd ../studio-website

# When done with the hotfix worktree:
git worktree remove ../hotfix-workspace
```

Each worktree is a separate directory with a separate working tree, but they all share the same `.git` repository. You can have as many worktrees as you need. Branches can't be checked out in more than one worktree at a time.

### 13.5 — Submodules

Submodules embed another Git repo inside yours. The outer repo stores a reference to a specific commit of the inner repo.

```bash
# Add a submodule
git submodule add git@github.com:pxtitan/design-tokens.git src/design-tokens

# Clone a repo that has submodules
git clone --recurse-submodules git@github.com:pxtitan/studio-website.git

# After a regular clone (forgot --recurse-submodules):
git submodule update --init --recursive

# Update all submodules to their latest commit:
git submodule update --remote
```

**Why most devs avoid submodules:** They add complexity. Forgetting `--recurse-submodules` on clone is a common mistake. Team members often push changes without updating submodule references. For most projects, NPM packages or a monorepo are better alternatives. Only use submodules if you have a genuine need to version-lock a separate repository.

### 13.6 — Git Hooks & Husky

Git hooks are scripts that run automatically at certain points in the Git lifecycle.

Common hooks:
- `pre-commit` — runs before every commit (good for linting)
- `commit-msg` — validates the commit message format
- `pre-push` — runs before every push (good for tests)

Without tooling, hooks live in `.git/hooks/` and aren't committed to the repo. **Husky** makes hooks committable:

```bash
# Install husky
npm install --save-dev husky
npx husky init

# .husky/pre-commit (runs eslint before every commit)
#!/usr/bin/env sh
npx lint-staged

# Install lint-staged to only lint changed files
npm install --save-dev lint-staged
```

Add to `package.json`:
```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,json,md}": ["prettier --write"]
  }
}
```

Now every `git commit` automatically lints and formats your changed files. Bad code can't be committed.

---

<a name="chapter-14"></a>
## Chapter 14 — Git for a Solo Freelancer (Practical Workflow Design)

### 14.1 — Day-to-Day Workflow for Pxtitan Studio

```
Morning:
  git pull --rebase origin main      # Get latest

Start new work:
  git switch -c feature/client-task-description

During work:
  git add -p                         # Stage atomically
  git commit -m "feat: ..."          # Commit frequently with good messages

End of work session:
  git push -u origin feature/...     # Push the branch (backup + CI runs)

Ready for review (even solo):
  gh pr create --title "..." --body "..."

Merge:
  (GitHub UI) Squash and merge → PR into main
  (GitHub) Delete the feature branch

Cleanup:
  git switch main
  git pull --rebase
  git branch -d feature/client-task-description  # Delete local branch
  git fetch --prune                              # Remove stale remote tracking
```

### 14.2 — Branch Naming for Client Projects

```
feature/armcs-hero-animation
feature/armcs-mobile-nav
fix/kofi-contact-form-submit
fix/kofi-image-gallery-loading
chore/armcs-dependency-updates
release/armcs-v2-delivery
revision/client-feedback-round-2
```

### 14.3 — Client-Facing Commit Messages

Commits on `main` (after squash-merge) become your project changelog. Write them as if a client could read them:

```
# Good — understandable without technical context
feat: add contact form with email notifications
fix: hero section now loads correctly on iPhone Safari
chore: improve site loading speed by 40%
feat: add testimonials section with client photos
fix: form submission now works on all mobile browsers

# Bad — opaque to non-devs
refactor: migrate from CRA to Vite
fix: resolve z-index stacking context issue on ::before pseudoelement
chore: update eslint config for new parser options
```

The commit message is the first thing a client sees if they ever look at the repo. Write for them, not for yourself.

### 14.4 — Tagging Milestone Deliveries

```bash
# When delivering Phase 1 to a client:
git tag -a v1.0.0 -m "Phase 1 delivery — homepage, about, contact sections"
git push origin v1.0.0

# Create a GitHub Release from this tag (with description + assets if needed)
gh release create v1.0.0 --title "Phase 1 Delivery" \
  --notes "Includes: homepage with hero animation, about section, contact form. 
Design matches Figma handoff v1.3 (link).
Tested on: Chrome, Firefox, Safari, iOS Safari, Chrome Android."
```

Now the client can always point to "v1.0.0" as the agreed-upon delivered state. Any revisions become v1.1, v1.2, etc. This protects you in scope discussions.

### 14.5 — Using Issues for Client Feedback

Create one issue per revision request:

```
Title: [ARMCS] Hero button color doesn't match brand guide
Labels: client-feedback, revision-2
Body:
  Client comment: "The hero CTA button should be #E84040, not #E85050."
  Reference: Email from client dated 2026-06-28
  Acceptance: Button matches #E84040 in Figma v1.4
```

Then when you fix it:
```bash
git commit -m "fix: hero CTA button color corrected to #E84040

Fixes #18"
```

Issue auto-closes on merge. You have a complete, date-stamped record of every revision request and when it was resolved. Invaluable for "but I thought that was already fixed" conversations.

### 14.6 — Repo Ownership and Client Delivery

**Best practice for delivered client projects:**
1. Keep the repo in your GitHub account during development (you control it)
2. On final delivery, transfer the repo to the client's GitHub organization (Settings → Transfer Repository)
3. Keep a fork in your own account for portfolio purposes (get client permission first)
4. Document the deployment setup (custom domain DNS, GitHub Pages/Vercel settings) in the README

**Private repos:** Always use private repos for client work during development. Make public only for personal portfolio projects or open source. Private repos are free on GitHub.

---

<a name="chapter-15"></a>
## Chapter 15 — Tips, Tricks & Gotchas

### Tip 1: git commit --amend --no-edit

```bash
# You committed but forgot to add a file, or left a console.log in
git add src/utils/api.ts          # Stage the fix
git commit --amend --no-edit      # Add to last commit, keep same message

# ⚠️ Only if the commit hasn't been pushed. If it has, use --force-with-lease after.
```

### Tip 2: .gitignore Not Working on Already-Tracked Files

Adding a file to `.gitignore` does NOT stop tracking it if Git already knows about it. You must remove it from the index first:

```bash
# Remove from tracking (keeps the file on your disk)
git rm -r --cached .
git add .
git commit -m "chore: fix gitignore for node_modules"

# Or remove a specific file from tracking:
git rm --cached .env
git add .gitignore
git commit -m "chore: stop tracking .env file"
```

### Tip 3: git pull Causing Unexpected Merge Commits

If you see commits like `Merge branch 'main' of github.com:...` in your history, it means `git pull` is doing a merge instead of a rebase. Fix it globally:

```bash
git config --global pull.rebase true
```

Now `git pull` will rebase your local commits on top of the remote's, keeping history linear.

### Tip 4: --force-with-lease as Your Default

Never use `git push --force`. Always use:
```bash
git push --force-with-lease
```

Set an alias so you never accidentally use the dangerous version:
```bash
git config --global alias.pushf "push --force-with-lease"
git pushf origin feature/hero-section
```

### Tip 5: Large File Mistakes

```bash
# Scenario: You committed a 150MB video file. Push is failing.

# Remove it from history:
git filter-repo --path assets/client-intro-video.mp4 --invert-paths
git push origin --force --all

# Going forward, use Git LFS for genuinely large binary assets:
git lfs install
git lfs track "*.mp4" "*.mov" "*.psd" "*.zip"
git add .gitattributes
git commit -m "chore: configure Git LFS for large assets"
```

Git LFS stores large files on a separate server and keeps just a pointer in your repo. Your clone stays fast; large assets are downloaded on-demand.

### Tip 6: git log --oneline --graph --all as a Daily Habit

```bash
# Add it as an alias:
git config --global alias.lg "log --oneline --graph --all --decorate"

# Run it every morning to see the state of your entire repo at a glance:
git lg

# Output:
* a1b2c3d (HEAD -> feature/contact, origin/feature/contact) feat: form validation
* 7d8e9f0 feat: contact form layout
| * 4c5d6e7 (origin/main, main) chore: update dependencies
|/
* 2a3b4c5 feat: hero section
* 1b2c3d4 Initial commit
```

You see all branches, where HEAD is, which branches are ahead/behind their remotes.

### Tip 7: Detached HEAD Confusion

```bash
# You see:
# HEAD detached at a1b2c3d

# This happens when you:
# - git checkout <commit-hash>
# - git checkout <tag>
# - git bisect is running

# To get back to your branch safely (discarding any commits you made in detached state):
git switch main

# To KEEP commits you made while detached:
git switch -c new-branch-name
# Then merge or cherry-pick back to main
```

### Tip 8: Deleting Branches — Local vs Remote

```bash
# Deleting on GitHub (web UI or after PR merge) does NOT delete your local copy
# Deleting locally does NOT delete the remote

# Delete local branch:
git branch -d feature/hero-section      # Safe: only if merged
git branch -D feature/hero-section      # Force: even if not merged

# Delete remote branch:
git push origin --delete feature/hero-section
# or:
git push origin :feature/hero-section

# Delete the remote tracking reference locally (after it's been deleted on remote):
git fetch --prune
```

### Tip 9: .gitkeep for Empty Directories

Git tracks files, not directories. An empty folder is invisible to Git. Convention: add a `.gitkeep` file (the name is just convention, not a Git feature):

```bash
mkdir src/assets/client-logos
touch src/assets/client-logos/.gitkeep
git add src/assets/client-logos/.gitkeep
git commit -m "chore: add placeholder for client logo directory"
```

### Tip 10: Multiple GitHub Accounts on One Machine

Configure SSH to use different keys for different accounts:

```bash
# ~/.ssh/config
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
```

```bash
# Personal repo — use 'github-personal' as the host:
git clone git@github-personal:pxtitan/studio-website.git

# Work repo — use 'github-work' as the host:
git clone git@github-work:client-company/project.git

# Update existing remote URL to use the right host:
git remote set-url origin git@github-personal:pxtitan/studio-website.git
```

### Tip 11: gh pr checkout

```bash
# Check out someone else's open PR locally to test it:
gh pr checkout 42
# Git creates a local branch from the PR and checks it out
# Test the PR, then switch back to main
git switch main
```

---

<a name="chapter-16"></a>
## Chapter 16 — Cheat Sheet (Quick Reference)

### Setup & Configuration

| Command | Description |
|---|---|
| `git config --global user.name "Name"` | Set your name |
| `git config --global user.email "email"` | Set your email |
| `git config --global init.defaultBranch main` | Default branch name |
| `git config --global pull.rebase true` | Rebase on pull by default |
| `git config --list --show-origin` | See all config and their source files |
| `git config --global alias.lg "log --oneline --graph --all"` | Create alias |

### Daily Use

| Command | Description |
|---|---|
| `git status` | See what's changed, staged, untracked |
| `git add -p` | Interactively stage hunks |
| `git diff` | Unstaged changes |
| `git diff --staged` | Staged changes (what will be committed) |
| `git commit -m "type: message"` | Commit with message |
| `git commit --amend --no-edit` | Add to last commit, keep message |
| `git commit -v` | Commit with diff in editor |
| `git log --oneline --graph --all` | Visual commit history |
| `git stash push -m "description"` | Save uncommitted work |
| `git stash pop` | Restore most recent stash |

### Branching

| Command | Description |
|---|---|
| `git switch -c feature/name` | Create and switch to new branch |
| `git switch main` | Switch to existing branch |
| `git branch -a` | List all branches (local + remote) |
| `git branch -d feature/name` | Delete merged branch |
| `git branch -D feature/name` | Force-delete branch |
| `git branch -vv` | Show tracking relationships |

### Merging & Rebasing

| Command | Description |
|---|---|
| `git merge feature/name` | Merge branch into current |
| `git merge --no-ff feature/name` | Force merge commit |
| `git merge --abort` | Abort in-progress merge |
| `git rebase main` | Rebase current branch onto main |
| `git rebase -i HEAD~5` | Interactive rebase last 5 commits |
| `git rebase --continue` | Continue after resolving conflict |
| `git rebase --abort` | Abort rebase entirely |
| `git cherry-pick <hash>` | Apply single commit to current branch |

### Undoing Things

| Command | Description |
|---|---|
| `git restore <file>` | Discard working directory changes |
| `git restore --staged <file>` | Unstage a file |
| `git reset --soft HEAD~1` | Uncommit, keep staged |
| `git reset --mixed HEAD~1` | Uncommit, keep unstaged (default) |
| `git reset --hard HEAD~1` | Uncommit, discard changes **⚠️** |
| `git revert <hash>` | Undo commit by creating new commit (safe) |
| `git reflog` | See all recent HEAD positions |
| `git clean -n` | Dry run: show untracked files to delete |
| `git clean -fd` | Delete untracked files and directories **⚠️** |

### Remotes

| Command | Description |
|---|---|
| `git remote -v` | List remotes |
| `git remote add origin <url>` | Add remote |
| `git fetch origin` | Download remote changes (no merge) |
| `git pull --rebase` | Fetch + rebase local commits |
| `git push -u origin branch` | Push and set tracking upstream |
| `git push --force-with-lease` | Safe force push |
| `git fetch --prune` | Remove stale remote tracking branches |
| `git push origin --delete branch` | Delete remote branch |

### Advanced

| Command | Description |
|---|---|
| `git bisect start/good/bad/reset` | Binary search for bug-introducing commit |
| `git blame <file>` | See who changed each line |
| `git log --grep="keyword"` | Search commit messages |
| `git log --follow -p <file>` | Full diff history for a file |
| `git worktree add ../dir branch` | Check out branch in separate directory |
| `git tag -a v1.0.0 -m "message"` | Create annotated tag |
| `git filter-repo --path file --invert-paths` | Remove file from all history |
| `git submodule update --init --recursive` | Initialize submodules after clone |

---

### Conflict Resolution Shortcuts

```bash
git checkout --ours <file>     # Take current branch's version of whole file
git checkout --theirs <file>   # Take incoming branch's version of whole file
git add <file>                 # Mark file as resolved
git merge --abort              # Abandon the merge entirely
git rebase --abort             # Abandon the rebase entirely
git mergetool                  # Open visual merge tool
```

---

### Decision Tree: "I Want to Undo X"

```
I want to undo...

├── Staged changes (not committed)
│     └── git restore --staged <file>

├── Working directory changes (not staged)
│     └── git restore <file>    ⚠️ permanent

├── The last commit (not pushed)
│   ├── Keep changes staged:     git reset --soft HEAD~1
│   ├── Keep changes unstaged:   git reset --mixed HEAD~1
│   └── Discard changes:         git reset --hard HEAD~1  ⚠️ permanent

├── The last commit (already pushed)
│     └── git revert HEAD    (creates new "undo" commit, safe)

├── A specific past commit (already pushed)
│     └── git revert <hash>

├── All uncommitted work (back to last commit)
│     └── git reset --hard HEAD  ⚠️ permanent

├── A wrong branch I'm on (without losing work)
│   ├── Stash work:      git stash
│   ├── Switch branch:   git switch correct-branch
│   └── Apply stash:     git stash pop

├── A commit made to the wrong branch (not pushed)
│   ├── Switch to right branch: git switch correct-branch
│   ├── Cherry-pick commit:     git cherry-pick <hash>
│   └── Remove from wrong:      git switch wrong-branch && git reset --hard HEAD~1

├── A "lost" commit after bad reset
│     └── git reflog → find hash → git reset --hard <hash>

└── A deleted branch
      └── git reflog → find last commit hash → git switch -c branch-name <hash>
```

---

### GitHub Actions Quick-Reference YAML Snippets

#### Snippet 1: Lint & Build on PR

```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm run build
```

#### Snippet 2: Deploy to GitHub Pages

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with: { path: './dist' }
  deploy:
    needs: build
    environment: { name: github-pages, url: '${{ steps.d.outputs.page_url }}' }
    runs-on: ubuntu-latest
    steps:
      - uses: actions/deploy-pages@v4
        id: d
```

#### Snippet 3: Vitest Tests

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --run
```

#### Snippet 4: Manual Deploy with Environment Secrets

```yaml
name: Deploy to Production
on:
  workflow_dispatch:
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 'lts/*', cache: 'npm' }
      - run: npm ci
      - run: npm run build
        env:
          VITE_API_KEY: ${{ secrets.API_KEY }}
      - run: npm run deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

## Appendix: Recommended .gitconfig for Pratham

```gitconfig
[user]
    name = Pratham
    email = pratham@pxtitan.tech
    signingkey = YOUR_GPG_KEY_ID

[init]
    defaultBranch = main

[core]
    editor = code --wait
    excludesfile = ~/.gitignore_global
    autocrlf = false

[pull]
    rebase = true

[fetch]
    prune = true

[commit]
    gpgsign = true

[diff]
    colorMoved = zebra

[merge]
    conflictstyle = zdiff3

[rebase]
    autoStash = true
    autoSquash = true

[help]
    autocorrect = 30

[alias]
    st = status
    lg = log --oneline --graph --all --decorate
    ll = log --pretty=format:'%C(yellow)%h%Creset %C(blue)%an%Creset %C(green)%ar%Creset %s' --graph
    undo = reset --soft HEAD~1
    amend = commit --amend --no-edit
    pushf = push --force-with-lease
    br = branch --sort=-committerdate
    au = add -u
    back = switch -
```

---

*Built for Pxtitan Studio — ship clean code, maintain clean history.*
