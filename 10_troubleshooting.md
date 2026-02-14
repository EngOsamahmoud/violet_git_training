# Git Troubleshooting Guide
## Common Problems and Solutions

---

# 🔴 Authentication Issues

## Problem: Permission Denied (SSH)
```
Permission denied (publickey).
fatal: Could not read from remote repository.
```

### Solutions

**1. Check SSH Key Exists**
```bash
ls -la ~/.ssh/
# Should see id_ed25519 or id_rsa files
```

**2. Generate SSH Key (if missing)**
```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

**3. Add Key to SSH Agent**
```bash
# Start agent
eval "$(ssh-agent -s)"

# Add key
ssh-add ~/.ssh/id_ed25519
```

**4. Add Public Key to GitLab**
```bash
# Copy public key
cat ~/.ssh/id_ed25519.pub
# Add to GitLab → Settings → SSH Keys
```

**5. Test Connection**
```bash
ssh -T git@gitlab.com
# Should see: Welcome to GitLab, @username!
```

**6. Debug Connection**
```bash
ssh -vT git@gitlab.com
```

---

## Problem: HTTPS Authentication Failed
```
fatal: Authentication failed for 'https://gitlab.com/...'
```

### Solutions

**1. Use Personal Access Token**
```bash
# Create token: GitLab → Settings → Access Tokens
# Use token as password when prompted

# Or configure credential helper
git config --global credential.helper store
# Then pull/push and enter credentials once
```

**2. Update Remote to SSH**
```bash
git remote set-url origin git@gitlab.com:username/repo.git
```

**3. Clear Cached Credentials (Windows)**
```bash
# Control Panel → Credential Manager → Windows Credentials
# Remove git:https://gitlab.com entries
```

**4. Clear Cached Credentials (macOS)**
```bash
git credential-osxkeychain erase
host=gitlab.com
protocol=https
# Press Enter twice
```

---

# 🔴 Merge Conflicts

## Problem: Merge Conflict
```
CONFLICT (content): Merge conflict in file.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Solution: Step-by-Step

**1. Identify Conflicted Files**
```bash
git status
# Look for "both modified" files
```

**2. Open and Fix Conflicts**
Look for markers:
```
<<<<<<< HEAD
Your changes (current branch)
=======
Their changes (incoming branch)
>>>>>>> feature-branch
```

Choose what to keep and remove markers.

**3. Stage Resolved Files**
```bash
git add <resolved-file>
```

**4. Complete Merge**
```bash
git commit
# Or: git commit -m "Resolve merge conflicts"
```

### Alternative: Abort Merge
```bash
git merge --abort
```

### Using Merge Tool
```bash
# Configure
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Use
git mergetool
```

---

## Problem: Rebase Conflict
```
CONFLICT (content): Merge conflict in file.txt
error: could not apply abc1234... commit message
```

### Solution

**1. Resolve Conflict**
```bash
# Edit conflicted files
# Remove conflict markers

# Stage resolved files
git add <file>
```

**2. Continue Rebase**
```bash
git rebase --continue
```

**3. If Stuck, Abort**
```bash
git rebase --abort
```

---

# 🔴 Push/Pull Issues

## Problem: Push Rejected (Non-Fast-Forward)
```
! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs
hint: Updates were rejected because the tip of your current branch is behind
```

### Solutions

**Option 1: Pull and Merge (Safe)**
```bash
git pull origin main
# Resolve conflicts if any
git push origin main
```

**Option 2: Pull with Rebase (Clean History)**
```bash
git pull --rebase origin main
# Resolve conflicts if any
git push origin main
```

**Option 3: Force Push (⚠️ Careful!)**
```bash
# Only if you know what you're doing
# This overwrites remote history
git push --force-with-lease origin main
```

---

## Problem: Cannot Push to Protected Branch
```
remote: GitLab: You are not allowed to push code to protected branches
```

### Solutions

**1. Create Feature Branch**
```bash
git checkout -b feature/my-changes
git push -u origin feature/my-changes
# Create Merge Request in GitLab
```

**2. Request Maintainer Access**
Contact project maintainer to:
- Add you as maintainer
- Or adjust branch protection rules

---

## Problem: Pull Results in Merge Commit
```
Merge branch 'main' of gitlab.com:... into main
```

### Prevention
```bash
# Configure pull to rebase by default
git config --global pull.rebase true

# Or use explicitly
git pull --rebase
```

### Fix After the Fact
```bash
# Undo the merge commit (if not pushed)
git reset --hard HEAD~1
git pull --rebase
```

---

# 🔴 Commit Issues

## Problem: Committed to Wrong Branch
```bash
# Oops, committed to main instead of feature branch
```

### Solution
```bash
# 1. Create the correct branch with your commit
git branch feature/correct-branch

# 2. Reset main to before the commit
git reset --hard HEAD~1

# 3. Switch to correct branch
git checkout feature/correct-branch
```

---

## Problem: Wrong Commit Message
```bash
# Need to fix the last commit message
```

### Solution
```bash
# If not pushed yet
git commit --amend -m "Correct message"

# If already pushed (and you're the only one working on branch)
git commit --amend -m "Correct message"
git push --force-with-lease
```

---

## Problem: Committed Sensitive Data
```bash
# Accidentally committed passwords/keys
```

### Immediate Actions
```bash
# 1. Remove from current state
git rm --cached <sensitive-file>
echo "<sensitive-file>" >> .gitignore
git commit -m "Remove sensitive file"
git push

# 2. Rotate credentials
# Change all exposed passwords/tokens immediately!
```

### Remove from History
```bash
# Using git-filter-repo (recommended)
pip install git-filter-repo
git filter-repo --path <sensitive-file> --invert-paths

# Force push
git push --force --all
git push --force --tags

# Notify team to re-clone
```

---

## Problem: Forgot to Add File to Commit
```bash
# Just committed but forgot a file
```

### Solution
```bash
# Stage the forgotten file
git add forgotten-file.txt

# Amend the commit
git commit --amend --no-edit

# If already pushed
git push --force-with-lease
```

---

# 🔴 Branch Issues

## Problem: Detached HEAD State
```
You are in 'detached HEAD' state.
```

### Understanding
This happens when you checkout a commit directly instead of a branch.

### Solutions

**Option 1: Create Branch from Here**
```bash
git checkout -b new-branch-name
```

**Option 2: Return to Branch**
```bash
git checkout main
# Or any other branch
```

**Option 3: If You Made Commits in Detached HEAD**
```bash
# Save your commits
git branch save-my-work

# Return to main
git checkout main

# Cherry-pick or merge your work
git cherry-pick <commit-hash>
# Or
git merge save-my-work
```

---

## Problem: Deleted Branch by Mistake
```bash
# Accidentally deleted local branch
```

### Solution
```bash
# Find the commit hash
git reflog

# Recreate branch
git checkout -b recovered-branch <commit-hash>
```

### If Remote Branch Was Deleted
```bash
# Check if someone has it locally
# Or restore from backup if available

# If the MR still exists, you can recreate from there
```

---

## Problem: Branch Diverged from Remote
```
Your branch and 'origin/main' have diverged,
and have X and Y different commits each, respectively.
```

### Solutions

**Option 1: Merge (Preserve Both Histories)**
```bash
git merge origin/main
# Resolve conflicts
git push
```

**Option 2: Rebase (Linear History)**
```bash
git rebase origin/main
# Resolve conflicts
git push --force-with-lease
```

**Option 3: Reset to Remote (Discard Local)**
```bash
# ⚠️ This discards local commits!
git reset --hard origin/main
```

---

# 🔴 Stash Issues

## Problem: Stash Apply Conflict
```
CONFLICT (content): Merge conflict in file.txt
```

### Solution
```bash
# Resolve conflicts manually
# Edit files, remove conflict markers

# Stage resolved files
git add <file>

# Commit if needed
git commit -m "Apply stashed changes"

# Drop the stash after successful apply
git stash drop
```

---

## Problem: Lost Stash
```bash
# Can't find my stashed changes
```

### Solution
```bash
# List all stashes
git stash list

# If empty, check reflog
git fsck --unreachable | grep commit | cut -d' ' -f3 | xargs git log --oneline --all --decorate

# Or
git log --oneline --all --walk-reflogs | grep -i stash
```

---

# 🔴 GitLab-Specific Issues

## Problem: Pipeline Failing
```
Pipeline #12345 failed
```

### Debugging Steps

**1. Check Pipeline Logs**
- Go to CI/CD → Pipelines
- Click on failed pipeline
- Click on failed job
- Read the logs

**2. Common Causes**
```yaml
# Missing dependencies
script:
  - npm ci  # Use ci instead of install

# Wrong image
image: node:18  # Check version

# Missing environment variables
variables:
  API_KEY: $CI_API_KEY  # Check variable exists

# Permission issues
script:
  - chmod +x script.sh
  - ./script.sh
```

**3. Run Locally**
```bash
# Test your script locally first
npm test
npm run lint
```

---

## Problem: Merge Request Can't Be Merged
```
This merge request cannot be merged
```

### Common Causes & Solutions

**Conflicts Exist**
```bash
# Update your branch
git checkout feature-branch
git fetch origin
git rebase origin/main
# Resolve conflicts
git push --force-with-lease
```

**Pipeline Failed**
- Fix the pipeline issues
- Push fixes
- Wait for new pipeline

**Approvals Required**
- Request reviews from required approvers

**Branch is Behind**
- GitLab → MR → Rebase or Merge to update

---

## Problem: Cannot Create MR
```
The form contains the following errors:
Branch already has an open merge request
```

### Solutions

**1. Find Existing MR**
- Go to Merge Requests
- Filter by source branch

**2. If Branch Should Be Different**
```bash
git checkout -b feature-v2
git push -u origin feature-v2
```

---

# 🔴 Large File Issues

## Problem: File Too Large
```
remote: error: File large-file.zip is 150.00 MB; this exceeds GitLab's file size limit
```

### Solutions

**1. Remove Large File**
```bash
git rm --cached large-file.zip
echo "large-file.zip" >> .gitignore
git commit -m "Remove large file"
```

**2. If Already in History**
```bash
# Using git-filter-repo
pip install git-filter-repo
git filter-repo --path large-file.zip --invert-paths
git push --force
```

**3. Use Git LFS**
```bash
# Install Git LFS
git lfs install

# Track large files
git lfs track "*.zip"
git add .gitattributes
git add large-file.zip
git commit -m "Add large file with LFS"
git push
```

---

# 🆘 Emergency Recovery

## Recover from Almost Anything
```bash
# Git keeps history of all changes
git reflog

# Find the commit you want to return to
# Then reset
git reset --hard HEAD@{n}

# Or create a branch at that point
git checkout -b recovery HEAD@{n}
```

## Last Resort: Re-clone
```bash
# If everything is broken
cd ..
mv broken-repo broken-repo-backup
git clone <url>

# Copy any untracked files from backup if needed
```

---

# 📞 Getting Help

## Useful Commands
```bash
git help <command>     # Detailed help
git <command> --help   # Same as above
git <command> -h       # Short help
```

## Debug Mode
```bash
GIT_TRACE=1 git <command>
GIT_CURL_VERBOSE=1 git <command>  # For network issues
```

## Check Git Version
```bash
git --version
# Update if needed (many bugs are fixed in newer versions)
```

---

**Remember: Don't panic! Most Git mistakes are recoverable. Take a breath, check the reflog, and proceed carefully.**
