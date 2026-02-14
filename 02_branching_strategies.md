# Branching Strategies
## Professional Git Branching Workflows

---

# Module 1: Understanding Branches

## What is a Branch?

A branch is a lightweight, movable pointer to a commit. It allows you to:
- Work on features independently
- Experiment without affecting main code
- Collaborate without conflicts
- Maintain multiple versions

```
                    main
                      │
            ┌─────────┼─────────┐
            │         │         │
         feature   bugfix    release
            │         │         │
         ┌──┴──┐      │         │
         │     │      │         │
       dev1  dev2   dev3      dev4
```

## Branch Basics

### Creating Branches
```bash
# Create new branch
git branch feature-login

# Create and switch to new branch
git checkout -b feature-login
git switch -c feature-login  # Git 2.23+

# Create branch from specific commit
git branch feature-login abc1234

# Create branch from another branch
git checkout -b feature-login develop
```

### Switching Branches
```bash
# Switch to existing branch
git checkout main
git switch main  # Git 2.23+

# Switch to previous branch
git checkout -
git switch -
```

### Listing Branches
```bash
# List local branches
git branch

# List remote branches
git branch -r

# List all branches
git branch -a

# List with last commit info
git branch -v

# List merged branches
git branch --merged

# List unmerged branches
git branch --no-merged
```

### Deleting Branches
```bash
# Delete local branch (safe - prevents if unmerged)
git branch -d feature-login

# Force delete local branch
git branch -D feature-login

# Delete remote branch
git push origin --delete feature-login
git push origin :feature-login
```

---

# Module 2: GitFlow Strategy

## Overview

GitFlow is a branching model designed for projects with scheduled releases.

```
main      ──●────────────────●────────────────●──────────►
            │                │                │
            │    release/1.0 │    release/1.1 │
            │    ┌───●───┐   │    ┌───●───┐   │
            │    │       │   │    │       │   │
develop   ──●────●───────●───●────●───────●───●──────────►
            │    │       │       │       │
            │    │       │       │       │
feature/  ──●────┘       │       │       │
login                    │       │       │
                         │       │       │
feature/  ───────────────●───────┘       │
profile                                  │
                                         │
hotfix/   ─────────────────────────●─────┘
fix-crash                          │
                                   │
                                 (to main & develop)
```

## Branch Types

| Branch | Purpose | Created From | Merges To |
|--------|---------|--------------|-----------|
| `main` | Production-ready code | - | - |
| `develop` | Integration branch | `main` | `release/*` |
| `feature/*` | New features | `develop` | `develop` |
| `release/*` | Release preparation | `develop` | `main` & `develop` |
| `hotfix/*` | Emergency fixes | `main` | `main` & `develop` |

## GitFlow in Practice

### Starting a Feature
```bash
# Start from develop
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/user-authentication

# Work on feature
# ... make commits ...
git add .
git commit -m "feat(auth): add login form"

# Push feature branch
git push -u origin feature/user-authentication
```

### Completing a Feature
```bash
# Update develop
git checkout develop
git pull origin develop

# Merge feature (or create MR in GitLab)
git merge --no-ff feature/user-authentication

# Push develop
git push origin develop

# Delete feature branch
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication
```

### Creating a Release
```bash
# Start from develop
git checkout develop
git pull origin develop

# Create release branch
git checkout -b release/1.2.0

# Update version numbers, docs, etc.
# ... make commits ...
git commit -m "chore: bump version to 1.2.0"

# Merge to main
git checkout main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge --no-ff release/1.2.0
git push origin develop

# Delete release branch
git branch -d release/1.2.0
```

### Creating a Hotfix
```bash
# Start from main
git checkout main
git pull origin main

# Create hotfix branch
git checkout -b hotfix/critical-security-fix

# Fix the issue
# ... make commits ...
git commit -m "fix(security): patch XSS vulnerability"

# Merge to main
git checkout main
git merge --no-ff hotfix/critical-security-fix
git tag -a v1.2.1 -m "Hotfix: security patch"
git push origin main --tags

# Merge to develop
git checkout develop
git merge --no-ff hotfix/critical-security-fix
git push origin develop

# Delete hotfix branch
git branch -d hotfix/critical-security-fix
```

---

# Module 3: GitHub Flow (Simplified)

## Overview

A simpler workflow suitable for continuous deployment.

```
main    ──●─────●─────●─────●─────●─────●──────────►
          │     ↑     │     ↑     │     ↑
          │     │     │     │     │     │
feature ──●─────┘     │     │     │     │
                      │     │     │     │
bugfix  ──────────────●─────┘     │     │
                                  │     │
feature ──────────────────────────●─────┘
```

## Rules

1. **Main is always deployable**
2. **Branch from main for any change**
3. **Use descriptive branch names**
4. **Push regularly**
5. **Create MR when ready for review**
6. **Merge only after approval**
7. **Deploy immediately after merge**

## GitHub Flow in Practice

```bash
# 1. Start from main
git checkout main
git pull origin main

# 2. Create descriptive branch
git checkout -b add-user-profile-page

# 3. Work and commit frequently
git add .
git commit -m "feat: add profile page layout"
git commit -m "feat: add avatar upload"
git commit -m "test: add profile page tests"

# 4. Push regularly
git push -u origin add-user-profile-page

# 5. Create Merge Request in GitLab
# (done in GitLab UI)

# 6. After approval and merge
git checkout main
git pull origin main
git branch -d add-user-profile-page
```

---

# Module 4: Trunk-Based Development

## Overview

All developers work on a single branch (trunk/main) with short-lived feature branches.

```
main  ──●──●──●──●──●──●──●──●──●──●──●──●──────────►
        │  ↑  │  ↑     │  ↑        │  ↑
        │  │  │  │     │  │        │  │
        └──┘  └──┘     └──┘        └──┘
       (1-2 days max per branch)
```

## Key Principles

| Principle | Description |
|-----------|-------------|
| **Short-lived branches** | Max 1-2 days |
| **Small commits** | Easy to review and merge |
| **Feature flags** | Hide incomplete features |
| **Frequent integration** | Merge multiple times per day |
| **Automated testing** | Every commit is tested |

## Trunk-Based in Practice

```bash
# 1. Start from main
git checkout main
git pull origin main

# 2. Create short-lived branch
git checkout -b short/add-button

# 3. Make small, focused changes
git add .
git commit -m "feat: add submit button to form"

# 4. Push and create MR immediately
git push -u origin short/add-button
# Create MR in GitLab

# 5. Merge same day (after quick review)
git checkout main
git pull origin main
git branch -d short/add-button
```

## Feature Flags Example

```dart
// Flutter example
class FeatureFlags {
  static const bool newProfilePage = false;
  static const bool darkMode = true;
}

// Usage
Widget build(BuildContext context) {
  if (FeatureFlags.newProfilePage) {
    return NewProfilePage();
  }
  return OldProfilePage();
}
```

```javascript
// Node.js example
const features = {
  newApi: process.env.FEATURE_NEW_API === 'true',
  betaFeature: process.env.FEATURE_BETA === 'true',
};

// Usage
if (features.newApi) {
  return handleNewApi(req, res);
}
return handleOldApi(req, res);
```

```python
# Python example
FEATURES = {
    'new_algorithm': os.getenv('FEATURE_NEW_ALGO', 'false') == 'true',
    'enhanced_viz': os.getenv('FEATURE_VIZ', 'false') == 'true',
}

# Usage
if FEATURES['new_algorithm']:
    result = new_analysis(data)
else:
    result = legacy_analysis(data)
```

---

# Module 5: Merging vs Rebasing

## Merge

Creates a merge commit that joins two branches.

```
Before merge:
main:     A ─── B ─── C
                 \
feature:          D ─── E

After merge:
main:     A ─── B ─── C ─── M
                 \         /
feature:          D ─── E ─
```

### Merge Commands
```bash
# Regular merge (creates merge commit)
git checkout main
git merge feature-branch

# Merge with commit message
git merge feature-branch -m "Merge feature into main"

# No-fast-forward (always create merge commit)
git merge --no-ff feature-branch

# Fast-forward only (fail if not possible)
git merge --ff-only feature-branch

# Squash merge (combine all commits)
git merge --squash feature-branch
git commit -m "feat: add feature (squashed)"
```

## Rebase

Moves commits to a new base, creating linear history.

```
Before rebase:
main:     A ─── B ─── C
                 \
feature:          D ─── E

After rebase:
main:     A ─── B ─── C
                       \
feature:                D' ─── E'
```

### Rebase Commands
```bash
# Rebase feature onto main
git checkout feature-branch
git rebase main

# Interactive rebase (edit, squash, reorder commits)
git rebase -i main
git rebase -i HEAD~3  # Last 3 commits

# Continue after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort

# Skip problematic commit
git rebase --skip
```

### Interactive Rebase Options
```
pick   = use commit as-is
reword = use commit, edit message
edit   = use commit, stop for amending
squash = meld into previous commit
fixup  = like squash, discard message
drop   = remove commit
```

## When to Use Each

| Scenario | Use |
|----------|-----|
| Feature complete, ready to merge | Merge |
| Updating feature branch with main | Rebase |
| Public/shared branches | Merge |
| Local/private branches | Rebase |
| Need to preserve history | Merge |
| Want clean, linear history | Rebase |

---

# Module 6: Handling Merge Conflicts

## Understanding Conflicts

Conflicts occur when:
- Same file modified in both branches
- Same lines changed differently
- File deleted in one branch, modified in another

## Conflict Markers

```
<<<<<<< HEAD
Your changes (current branch)
=======
Their changes (incoming branch)
>>>>>>> feature-branch
```

## Resolving Conflicts

### Step-by-Step Process
```bash
# 1. Start merge
git merge feature-branch
# Auto-merging file.txt
# CONFLICT (content): Merge conflict in file.txt

# 2. Check status
git status
# both modified: file.txt

# 3. Open file and resolve
# Edit file to keep desired changes
# Remove conflict markers

# 4. Stage resolved file
git add file.txt

# 5. Complete merge
git commit
# Or with message:
git commit -m "Merge feature-branch, resolve conflicts"
```

### Using Merge Tools
```bash
# Configure merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Use merge tool
git mergetool
```

### Conflict Resolution Strategies
```bash
# Keep ours (current branch)
git checkout --ours file.txt

# Keep theirs (incoming branch)
git checkout --theirs file.txt

# Abort merge
git merge --abort
```

## Example: Resolving a Real Conflict

**Original (main):**
```dart
void greet() {
  print('Hello');
}
```

**Your changes (feature):**
```dart
void greet() {
  print('Hello, World!');
}
```

**Their changes (main updated):**
```dart
void greet() {
  print('Hi there');
}
```

**Conflict:**
```dart
void greet() {
<<<<<<< HEAD
  print('Hello, World!');
=======
  print('Hi there');
>>>>>>> main
}
```

**Resolution:**
```dart
void greet() {
  print('Hello, World! Hi there!');
}
```

---

# Module 7: Branch Naming Conventions

## Standard Prefixes

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feature/` | New features | `feature/user-auth` |
| `bugfix/` | Bug fixes | `bugfix/login-crash` |
| `hotfix/` | Emergency fixes | `hotfix/security-patch` |
| `release/` | Release preparation | `release/1.2.0` |
| `refactor/` | Code refactoring | `refactor/api-client` |
| `test/` | Test additions | `test/auth-unit-tests` |
| `docs/` | Documentation | `docs/api-reference` |
| `chore/` | Maintenance | `chore/update-deps` |

## Naming Best Practices

```bash
# Good branch names
feature/add-user-profile
bugfix/fix-cart-total-calculation
hotfix/patch-sql-injection
release/2.1.0
refactor/extract-validation-logic

# Include ticket number
feature/JIRA-123-user-authentication
bugfix/TICKET-456-fix-payment-flow

# Bad branch names (avoid)
my-branch           # Not descriptive
fix                 # Too vague
Feature1            # Inconsistent case
test_branch_final_v2  # Confusing
```

---

# Choosing the Right Strategy

## Decision Matrix

| Factor | GitFlow | GitHub Flow | Trunk-Based |
|--------|---------|-------------|-------------|
| Release frequency | Scheduled | Continuous | Continuous |
| Team size | Medium-Large | Small-Medium | Any |
| Testing | Manual + Auto | Automated | Fully Automated |
| Complexity | High | Low | Medium |
| Deployment | Staged | Direct | Direct |

## Recommendations by Track

### Flutter/Mobile
- **GitFlow** for apps with app store releases
- Version branches for each release (1.0, 1.1, etc.)
- Hotfix branches for urgent patches

### Full Stack
- **GitHub Flow** for web applications
- Quick iterations and deployments
- Feature flags for incomplete features

### Data Analysis
- **Trunk-Based** or **GitHub Flow**
- Experiment branches for analysis
- Tag stable analysis versions

---

**Next Module**: [03_gitlab_workflow.md](03_gitlab_workflow.md) - Master GitLab collaboration
