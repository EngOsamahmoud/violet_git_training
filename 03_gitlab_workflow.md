# GitLab Workflow
## Complete Guide to GitLab Collaboration

---

# Module 1: GitLab Overview

## GitLab Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  GitLab Navigation                                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌─────────────────────────────────────────────┐  │
│  │          │  │  Project Name                               │  │
│  │  Groups  │  │  ├── Repository                             │  │
│  │          │  │  │   ├── Files                              │  │
│  │  Projects│  │  │   ├── Commits                            │  │
│  │          │  │  │   ├── Branches                           │  │
│  │  Issues  │  │  │   ├── Tags                               │  │
│  │          │  │  │   └── Graph                              │  │
│  │  MRs     │  │  ├── Issues                                 │  │
│  │          │  │  ├── Merge Requests                         │  │
│  │  CI/CD   │  │  ├── CI/CD                                  │  │
│  │          │  │  ├── Settings                               │  │
│  └──────────┘  │  └── ...                                    │  │
│                └─────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Group** | Collection of projects and subgroups |
| **Project** | A repository with associated tools |
| **Issue** | Track tasks, bugs, features |
| **Merge Request** | Propose and review code changes |
| **Pipeline** | Automated CI/CD workflow |
| **Milestone** | Group issues for releases |
| **Label** | Categorize issues and MRs |

---

# Module 2: Repository Management

## Cloning a Repository

```bash
# Clone via SSH (recommended)
git clone git@gitlab.com:group/project.git

# Clone via HTTPS
git clone https://gitlab.com/group/project.git

# Clone with submodules
git clone --recursive git@gitlab.com:group/project.git
```

## Repository Settings

### Protected Branches
Protect important branches from force pushes and deletion.

```
Settings → Repository → Protected Branches

main:
  ├── Allowed to merge: Maintainers
  ├── Allowed to push: No one
  └── Allowed to force push: No

develop:
  ├── Allowed to merge: Developers + Maintainers
  ├── Allowed to push: Developers + Maintainers
  └── Allowed to force push: No
```

### Branch Default
```
Settings → Repository → Branch defaults
Default branch: main
```

### Push Rules (Premium)
```
Settings → Repository → Push Rules
- Require commit author email: @company.com
- Require signed commits: Yes
- Reject unsigned commits: Yes
- Prevent secrets: Yes
```

---

# Module 3: Working with Issues

## Creating Issues

### Issue Template
Create `.gitlab/issue_templates/Bug.md`:

```markdown
## Bug Description
<!-- Clear description of the bug -->

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll to '...'
4. See error

## Expected Behavior
<!-- What should happen -->

## Actual Behavior
<!-- What actually happens -->

## Environment
- OS: [e.g., iOS 15, Android 12]
- App Version: [e.g., 1.2.3]
- Device: [e.g., iPhone 13, Pixel 6]

## Screenshots
<!-- If applicable -->

## Additional Context
<!-- Any other information -->

/label ~bug ~needs-triage
/assign @team-lead
```

Create `.gitlab/issue_templates/Feature.md`:

```markdown
## Feature Description
<!-- Clear description of the feature -->

## User Story
As a [type of user], I want [goal] so that [benefit].

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Technical Considerations
<!-- Any technical details or constraints -->

## Design
<!-- Links to designs or mockups -->

## Dependencies
<!-- Related issues or blockers -->

/label ~feature ~needs-refinement
```

## Issue Workflow

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Open   │───►│ Assigned│───►│   WIP   │───►│ Review  │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
                                                  │
                                                  ▼
                              ┌─────────┐    ┌─────────┐
                              │ Closed  │◄───│  Done   │
                              └─────────┘    └─────────┘
```

## Labels

### Recommended Label Structure

```
Type:
  ~bug            (red)
  ~feature        (blue)
  ~enhancement    (purple)
  ~documentation  (gray)
  ~refactor       (orange)

Priority:
  ~critical       (dark red)
  ~high           (red)
  ~medium         (yellow)
  ~low            (green)

Status:
  ~needs-triage   (gray)
  ~ready          (blue)
  ~in-progress    (yellow)
  ~blocked        (red)
  ~review         (purple)

Track:
  ~flutter        (blue)
  ~backend        (green)
  ~data           (orange)
```

## Quick Actions

Use in issue descriptions or comments:

```
/assign @username           # Assign to user
/assign me                  # Assign to yourself
/unassign @username         # Remove assignee

/label ~bug ~high           # Add labels
/unlabel ~needs-triage      # Remove label

/milestone %1.0             # Set milestone
/due 2024-03-15             # Set due date

/estimate 4h                # Time estimate
/spend 2h                   # Log time spent

/close                      # Close issue
/reopen                     # Reopen issue

/relate #123                # Create relationship
/blocks #456                # Mark as blocker

/weight 3                   # Set weight (Scrum)
```

---

# Module 4: Merge Requests

## Creating a Merge Request

### From Command Line
```bash
# Push branch with MR creation
git push -o merge_request.create \
         -o merge_request.target=main \
         -o merge_request.title="feat: add user authentication" \
         -o merge_request.description="Implements login and registration" \
         -o merge_request.label="feature" \
         -o merge_request.assign="username" \
         origin feature-branch

# Simplified
git push -u origin feature-branch
# Then create MR in GitLab UI
```

### MR Description Template

Create `.gitlab/merge_request_templates/Default.md`:

```markdown
## Summary
<!-- Brief description of changes -->

## Related Issues
Closes #123
Relates to #456

## Type of Change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature causing existing functionality to change)
- [ ] Refactoring (no functional changes)
- [ ] Documentation update

## Changes Made
- Change 1
- Change 2
- Change 3

## Screenshots (if applicable)
| Before | After |
|--------|-------|
| image  | image |

## Testing Done
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed
- [ ] Tested on [devices/browsers]

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings
- [ ] Dependent changes merged

## Reviewer Notes
<!-- Any specific areas to focus on -->
```

## MR Workflow

```
┌──────────────────────────────────────────────────────────────────┐
│                     Merge Request Lifecycle                       │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐       │
│  │  Draft  │───►│  Ready  │───►│ Review  │───►│ Approved│       │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘       │
│       │              │              │              │             │
│       │              │              │              ▼             │
│       │              │              │         ┌─────────┐       │
│       │              │              │         │ Pipeline │       │
│       │              │              │         │ Running  │       │
│       │              │              │         └────┬────┘       │
│       │              │              │              │             │
│       │              │              │         ┌────▼────┐       │
│       │              │              │         │ Pipeline │       │
│       │              │              │         │ Passed   │       │
│       │              │              │         └────┬────┘       │
│       │              │              │              │             │
│       │              │              │         ┌────▼────┐       │
│       │              │              │         │  Merged  │       │
│       │              │              │         └─────────┘       │
│       │              │              │                            │
│       ▼              ▼              ▼                            │
│   (Work in      (Request       (Address                         │
│   progress)      review)       feedback)                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Draft Merge Requests

```bash
# Create as draft (WIP)
git push -o merge_request.create \
         -o merge_request.draft \
         origin feature-branch
```

In GitLab UI:
- Title starts with `Draft:` or `WIP:`
- Cannot be merged until marked ready
- Good for early feedback

## Merge Options

| Option | Description | Use Case |
|--------|-------------|----------|
| **Merge commit** | Creates merge commit | Default, preserves branch history |
| **Squash** | Combines all commits | Clean history, large features |
| **Fast-forward** | No merge commit | Linear history, small changes |
| **Semi-linear** | Rebase + merge commit | Clean history + merge record |

### Configuration
```
Settings → Merge Requests → Merge method
- Merge commit
- Merge commit with semi-linear history
- Fast-forward merge
```

---

# Module 5: Code Review

## Review Process

### As a Reviewer

1. **Understand the Context**
   - Read the MR description
   - Check related issues
   - Understand the goal

2. **Review the Changes**
   - Check file by file
   - Look for logic errors
   - Verify edge cases

3. **Provide Feedback**
   - Be constructive
   - Explain why, not just what
   - Suggest alternatives

4. **Approve or Request Changes**
   - Approve if ready
   - Request changes if needed
   - Add comments for minor issues

### Commenting Best Practices

```markdown
# Good comments:

"Consider using a guard clause here to improve readability:
```dart
if (user == null) return;
// rest of logic
```"

"This could cause a null reference if `data` is empty. 
Consider adding a check: `if (data.isEmpty) return default;`"

"Great implementation! One suggestion: extract this to a 
separate method for reusability."

# Avoid:

"Wrong"
"Fix this"
"???"
"This is bad"
```

### Comment Types

| Prefix | Meaning | Action |
|--------|---------|--------|
| `suggestion:` | Optional improvement | Author decides |
| `issue:` | Must be addressed | Fix before merge |
| `question:` | Need clarification | Author responds |
| `nitpick:` | Style/minor issue | Optional fix |
| `praise:` | Positive feedback | No action |

## Approval Rules

```
Settings → Merge Requests → Approval rules

Rule: Code Owners
- Approvals required: 1
- Approvers: Code owners (CODEOWNERS file)

Rule: Security Review
- Approvals required: 1
- Approvers: @security-team
- Target branches: main
```

### CODEOWNERS File

Create `CODEOWNERS` in repository root:

```
# Default owners for everything
*                       @tech-lead

# Flutter
lib/                    @flutter-team
*.dart                  @flutter-team

# Backend
api/                    @backend-team
*.js                    @backend-team

# Data
notebooks/              @data-team
*.py                    @data-team

# DevOps
.gitlab-ci.yml          @devops-team
Dockerfile              @devops-team

# Documentation
docs/                   @tech-lead @documentation-team
*.md                    @documentation-team
```

---

# Module 6: Project Management

## Milestones

### Creating Milestones

```
Issues → Milestones → New Milestone

Title: v1.2.0
Description: Q1 2024 Release
Start Date: 2024-01-01
Due Date: 2024-03-31
```

### Milestone Structure

```
v1.2.0 (Milestone)
├── Epic: User Management
│   ├── Issue: User registration
│   ├── Issue: Password reset
│   └── Issue: Profile editing
├── Epic: Payment System
│   ├── Issue: Add payment method
│   ├── Issue: Transaction history
│   └── Issue: Refund process
└── Bug Fixes
    ├── Issue: Login timeout bug
    └── Issue: Cart calculation error
```

## Boards

### Kanban Board Setup

```
Boards → New Board

Lists:
1. Open (default)
2. ~needs-triage
3. ~ready
4. ~in-progress
5. ~review
6. ~done
7. Closed (default)
```

### Scrum Board

```
Boards → New Board (Scrum)

Lists by milestone:
- Backlog
- Sprint 1
- Sprint 2
- Sprint 3
- Done
```

## Iterations (Premium)

```
Group → Iterations

Iteration: Sprint 23
- Start: 2024-02-01
- End: 2024-02-14
- Issues: 15
- Completed: 8
- Velocity: 34 story points
```

---

# Module 7: Repository Best Practices

## README.md Structure

```markdown
# Project Name

Brief description of the project.

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Installation

\```bash
# Clone repository
git clone git@gitlab.com:group/project.git
cd project

# Install dependencies
npm install  # or flutter pub get, pip install -r requirements.txt
\```

## Usage

\```bash
# Run development server
npm run dev
\```

## Development

### Prerequisites
- Node.js 18+
- npm 9+

### Setup
\```bash
# Install dependencies
npm install

# Run tests
npm test

# Build
npm run build
\```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT License - see [LICENSE](LICENSE)
```

## Changelog Best Practices

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- New feature X

### Changed
- Updated dependency Y

## [1.2.0] - 2024-02-15

### Added
- User authentication system (#123)
- Dark mode support (#124)

### Fixed
- Cart total calculation bug (#125)
- Login timeout issue (#126)

### Changed
- Updated Flutter to 3.16 (#127)
- Improved error messages (#128)

### Deprecated
- Old API endpoint /v1/users

### Removed
- Legacy payment module

### Security
- Fixed XSS vulnerability (#129)
```

---

# Module 8: Notifications & Integrations

## Email Notifications

```
User Settings → Notifications

Global level:
- Watch: All activity
- On mention: Only @mentions
- Participate: Issues/MRs you're involved in
- Disabled: No emails

Per-project settings available
```

## Integrations

### Slack Integration

```
Settings → Integrations → Slack

Webhook URL: https://hooks.slack.com/...
Channel: #dev-notifications

Trigger events:
☑ Push events
☑ Merge request events
☑ Pipeline events
☑ Issue events
```

### Webhook Example

```
Settings → Webhooks

URL: https://api.example.com/gitlab-webhook
Secret Token: your-secret-token
Trigger: Merge request events

Payload example:
{
  "event_type": "merge_request",
  "project": { "name": "project" },
  "object_attributes": {
    "action": "merge",
    "title": "feat: add feature"
  }
}
```

---

**Next Module**: [04_merge_requests.md](04_merge_requests.md) - Deep dive into MR best practices
