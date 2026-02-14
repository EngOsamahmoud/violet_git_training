# Git Cheatsheet
## Quick Reference for Essential Commands

---

# 🚀 Getting Started

## Configuration
```bash
# Set identity
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# View configuration
git config --list
git config user.name

# Set default branch
git config --global init.defaultBranch main

# Set editor
git config --global core.editor "code --wait"

# Useful aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
```

## Create Repository
```bash
# Initialize new repo
git init

# Clone existing repo
git clone <url>
git clone <url> <directory>
git clone -b <branch> <url>
```

---

# 📁 Basic Commands

## Check Status
```bash
git status          # Full status
git status -s       # Short status
```

## Stage Changes
```bash
git add <file>      # Stage specific file
git add .           # Stage all changes
git add -A          # Stage all (including deleted)
git add -p          # Interactive staging
```

## Commit Changes
```bash
git commit -m "message"       # Commit with message
git commit -am "message"      # Stage and commit
git commit --amend            # Modify last commit
git commit --amend --no-edit  # Amend without changing message
```

## View History
```bash
git log                       # Full log
git log --oneline            # One line per commit
git log --oneline --graph    # With graph
git log -n 5                 # Last 5 commits
git log --author="name"      # Filter by author
git log --since="2024-01-01" # Filter by date
git log -- <file>            # Filter by file
```

## View Changes
```bash
git diff                     # Unstaged changes
git diff --staged            # Staged changes
git diff <commit1> <commit2> # Between commits
git diff <branch1> <branch2> # Between branches
git show <commit>            # Show commit details
```

---

# 🌿 Branching

## Branch Management
```bash
# List branches
git branch          # Local branches
git branch -r       # Remote branches
git branch -a       # All branches
git branch -v       # With last commit

# Create branch
git branch <name>                    # Create branch
git checkout -b <name>               # Create and switch
git switch -c <name>                 # Create and switch (new)
git checkout -b <name> <start-point> # From specific point

# Switch branch
git checkout <branch>
git switch <branch>
git checkout -           # Previous branch

# Delete branch
git branch -d <name>     # Safe delete
git branch -D <name>     # Force delete
git push origin --delete <name>  # Delete remote
```

## Merging
```bash
# Merge branch
git merge <branch>               # Merge into current
git merge --no-ff <branch>       # Always create merge commit
git merge --squash <branch>      # Squash commits
git merge --abort                # Cancel merge

# Rebase
git rebase <branch>              # Rebase onto branch
git rebase -i HEAD~3             # Interactive rebase
git rebase --continue            # Continue after conflict
git rebase --abort               # Cancel rebase
```

---

# 🔄 Remote Operations

## Remote Management
```bash
git remote -v                           # List remotes
git remote add <name> <url>             # Add remote
git remote remove <name>                # Remove remote
git remote set-url <name> <url>         # Change URL
git remote rename <old> <new>           # Rename remote
```

## Sync with Remote
```bash
# Fetch
git fetch                    # Fetch default remote
git fetch <remote>           # Fetch specific remote
git fetch --all              # Fetch all remotes
git fetch --prune            # Remove deleted branches

# Pull
git pull                     # Fetch + merge
git pull --rebase            # Fetch + rebase
git pull origin <branch>     # Pull specific branch

# Push
git push                     # Push current branch
git push -u origin <branch>  # Push and set upstream
git push --force             # Force push (careful!)
git push --force-with-lease  # Safer force push
git push --tags              # Push all tags
git push origin --delete <branch>  # Delete remote branch
```

---

# ↩️ Undoing Changes

## Discard Changes
```bash
# Unstaged changes
git checkout -- <file>       # Discard file changes
git restore <file>           # Discard file changes (new)
git checkout -- .            # Discard all changes

# Staged changes
git reset HEAD <file>        # Unstage file
git restore --staged <file>  # Unstage file (new)
git reset HEAD               # Unstage all

# Untracked files
git clean -n                 # Preview what will be deleted
git clean -f                 # Delete untracked files
git clean -fd                # Delete files and directories
```

## Reset Commits
```bash
git reset --soft HEAD~1      # Undo commit, keep staged
git reset HEAD~1             # Undo commit, keep unstaged
git reset --hard HEAD~1      # Undo commit, discard changes
git reset --hard origin/main # Reset to remote state
```

## Revert (Safe)
```bash
git revert <commit>          # Create undo commit
git revert HEAD              # Revert last commit
git revert --no-commit <commit>  # Revert without committing
```

## Recover
```bash
git reflog                   # View history of HEAD
git reset --hard HEAD@{n}    # Recover to reflog point
git branch <name> <commit>   # Recover commit to branch
```

---

# 🏷️ Tags

```bash
# List tags
git tag                      # List all tags
git tag -l "v1.*"            # Filter tags

# Create tags
git tag <name>               # Lightweight tag
git tag -a <name> -m "msg"   # Annotated tag
git tag -a <name> <commit>   # Tag specific commit

# Push tags
git push origin <tag>        # Push single tag
git push --tags              # Push all tags

# Delete tags
git tag -d <name>            # Delete local tag
git push origin --delete <tag>  # Delete remote tag

# View tag
git show <tag>               # Show tag details
```

---

# 📦 Stashing

```bash
# Save changes
git stash                    # Stash changes
git stash save "message"     # Stash with message
git stash -u                 # Include untracked files
git stash -a                 # Include ignored files

# List stashes
git stash list               # List all stashes

# Apply stashes
git stash pop                # Apply and remove
git stash apply              # Apply and keep
git stash apply stash@{n}    # Apply specific stash

# Other
git stash drop               # Remove top stash
git stash drop stash@{n}     # Remove specific stash
git stash clear              # Remove all stashes
git stash show               # Show stash diff
git stash branch <name>      # Create branch from stash
```

---

# 🔍 Search & Inspect

```bash
# Search commits
git log --grep="keyword"     # Search commit messages
git log -S "code"            # Search code changes

# Search files
git grep "pattern"           # Search in files
git grep -n "pattern"        # With line numbers

# Blame
git blame <file>             # Who changed each line
git blame -L 10,20 <file>    # Specific lines

# Show file at commit
git show <commit>:<file>     # File content at commit
```

---

# 🧹 Cleanup

```bash
# Garbage collection
git gc                       # Cleanup repository
git gc --prune=now           # Cleanup immediately

# Remove untracked
git clean -n                 # Preview
git clean -f                 # Files only
git clean -fd                # Files and directories
git clean -fX                # Ignored files only
git clean -fx                # All untracked

# Prune
git remote prune origin      # Remove stale remote branches
git fetch --prune            # Prune during fetch
```

---

# 📋 Quick Workflows

## Start New Feature
```bash
git checkout main
git pull
git checkout -b feature/name
# ... work ...
git add .
git commit -m "feat: description"
git push -u origin feature/name
```

## Update Feature Branch
```bash
git checkout feature/name
git fetch origin
git rebase origin/main
# resolve conflicts if any
git push --force-with-lease
```

## Save Work in Progress
```bash
git stash
git checkout other-branch
# ... do work ...
git checkout original-branch
git stash pop
```

## Undo Last Commit (Keep Changes)
```bash
git reset --soft HEAD~1
# changes are now staged
```

## Squash Last N Commits
```bash
git rebase -i HEAD~N
# change 'pick' to 'squash' for commits to combine
```

## Cherry-pick Commit
```bash
git cherry-pick <commit-hash>
```

## Find Bug with Bisect
```bash
git bisect start
git bisect bad                 # Current is bad
git bisect good <commit>       # Known good commit
# Git will checkout commits to test
git bisect good                # If this commit is good
git bisect bad                 # If this commit is bad
git bisect reset               # When done
```

---

# 🚨 Emergency Commands

## Abort Operations
```bash
git merge --abort        # Cancel merge
git rebase --abort       # Cancel rebase
git cherry-pick --abort  # Cancel cherry-pick
```

## Recover Deleted Branch
```bash
git reflog
git checkout -b <branch> <commit-hash>
```

## Undo Force Push
```bash
git reflog
git reset --hard <commit-before-push>
git push --force
```

## Remove Sensitive File from History
```bash
# Using git-filter-repo (recommended)
pip install git-filter-repo
git filter-repo --path <file> --invert-paths

# Or BFG Repo Cleaner
bfg --delete-files <file>
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

---

# 📝 Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

## Types
| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Formatting |
| `refactor` | Code restructure |
| `test` | Tests |
| `chore` | Maintenance |

## Examples
```bash
git commit -m "feat(auth): add login endpoint"
git commit -m "fix(cart): resolve quantity bug"
git commit -m "docs(readme): add installation guide"
git commit -m "refactor(api): extract validation"
git commit -m "test(user): add unit tests"
git commit -m "chore(deps): update dependencies"
```

---

**Bookmark this page for quick reference! 🔖**
