# Merge Requests Deep Dive
## Professional Code Review and Collaboration

---

# Module 1: Anatomy of a Great Merge Request

## MR Components

```
┌─────────────────────────────────────────────────────────────────┐
│  Merge Request                                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Title: feat(auth): implement JWT authentication                │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Description                                                 ││
│  │ - Summary of changes                                        ││
│  │ - Related issues                                            ││
│  │ - Testing done                                              ││
│  │ - Screenshots                                               ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  Source: feature/jwt-auth  →  Target: develop                   │
│                                                                  │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐                   │
│  │  Changes   │ │  Commits   │ │  Pipeline  │                   │
│  │    (12)    │ │    (5)     │ │   passed   │                   │
│  └────────────┘ └────────────┘ └────────────┘                   │
│                                                                  │
│  Reviewers: @john @sarah     Approvals: 1/2                     │
│  Labels: ~feature ~backend   Milestone: v2.0                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Writing Effective Titles

### Format
```
<type>(<scope>): <description>

Types:
- feat: New feature
- fix: Bug fix
- refactor: Code restructuring
- docs: Documentation
- test: Tests
- chore: Maintenance
```

### Examples
```
✅ Good Titles:
feat(auth): add biometric login for iOS and Android
fix(cart): resolve quantity calculation on item update
refactor(api): extract validation middleware
docs(readme): add deployment instructions
test(user): add unit tests for profile service

❌ Bad Titles:
Update code
Fix bug
WIP
Changes
Final version
```

## Writing Effective Descriptions

### Template
```markdown
## Summary
Brief description of what this MR does and why.

## Related Issues
- Closes #123
- Relates to #456

## Changes
- Implemented JWT token generation
- Added refresh token mechanism
- Created auth middleware
- Updated user routes

## How to Test
1. Start the application
2. Navigate to login page
3. Enter credentials
4. Verify token is stored
5. Check protected routes work

## Screenshots
| Before | After |
|--------|-------|
| [img]  | [img] |

## Checklist
- [x] Unit tests added
- [x] Documentation updated
- [x] No breaking changes
- [ ] Performance tested

## Notes for Reviewers
Focus on the token refresh logic in `auth_service.dart`.
```

---

# Module 2: Code Review Best Practices

## For Authors

### Before Requesting Review

```bash
# 1. Self-review your changes
git diff develop...feature-branch

# 2. Run all tests
flutter test          # Flutter
npm test              # Node.js
pytest                # Python

# 3. Check linting
flutter analyze       # Flutter
npm run lint          # Node.js
flake8                # Python

# 4. Rebase on latest target
git fetch origin
git rebase origin/develop

# 5. Clean up commits
git rebase -i HEAD~5  # Squash/reword as needed
```

### Keeping MRs Small

| MR Size | Lines Changed | Review Time | Quality |
|---------|---------------|-------------|---------|
| Small | < 200 | < 30 min | High |
| Medium | 200-400 | 30-60 min | Good |
| Large | 400-800 | 1-2 hours | Fair |
| Too Large | > 800 | 2+ hours | Poor |

### Splitting Large Changes

```
Instead of:
  └── feat: implement entire user management system (2000 lines)

Split into:
  ├── feat(user): add user entity and repository (200 lines)
  ├── feat(user): implement user service (250 lines)
  ├── feat(user): add user API endpoints (300 lines)
  ├── feat(user): create user UI components (350 lines)
  └── feat(user): add user integration tests (200 lines)
```

## For Reviewers

### Review Checklist

```markdown
## Code Quality
- [ ] Code is readable and self-documenting
- [ ] Functions are focused and well-named
- [ ] No code duplication
- [ ] Proper error handling
- [ ] Appropriate logging

## Architecture
- [ ] Follows project patterns
- [ ] Proper separation of concerns
- [ ] Dependencies properly injected
- [ ] No circular dependencies

## Testing
- [ ] Tests cover main scenarios
- [ ] Edge cases considered
- [ ] Tests are maintainable
- [ ] No flaky tests

## Security
- [ ] Input validation present
- [ ] No sensitive data exposed
- [ ] Authentication/authorization correct
- [ ] No SQL injection risks

## Performance
- [ ] No obvious performance issues
- [ ] Efficient algorithms used
- [ ] Proper caching if needed
- [ ] No memory leaks
```

### Commenting Effectively

#### Use Conventional Comments

```markdown
# Blocking Issues (Must Fix)
🔴 **issue:** This will cause a null reference exception.
```dart
// Current
final name = user.name;  // user might be null

// Suggested
final name = user?.name ?? 'Unknown';
```

# Suggestions (Optional)
🟡 **suggestion:** Consider extracting this to a constant.
```dart
// Current
if (retryCount > 3) { ... }

// Suggested
const maxRetries = 3;
if (retryCount > maxRetries) { ... }
```

# Questions
🔵 **question:** Why is this timeout set to 30 seconds? 
Is this based on requirements?

# Nitpicks (Very Minor)
⚪ **nitpick:** Typo in variable name: `recieve` → `receive`

# Praise
🟢 **praise:** Great use of the factory pattern here! 
Very clean implementation.
```

### Tone and Empathy

```markdown
# Good Comments:
"I noticed this might cause issues when the list is empty. 
What do you think about adding a guard clause?"

"Interesting approach! Have you considered using X instead? 
It might be more performant in this case."

"I'm not sure I understand this logic. Could you explain 
the reasoning behind this condition?"

# Avoid:
"This is wrong."
"Why did you do this?"
"This doesn't make sense."
"You should know better."
```

---

# Module 3: Advanced MR Techniques

## Stacked Merge Requests

For large features, stack MRs on top of each other:

```
main
  └── feature/base (MR #1 - merged first)
        └── feature/part-2 (MR #2 - targets feature/base)
              └── feature/part-3 (MR #3 - targets feature/part-2)
```

### Creating Stacked MRs

```bash
# Create base feature
git checkout -b feature/user-base
# ... make changes ...
git push -u origin feature/user-base
# Create MR targeting main

# Create part 2 on top of base
git checkout -b feature/user-api
# ... make changes ...
git push -u origin feature/user-api
# Create MR targeting feature/user-base

# After MR #1 is merged, rebase MR #2
git checkout feature/user-api
git rebase main
git push --force-with-lease
# Update MR #2 target to main
```

## Draft MRs for Early Feedback

```bash
# Create draft MR
git push -o merge_request.create \
         -o merge_request.draft \
         -o merge_request.title="Draft: feat(api): new endpoint design" \
         origin feature-branch
```

Use drafts for:
- Early architecture feedback
- Design discussions
- Work-in-progress sharing
- Pair programming visibility

## Merge Request Dependencies

```markdown
## Dependencies

This MR depends on:
- !123 (must be merged first)
- !124 (must be merged first)

This MR blocks:
- !126 (waiting for this MR)

/depends_on !123
/depends_on !124
```

---

# Module 4: Handling Feedback

## Responding to Comments

### Acknowledge and Discuss

```markdown
Reviewer: "Consider using a factory pattern here."

Author responses:

✅ Good:
"Good suggestion! I've implemented the factory pattern 
in the latest commit (abc123). Let me know if this 
looks better."

✅ Good (disagreeing):
"I considered the factory pattern, but in this case 
I think a simple constructor is sufficient because:
1. We only have one implementation
2. No complex initialization needed
What do you think?"

❌ Avoid:
"Done."
"Fixed."
"No."
```

### Resolving Discussions

```bash
# After addressing feedback
1. Make the fix
2. Commit with reference to feedback
   git commit -m "fix: address review feedback - use guard clause"

3. Reply to the comment explaining the change
4. Resolve the thread (or let reviewer resolve)
```

## Iterating on Feedback

```
┌─────────────────────────────────────────────────────────────┐
│                    Feedback Loop                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Author          Reviewer          Author          Reviewer │
│     │                │                │                │     │
│     │  Submit MR     │                │                │     │
│     │───────────────►│                │                │     │
│     │                │                │                │     │
│     │   Comments     │                │                │     │
│     │◄───────────────│                │                │     │
│     │                │                │                │     │
│     │            Address              │                │     │
│     │            Feedback             │                │     │
│     │───────────────────────────────►│                │     │
│     │                │                │                │     │
│     │                │   Re-review    │                │     │
│     │                │◄───────────────│                │     │
│     │                │                │                │     │
│     │                │             Approve             │     │
│     │◄───────────────────────────────│                │     │
│     │                │                │                │     │
│     ▼                                                        │
│   Merge                                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

# Module 5: Merge Strategies

## Merge Commit (Default)

```bash
git checkout main
git merge --no-ff feature-branch
```

```
Before:
main:     A ─── B
               \
feature:        C ─── D

After:
main:     A ─── B ─────── M
               \         /
feature:        C ─── D
```

**Use when:** Preserving branch history is important

## Squash Merge

```bash
git checkout main
git merge --squash feature-branch
git commit -m "feat: complete feature (squashed)"
```

```
Before:
main:     A ─── B
               \
feature:        C ─── D ─── E

After:
main:     A ─── B ─── F
                     (C+D+E combined)
```

**Use when:** 
- Many small/WIP commits
- Clean history preferred
- Feature is atomic

## Rebase and Merge

```bash
git checkout feature-branch
git rebase main
git checkout main
git merge --ff-only feature-branch
```

```
Before:
main:     A ─── B
               \
feature:        C ─── D

After:
main:     A ─── B ─── C' ─── D'
```

**Use when:**
- Linear history preferred
- Small, focused changes

## Comparison

| Strategy | History | Preserves Commits | Use Case |
|----------|---------|-------------------|----------|
| Merge | Non-linear | Yes | Team features |
| Squash | Linear | No | Many small commits |
| Rebase | Linear | Yes | Clean history |

---

# Module 6: Conflict Resolution in MRs

## Resolving in GitLab UI

1. Click "Resolve conflicts" button
2. Choose version or edit manually
3. Mark as resolved
4. Commit resolution

## Resolving Locally

```bash
# 1. Fetch latest changes
git fetch origin

# 2. Checkout your branch
git checkout feature-branch

# 3. Merge target branch
git merge origin/main
# OR rebase
git rebase origin/main

# 4. Resolve conflicts
# Edit files, remove conflict markers

# 5. Stage resolved files
git add .

# 6. Continue merge/rebase
git commit  # for merge
git rebase --continue  # for rebase

# 7. Push changes
git push  # for merge
git push --force-with-lease  # for rebase
```

## Conflict Prevention

```bash
# Regularly sync with target branch
git fetch origin
git rebase origin/main

# Pull with rebase
git pull --rebase origin main

# Keep MRs small and focused
# Coordinate on shared files
```

---

# Module 7: MR Automation

## Auto-merge

Enable when pipeline passes:
```
MR Settings → Set to auto-merge when pipeline succeeds
```

## Merge Trains (Premium)

```yaml
# .gitlab-ci.yml
merge_train:
  stage: merge
  script:
    - echo "Running merge train checks"
  rules:
    - if: $CI_MERGE_REQUEST_EVENT_TYPE == "merge_train"
```

## Approval Rules

```yaml
# In GitLab UI or via API
approval_rules:
  - name: "Code Owners"
    approvals_required: 1
    approvers:
      - code_owners
    
  - name: "Security Review"
    approvals_required: 1
    approvers:
      - "@security-team"
    file_patterns:
      - "*.yml"
      - "*auth*"
```

---

# Module 8: MR Metrics

## Key Metrics to Track

| Metric | Target | Why It Matters |
|--------|--------|----------------|
| Time to Merge | < 24 hours | Fast feedback loops |
| Review Time | < 4 hours | Reviewer availability |
| MR Size | < 400 lines | Quality reviews |
| Approval Rate | > 80% first try | Quality submissions |
| Rework Rate | < 20% | Clear requirements |

## Improving Metrics

```
Slow Reviews?
├── Set SLAs for review time
├── Assign specific reviewers
├── Use smaller MRs
└── Schedule review time

High Rework?
├── Better requirements
├── More self-review
├── Use draft MRs
└── Earlier feedback
```

---

**Next Module**: [05_cicd_basics.md](05_cicd_basics.md) - Introduction to CI/CD with GitLab
