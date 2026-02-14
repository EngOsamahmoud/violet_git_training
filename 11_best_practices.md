# Git & GitLab Best Practices
## Professional Standards for Version Control

---

# 1. Commit Best Practices

## Write Meaningful Commit Messages

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Rules
| Rule | Good | Bad |
|------|------|-----|
| Use imperative mood | "Add feature" | "Added feature" |
| Capitalize first letter | "Fix bug" | "fix bug" |
| No period at end | "Update readme" | "Update readme." |
| Limit subject to 50 chars | Concise message | Long rambling message that goes on and on |
| Wrap body at 72 chars | Readable | Very long lines that are hard to read in terminal |

### Types
```
feat     - New feature
fix      - Bug fix
docs     - Documentation only
style    - Formatting, no code change
refactor - Code change, no feature/fix
test     - Adding tests
chore    - Maintenance
perf     - Performance improvement
ci       - CI/CD changes
build    - Build system changes
```

### Examples
```bash
# ✅ Good commits
feat(auth): add JWT token refresh mechanism
fix(cart): prevent negative quantities
docs(api): update endpoint documentation
refactor(user): extract validation logic
test(payment): add integration tests
chore(deps): update lodash to 4.17.21

# ❌ Bad commits
update code
fix
WIP
asdfasdf
temp
final version hopefully
```

## Commit Atomic Changes

### Principles
- One logical change per commit
- Each commit should be buildable/testable
- Easy to understand, review, and revert

### Example
```bash
# ❌ Bad: One giant commit
git commit -m "Add user feature, fix bugs, update deps, refactor API"

# ✅ Good: Separate commits
git commit -m "feat(user): add user profile endpoint"
git commit -m "fix(user): validate email format"
git commit -m "chore(deps): update express to 4.18"
git commit -m "refactor(api): extract middleware"
```

## Commit Frequently

```
❌ Work for 8 hours, one commit at end of day

✅ Commit every logical milestone:
   - After implementing a function
   - After fixing a bug
   - After writing tests
   - After refactoring
```

---

# 2. Branching Best Practices

## Branch Naming Convention

### Format
```
<type>/<description>
<type>/<ticket-number>-<description>
```

### Examples
```bash
# ✅ Good branch names
feature/user-authentication
feature/JIRA-123-add-payment-gateway
bugfix/fix-login-redirect
hotfix/security-patch-xss
release/2.1.0
refactor/optimize-database-queries

# ❌ Bad branch names
my-branch
test
feature1
john-working
final
```

## Keep Branches Short-Lived

| Branch Age | Status |
|------------|--------|
| < 1 week | Ideal |
| 1-2 weeks | Acceptable |
| 2-4 weeks | Needs attention |
| > 1 month | Problematic |

### Why?
- Easier to merge
- Fewer conflicts
- Faster code review
- Better collaboration

## Sync Regularly with Main

```bash
# Daily sync
git fetch origin
git rebase origin/main

# Or when you see main has updates
git checkout main
git pull
git checkout feature/my-branch
git rebase main
```

## Delete Merged Branches

```bash
# Local cleanup
git branch -d feature/merged-branch

# Remote cleanup
git push origin --delete feature/merged-branch

# Bulk cleanup
git branch --merged | grep -v main | xargs git branch -d
```

---

# 3. Merge Request Best Practices

## Keep MRs Small

| Lines Changed | Review Time | Quality |
|---------------|-------------|---------|
| < 200 | ~15 min | Thorough |
| 200-400 | ~30 min | Good |
| 400-800 | ~1 hour | Fair |
| > 800 | > 2 hours | Rushed |

### Strategies for Small MRs
```
Instead of one 2000-line MR:

MR 1: Database schema changes (100 lines)
MR 2: Backend API endpoints (300 lines)
MR 3: Frontend components (400 lines)
MR 4: Integration and tests (200 lines)
```

## Write Good MR Descriptions

### Template
```markdown
## Summary
Brief description of what this MR does and why.

## Related Issues
Closes #123
Relates to #456

## Changes
- Change 1
- Change 2
- Change 3

## How to Test
1. Step one
2. Step two
3. Step three

## Screenshots (if applicable)
| Before | After |
|--------|-------|
| image  | image |

## Checklist
- [ ] Tests added
- [ ] Documentation updated
- [ ] No breaking changes
```

## Review Code Thoughtfully

### As Author
- Self-review before requesting review
- Respond to all comments
- Don't take feedback personally
- Explain your reasoning

### As Reviewer
- Review promptly (within 24 hours)
- Be constructive and kind
- Explain why, not just what
- Approve when ready, don't block unnecessarily

### Comment Types
```markdown
🔴 issue: Must fix before merge
🟡 suggestion: Consider this improvement
🔵 question: Needs clarification
⚪ nitpick: Very minor, optional
🟢 praise: Good work!
```

---

# 4. Workflow Best Practices

## Choose the Right Strategy

| Strategy | Best For |
|----------|----------|
| **GitFlow** | Scheduled releases, mobile apps |
| **GitHub Flow** | Continuous deployment, web apps |
| **Trunk-Based** | Experienced teams, feature flags |

## Protect Important Branches

```yaml
# GitLab Settings → Repository → Protected Branches

main:
  Allowed to merge: Maintainers
  Allowed to push: No one
  Require approval: 1+
  
develop:
  Allowed to merge: Developers + Maintainers
  Allowed to push: Developers + Maintainers
```

## Use Labels and Milestones

### Labels
```
Type: bug, feature, enhancement, documentation
Priority: critical, high, medium, low
Status: needs-triage, ready, in-progress, review, blocked
Track: frontend, backend, mobile, data
```

### Milestones
```
v1.0.0 - Initial Release (March 2024)
v1.1.0 - Q2 Features (June 2024)
v2.0.0 - Major Update (September 2024)
```

---

# 5. Code Review Best Practices

## What to Look For

### Correctness
- Does the code do what it's supposed to?
- Are edge cases handled?
- Are there potential bugs?

### Design
- Is the code well-organized?
- Does it follow project patterns?
- Is it maintainable?

### Performance
- Are there obvious inefficiencies?
- Will it scale?
- Any potential memory leaks?

### Security
- Input validation?
- Authentication/authorization correct?
- No sensitive data exposed?

### Testing
- Are there adequate tests?
- Do tests cover edge cases?
- Are tests maintainable?

## Review Checklist

```markdown
## Code Quality
- [ ] Code is readable and self-documenting
- [ ] Functions are focused and well-named
- [ ] No code duplication
- [ ] Proper error handling

## Architecture
- [ ] Follows project patterns
- [ ] Proper separation of concerns
- [ ] No circular dependencies

## Testing
- [ ] Tests cover main scenarios
- [ ] Edge cases considered
- [ ] Tests are maintainable

## Security
- [ ] Input validation present
- [ ] No sensitive data exposed
- [ ] Auth/authz correct
```

---

# 6. Repository Best Practices

## Essential Files

```
project/
├── README.md           # Project overview, setup instructions
├── LICENSE             # License information
├── CHANGELOG.md        # Version history
├── CONTRIBUTING.md     # Contribution guidelines
├── .gitignore          # Files to ignore
├── .gitlab-ci.yml      # CI/CD configuration
└── docs/               # Additional documentation
```

## Write a Good README

```markdown
# Project Name

Brief description.

## Features
- Feature 1
- Feature 2

## Quick Start
\```bash
npm install
npm start
\```

## Documentation
- [Installation](docs/installation.md)
- [Usage](docs/usage.md)
- [API](docs/api.md)

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md)

## License
MIT
```

## Maintain a Changelog

```markdown
# Changelog

## [Unreleased]
### Added
- New feature in development

## [1.2.0] - 2024-02-15
### Added
- User profile feature (#123)

### Fixed
- Login redirect bug (#124)

### Changed
- Updated dependencies

## [1.1.0] - 2024-01-15
...
```

---

# 7. Security Best Practices

## Never Commit Secrets

```gitignore
# .gitignore
.env
.env.local
*.pem
*.key
credentials.json
secrets.yaml
```

### Use Environment Variables
```bash
# Instead of
API_KEY=secret123

# Use
echo "API_KEY=secret123" >> .env
# And add .env to .gitignore
```

### Use GitLab CI/CD Variables
```yaml
# .gitlab-ci.yml
deploy:
  script:
    - echo $API_KEY  # From GitLab settings
  variables:
    # Never put secrets here directly
```

## Sign Your Commits

```bash
# Generate GPG key
gpg --full-generate-key

# Configure Git
git config --global user.signingkey <key-id>
git config --global commit.gpgsign true

# Sign commits
git commit -S -m "Signed commit"
```

## Audit Access Regularly

- Review project members
- Remove inactive users
- Use appropriate access levels
- Enable 2FA for all users

---

# 8. CI/CD Best Practices

## Fail Fast

```yaml
# Run quick checks first
stages:
  - lint      # Fast (seconds)
  - test      # Medium (minutes)
  - build     # Slow (minutes)
  - deploy    # After everything passes
```

## Cache Dependencies

```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .pub-cache/
```

## Use Artifacts Wisely

```yaml
artifacts:
  paths:
    - build/
  expire_in: 1 week  # Don't keep forever
```

## Environment-Specific Deployments

```yaml
deploy_staging:
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy_production:
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  when: manual
```

---

# 9. Team Collaboration Best Practices

## Communicate

- Comment on issues and MRs
- Use mentions (@username) appropriately
- Update issue status regularly
- Announce breaking changes

## Document Decisions

```markdown
# Architecture Decision Record

## Title
Use PostgreSQL for primary database

## Context
We need a reliable database for our application.

## Decision
We will use PostgreSQL.

## Consequences
- Need PostgreSQL expertise
- Good scalability
- Strong ACID compliance
```

## Handle Conflicts Gracefully

```
When in doubt:
1. Communicate with the other developer
2. Understand both changes
3. Find the best solution together
4. Document the decision
```

## Onboard New Team Members

- Provide repository overview
- Explain branching strategy
- Share coding standards
- Pair on first few MRs

---

# 10. Performance Best Practices

## Keep Repository Clean

```bash
# Remove large files from history
git filter-repo --strip-blobs-bigger-than 10M

# Use Git LFS for large files
git lfs track "*.psd"
git lfs track "*.zip"

# Regular maintenance
git gc
git prune
```

## Shallow Clone for CI

```bash
# In CI/CD
git clone --depth 1 <url>

# In gitlab-ci.yml
variables:
  GIT_DEPTH: 1
```

## Use .gitignore Effectively

```gitignore
# Build outputs
build/
dist/

# Dependencies
node_modules/

# Large/generated files
*.log
*.cache

# IDE files
.idea/
.vscode/
```

---

# Quick Reference: Do's and Don'ts

## ✅ Do

- Write meaningful commit messages
- Keep branches short-lived
- Review code thoughtfully
- Test before committing
- Document your work
- Communicate with team
- Keep secrets out of Git
- Use CI/CD for automation

## ❌ Don't

- Commit directly to main
- Force push shared branches
- Ignore CI failures
- Leave MRs open too long
- Skip code review
- Commit generated files
- Store secrets in Git
- Create giant commits

---

**Remember: Good Git practices lead to better collaboration, fewer bugs, and happier teams!**
