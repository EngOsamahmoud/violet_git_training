# Git Fundamentals
## Complete Guide to Version Control with Git

---

# Module 1: Understanding Version Control

## What is Version Control?

Version control is a system that records changes to files over time, allowing you to:
- **Track history**: See who changed what and when
- **Revert changes**: Go back to any previous state
- **Collaborate**: Multiple people work on the same project
- **Branch**: Work on features independently
- **Backup**: Your code is safely stored

## Why Git?

| Feature | Benefit |
|---------|---------|
| **Distributed** | Every developer has full history locally |
| **Fast** | Most operations are local, no network needed |
| **Branching** | Lightweight, encourages experimentation |
| **Integrity** | SHA-1 checksums ensure data integrity |
| **Staging Area** | Fine-grained control over commits |

## Git vs Other Systems

```
Centralized (SVN):          Distributed (Git):
    ┌─────────┐              ┌─────────┐
    │ Server  │              │ Remote  │
    └────┬────┘              └────┬────┘
         │                        │
    ┌────┴────┐              ┌────┴────┐
    │         │              │         │
   Dev1     Dev2           Dev1      Dev2
  (working  (working      (full     (full
   copy)     copy)        repo)     repo)
```

---

# Module 2: Git Architecture

## The Three States

Git has three main states for your files:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Working    │     │   Staging    │     │    Local     │
│  Directory   │ ──► │    Area      │ ──► │  Repository  │
│              │     │   (Index)    │     │   (.git)     │
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │
   Modified             Staged              Committed
       │                    │                    │
       └─────── git add ────┘                    │
                            └──── git commit ────┘
```

### Working Directory
- Your actual files on disk
- Where you edit and create files
- Changes here are "untracked" or "modified"

### Staging Area (Index)
- Preparation area for your next commit
- Allows selective commits
- Changes here are "staged"

### Repository (.git directory)
- Database of all commits and history
- Contains all branches and tags
- Changes here are "committed"

## File Lifecycle

```
Untracked ──► Unmodified ──► Modified ──► Staged
    │              │             │           │
    │              │             │           │
    └── git add ───┴─────────────┴───────────┘
                                             │
                              git commit ────┘
                                             │
                              ┌──────────────┘
                              ▼
                          Committed
                         (Unmodified)
```

---

# Module 3: Initial Setup

## Installing Git

### Windows
```powershell
# Using winget
winget install Git.Git

# Or download from https://git-scm.com/download/win
```

### macOS
```bash
# Using Homebrew
brew install git

# Or Xcode Command Line Tools
xcode-select --install
```

### Linux
```bash
# Debian/Ubuntu
sudo apt install git

# Fedora
sudo dnf install git

# Arch
sudo pacman -S git
```

## Essential Configuration

### Identity Setup (Required)
```bash
# Set your name (appears in commits)
git config --global user.name "Manaf Alahmad"

# Set your email (must match GitLab email)
git config --global user.email "manaf@example.com"

# Verify settings
git config --list
git config user.name
git config user.email
```

### Recommended Settings
```bash
# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set default editor (VS Code)
git config --global core.editor "code --wait"

# Enable colored output
git config --global color.ui auto

# Set pull strategy to rebase
git config --global pull.rebase true

# Set push default to current branch
git config --global push.default current

# Configure line endings (Windows)
git config --global core.autocrlf true

# Configure line endings (Mac/Linux)
git config --global core.autocrlf input

# Create useful aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
```

### SSH Key Setup
```bash
# Generate new SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# Start SSH agent
eval "$(ssh-agent -s)"

# Add key to agent
ssh-add ~/.ssh/id_ed25519

# Copy public key (add to GitLab)
# Windows:
clip < ~/.ssh/id_ed25519.pub

# macOS:
pbcopy < ~/.ssh/id_ed25519.pub

# Linux:
cat ~/.ssh/id_ed25519.pub
# Then copy manually

# Test connection
ssh -T git@gitlab.com
```

---

# Module 4: Core Commands

## Creating Repositories

### Initialize New Repository
```bash
# Create new project directory
mkdir my-project
cd my-project

# Initialize Git repository
git init

# Output:
# Initialized empty Git repository in /path/to/my-project/.git/
```

### Clone Existing Repository
```bash
# Clone via SSH (recommended)
git clone git@gitlab.com:username/project.git

# Clone via HTTPS
git clone https://gitlab.com/username/project.git

# Clone to specific directory
git clone git@gitlab.com:username/project.git my-folder

# Clone specific branch
git clone -b develop git@gitlab.com:username/project.git
```

## Checking Status

### git status
```bash
# Full status
git status

# Short status
git status -s
# Output format:
# M  = modified (staged)
#  M = modified (not staged)
# MM = modified (staged + more changes)
# A  = new file (staged)
# ?? = untracked
# D  = deleted

# Example output:
# M  src/app.dart        # modified and staged
#  M lib/utils.dart      # modified, not staged
# ?? new_file.txt        # untracked
```

## Staging Changes

### git add
```bash
# Stage single file
git add filename.txt

# Stage multiple files
git add file1.txt file2.txt

# Stage all files in directory
git add src/

# Stage all changes (new, modified, deleted)
git add .
git add -A
git add --all

# Stage only modified and deleted (not new)
git add -u

# Interactive staging
git add -i

# Stage parts of a file (patches)
git add -p filename.txt
# Options: y=yes, n=no, s=split, q=quit
```

### git reset (Unstage)
```bash
# Unstage single file
git reset HEAD filename.txt
git restore --staged filename.txt  # Git 2.23+

# Unstage all files
git reset HEAD
git restore --staged .
```

## Committing Changes

### git commit
```bash
# Commit with editor for message
git commit

# Commit with inline message
git commit -m "Add user authentication feature"

# Commit with multi-line message
git commit -m "Add user authentication

- Implement login endpoint
- Add JWT token generation
- Create user session management"

# Stage and commit all modified files
git commit -am "Fix navigation bug"

# Amend last commit (change message or add files)
git add forgotten_file.txt
git commit --amend -m "Updated commit message"

# Amend without changing message
git commit --amend --no-edit
```

### Writing Good Commit Messages

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting (no code change)
- `refactor`: Code restructure
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**
```bash
# Feature
git commit -m "feat(auth): add biometric login support"

# Bug fix
git commit -m "fix(cart): resolve quantity update issue"

# Documentation
git commit -m "docs(readme): add installation instructions"

# Refactor
git commit -m "refactor(api): extract validation logic to separate module"
```

## Viewing History

### git log
```bash
# Full log
git log

# One line per commit
git log --oneline

# With graph
git log --oneline --graph

# All branches
git log --oneline --graph --all

# Limited number
git log -5
git log --oneline -10

# Filter by author
git log --author="Manaf"

# Filter by date
git log --since="2024-01-01"
git log --until="2024-06-30"
git log --since="2 weeks ago"

# Filter by message
git log --grep="fix"

# Filter by file
git log -- src/app.dart

# Show changes in each commit
git log -p

# Statistics
git log --stat
```

### git show
```bash
# Show specific commit
git show abc1234

# Show commit without diff
git show abc1234 --stat

# Show file at specific commit
git show abc1234:src/app.dart
```

### git diff
```bash
# Working directory vs staging
git diff

# Staging vs last commit
git diff --staged
git diff --cached

# Working directory vs last commit
git diff HEAD

# Between two commits
git diff abc1234 def5678

# Between branches
git diff main feature-branch

# Specific file
git diff src/app.dart

# Statistics only
git diff --stat

# Word-level diff
git diff --word-diff
```

---

# Module 5: Working with Remotes

## Understanding Remotes

```
Local Repository          Remote Repository
┌─────────────────┐       ┌─────────────────┐
│                 │       │                 │
│  Your Commits   │ push  │  Team Commits   │
│       ────────────────► │                 │
│                 │       │                 │
│                 │ pull  │                 │
│       ◄──────────────── │                 │
│                 │       │                 │
└─────────────────┘       └─────────────────┘
     (your PC)               (GitLab)
```

## Managing Remotes

### git remote
```bash
# List remotes
git remote
git remote -v  # with URLs

# Add remote
git remote add origin git@gitlab.com:username/project.git

# Add additional remote (e.g., fork)
git remote add upstream git@gitlab.com:original/project.git

# Change remote URL
git remote set-url origin git@gitlab.com:new-username/project.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin old-origin
```

## Syncing with Remote

### git fetch
```bash
# Fetch from default remote (origin)
git fetch

# Fetch from specific remote
git fetch upstream

# Fetch all remotes
git fetch --all

# Fetch and prune deleted branches
git fetch --prune
```

### git pull
```bash
# Pull = Fetch + Merge
git pull

# Pull from specific remote/branch
git pull origin main

# Pull with rebase (cleaner history)
git pull --rebase
git pull -r

# Pull and autostash changes
git pull --autostash
```

### git push
```bash
# Push current branch
git push

# Push to specific remote/branch
git push origin main

# Push and set upstream (first push)
git push -u origin feature-branch
git push --set-upstream origin feature-branch

# Push all branches
git push --all

# Push tags
git push --tags

# Force push (careful!)
git push --force
git push -f

# Force push with lease (safer)
git push --force-with-lease

# Delete remote branch
git push origin --delete feature-branch
```

---

# Module 6: Undoing Changes

## Discard Working Directory Changes

```bash
# Discard changes in single file
git checkout -- filename.txt
git restore filename.txt  # Git 2.23+

# Discard all changes
git checkout -- .
git restore .

# Discard untracked files
git clean -f

# Discard untracked files and directories
git clean -fd

# Preview what would be deleted
git clean -n
git clean -nd
```

## Reset Commits

```bash
# Soft reset: keep changes staged
git reset --soft HEAD~1

# Mixed reset (default): keep changes unstaged
git reset HEAD~1
git reset --mixed HEAD~1

# Hard reset: discard all changes
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard abc1234

# Reset to remote state
git reset --hard origin/main
```

### Reset Modes Explained

```
                    HEAD~1         HEAD (current)
                      │               │
                      ▼               ▼
commits:         ┌───────┐       ┌───────┐
                 │ A     │ ───── │ B     │
                 └───────┘       └───────┘

--soft:   Working: B changes    Staging: B changes    HEAD: A
--mixed:  Working: B changes    Staging: empty        HEAD: A
--hard:   Working: empty        Staging: empty        HEAD: A
```

## Revert Commits

```bash
# Create new commit that undoes changes
git revert abc1234

# Revert without committing immediately
git revert abc1234 --no-commit

# Revert merge commit
git revert -m 1 abc1234
```

## Recover Lost Commits

```bash
# View reflog (history of HEAD movements)
git reflog

# Recover to specific point
git reset --hard HEAD@{5}

# Create branch from lost commit
git branch recovered-branch abc1234
```

---

# Module 7: Practical Examples

## Example 1: Starting a New Project

```bash
# 1. Create project directory
mkdir my-flutter-app
cd my-flutter-app

# 2. Initialize Git
git init

# 3. Create initial files
echo "# My Flutter App" > README.md
echo "*.lock" > .gitignore

# 4. Stage and commit
git add .
git commit -m "Initial commit: add README and gitignore"

# 5. Add remote and push
git remote add origin git@gitlab.com:username/my-flutter-app.git
git push -u origin main
```

## Example 2: Daily Workflow

```bash
# Start of day: get latest changes
git pull

# Work on feature
# ... edit files ...

# Check what changed
git status
git diff

# Stage changes
git add src/feature.dart
git add lib/utils.dart

# Review staged changes
git diff --staged

# Commit
git commit -m "feat(feature): implement new functionality"

# Push to remote
git push
```

## Example 3: Fixing a Mistake

```bash
# Scenario: Committed wrong file

# Option 1: Amend last commit
git reset HEAD~1 --soft
git reset HEAD wrong_file.txt
git commit -m "Original message without wrong file"

# Option 2: Create fixing commit
git rm wrong_file.txt
git commit -m "chore: remove accidentally committed file"
```

## Example 4: Working with .gitignore

```bash
# Create .gitignore
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
.pub-cache/

# Build outputs
build/
dist/
*.js.map

# IDE
.idea/
.vscode/
*.swp

# Environment
.env
.env.local
*.local

# OS files
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Test coverage
coverage/
EOF

# If file is already tracked, remove from Git
git rm --cached file_to_ignore.txt
git commit -m "chore: stop tracking ignored file"
```

---

# Quick Reference

| Action | Command |
|--------|---------|
| Initialize repo | `git init` |
| Clone repo | `git clone <url>` |
| Check status | `git status` |
| Stage files | `git add <file>` |
| Stage all | `git add .` |
| Commit | `git commit -m "message"` |
| View history | `git log --oneline` |
| View changes | `git diff` |
| Pull changes | `git pull` |
| Push changes | `git push` |
| Discard changes | `git restore <file>` |
| Unstage | `git restore --staged <file>` |

---

**Next Module**: [02_branching_strategies.md](02_branching_strategies.md) - Learn professional branching workflows
