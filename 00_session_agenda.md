# Git & GitLab Mastery - Session Agenda
## 4-Hour Training Session Overview

---

## 🎯 Training Objectives

By the end of this session, participants will be able to:

1. Understand Git's distributed version control model
2. Execute essential Git commands with confidence
3. Implement professional branching strategies
4. Collaborate effectively using GitLab merge requests
5. Resolve merge conflicts systematically
6. Apply domain-specific Git workflows

---

## 👥 Target Audience

| Track | Background | Focus Areas |
|-------|------------|-------------|
| **Mobile (Flutter)** | Dart, Flutter basics | Feature branches, mobile releases, app versioning |
| **Full Stack** | JS/TS, React, Node.js | Multi-repo/monorepo, API versioning, deployment |
| **Data Analysis** | Python, Jupyter | Notebook versioning, experiment tracking, data pipelines |

---

## 📅 Detailed Schedule

### Hour 1: Git Fundamentals (60 minutes)

| Time | Topic | Type | Details |
|------|-------|------|---------|
| 0:00-0:10 | Introduction & Setup Verification | Setup | Verify Git installation, SSH keys |
| 0:10-0:25 | Version Control Concepts | Lecture | Why Git, distributed vs centralized |
| 0:25-0:40 | Core Commands Deep Dive | Demo | init, add, commit, status, log, diff |
| 0:40-0:55 | **Exercise 1**: First Repository | Hands-on | Create repo, make commits, view history |
| 0:55-1:00 | Q&A | Discussion | Address questions |

### Hour 2: Branching & Merging (60 minutes)

| Time | Topic | Type | Details |
|------|-------|------|---------|
| 1:00-1:15 | Branching Fundamentals | Lecture | Why branch, branch lifecycle |
| 1:15-1:30 | Branching Strategies | Demo | GitFlow, GitHub Flow, Trunk-based |
| 1:30-1:40 | Merging vs Rebasing | Demo | When to use each, pros/cons |
| 1:40-1:55 | **Exercise 2**: Feature Development | Hands-on | Create branches, merge, resolve conflicts |
| 1:55-2:00 | Q&A | Discussion | Address questions |

### Hour 3: GitLab Collaboration (60 minutes)

| Time | Topic | Type | Details |
|------|-------|------|---------|
| 2:00-2:15 | GitLab Interface Overview | Demo | Projects, groups, navigation |
| 2:15-2:30 | Merge Requests Workflow | Lecture + Demo | Creating, reviewing, merging MRs |
| 2:30-2:40 | Code Review Best Practices | Discussion | What to look for, how to comment |
| 2:40-2:55 | **Exercise 3**: Collaboration Simulation | Hands-on | Create MR, review peer's code, merge |
| 2:55-3:00 | Q&A | Discussion | Address questions |

### Hour 4: Advanced Workflows (60 minutes)

| Time | Topic | Type | Details |
|------|-------|------|---------|
| 3:00-3:15 | CI/CD Basics | Lecture + Demo | .gitlab-ci.yml, pipelines, jobs |
| 3:15-3:25 | Release Management | Demo | Tags, releases, changelogs |
| 3:25-3:35 | Track-Specific Patterns | Breakout | Domain-specific workflows |
| 3:35-3:55 | **Exercise 4**: Complete Workflow | Hands-on | End-to-end feature development |
| 3:55-4:00 | Wrap-up & Resources | Summary | Next steps, resources |

---

## 🛠 Setup Requirements

### Before the Session

All participants must complete:

```bash
# 1. Verify Git installation
git --version
# Expected: git version 2.x.x

# 2. Configure Git identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 3. Verify configuration
git config --list

# 4. Generate SSH key (if not exists)
ssh-keygen -t ed25519 -C "your.email@example.com"

# 5. Add SSH key to GitLab
# Copy key: cat ~/.ssh/id_ed25519.pub
# Add to: GitLab → Settings → SSH Keys

# 6. Test connection
ssh -T git@gitlab.com
# Expected: Welcome to GitLab, @username!
```

### Track-Specific Setup

#### Flutter Track
```bash
# Create sample Flutter project
flutter create git_training_app
cd git_training_app
```

#### Full Stack Track
```bash
# Create sample Node.js project
mkdir git_training_api
cd git_training_api
npm init -y
```

#### Data Analysis Track
```bash
# Create sample Python project
mkdir git_training_analysis
cd git_training_analysis
python -m venv venv
pip install jupyter pandas
```

---

## 📊 Assessment Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Command Proficiency | 25% | Correct use of Git commands |
| Branching Skills | 25% | Proper branch creation and management |
| Collaboration | 25% | MR quality, code review participation |
| Conflict Resolution | 15% | Ability to resolve merge conflicts |
| Best Practices | 10% | Following conventions and standards |

---

## 📚 Materials Checklist

- [ ] `01_git_fundamentals.md` - Core concepts and commands
- [ ] `02_branching_strategies.md` - Branch workflows
- [ ] `03_gitlab_workflow.md` - GitLab collaboration
- [ ] `04_merge_requests.md` - MR best practices
- [ ] `05_cicd_basics.md` - CI/CD introduction
- [ ] `06-08_exercises_[track].md` - Track-specific exercises
- [ ] `09_git_cheatsheet.md` - Quick reference
- [ ] `10_troubleshooting.md` - Common issues
- [ ] `11_best_practices.md` - Professional standards

---

## 🎓 Learning Outcomes by Hour

### After Hour 1
- Create and initialize Git repositories
- Make commits with meaningful messages
- View and understand commit history
- Understand staging area concept

### After Hour 2
- Create and switch between branches
- Merge branches using different strategies
- Resolve basic merge conflicts
- Choose appropriate branching strategy

### After Hour 3
- Navigate GitLab interface confidently
- Create professional merge requests
- Conduct effective code reviews
- Use GitLab issues for tracking

### After Hour 4
- Understand CI/CD pipeline basics
- Create releases and tags
- Apply domain-specific workflows
- Work independently on real projects

---

**Instructor Notes**: 
- Encourage terminal usage over GUI tools for learning
- Have backup examples ready for each demo
- Pair struggling participants with experienced ones
- Keep exercises practical and relevant to their work
