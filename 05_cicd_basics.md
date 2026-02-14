# CI/CD Basics with GitLab
## Introduction to Continuous Integration and Deployment

---

# Module 1: Understanding CI/CD

## What is CI/CD?

```
┌─────────────────────────────────────────────────────────────────┐
│                        CI/CD Pipeline                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Code     Build      Test       Deploy      Monitor              │
│   │         │          │          │           │                  │
│   ▼         ▼          ▼          ▼           ▼                  │
│ ┌───┐    ┌───┐      ┌───┐      ┌───┐       ┌───┐                │
│ │ ✓ │───►│ ✓ │─────►│ ✓ │─────►│ ✓ │──────►│ ✓ │                │
│ └───┘    └───┘      └───┘      └───┘       └───┘                │
│                                                                  │
│  Commit   Compile    Unit      Staging    Production             │
│  Push     Package    E2E       Deploy     Monitoring             │
│                      Lint                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Continuous Integration (CI)
- Automatically build code on every commit
- Run tests to catch bugs early
- Enforce code quality standards
- Fast feedback loop

### Continuous Deployment (CD)
- Automatically deploy to environments
- Stage changes before production
- Enable quick rollbacks
- Reduce deployment risk

## Benefits

| Benefit | Description |
|---------|-------------|
| **Early Bug Detection** | Find issues before they reach production |
| **Consistent Builds** | Same process every time |
| **Fast Feedback** | Know within minutes if something broke |
| **Confidence** | Deploy with less fear |
| **Documentation** | Pipeline defines the process |

---

# Module 2: GitLab CI/CD Basics

## The .gitlab-ci.yml File

Located in repository root, defines your pipeline:

```yaml
# Basic structure
stages:
  - build
  - test
  - deploy

build_job:
  stage: build
  script:
    - echo "Building..."

test_job:
  stage: test
  script:
    - echo "Testing..."

deploy_job:
  stage: deploy
  script:
    - echo "Deploying..."
```

## Pipeline Concepts

```
┌─────────────────────────────────────────────────────────────────┐
│  Pipeline                                                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Stage: build          Stage: test           Stage: deploy       │
│  ┌─────────────┐      ┌─────────────┐       ┌─────────────┐     │
│  │             │      │             │       │             │     │
│  │  build_app  │─────►│  unit_test  │──────►│   deploy    │     │
│  │             │      │             │       │   staging   │     │
│  └─────────────┘      │  lint_check │       │             │     │
│                       │             │       └─────────────┘     │
│                       │  e2e_test   │              │            │
│                       │             │              ▼            │
│                       └─────────────┘       ┌─────────────┐     │
│                                             │   deploy    │     │
│                                             │   prod      │     │
│                                             └─────────────┘     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

Jobs in same stage run in parallel
Jobs in next stage wait for previous stage to complete
```

## Key Components

| Component | Description |
|-----------|-------------|
| **Pipeline** | Collection of stages and jobs |
| **Stage** | Group of jobs that run in parallel |
| **Job** | Individual task with scripts |
| **Runner** | Server that executes jobs |
| **Artifact** | Files passed between jobs |
| **Cache** | Files persisted across pipelines |

---

# Module 3: Writing Pipelines

## Flutter Pipeline

```yaml
# .gitlab-ci.yml for Flutter

image: cirrusci/flutter:stable

variables:
  PUB_CACHE: "$CI_PROJECT_DIR/.pub-cache"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .pub-cache/

stages:
  - analyze
  - test
  - build

# Analyze code quality
analyze:
  stage: analyze
  script:
    - flutter pub get
    - flutter analyze
    - flutter format --set-exit-if-changed .
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"

# Run unit tests
test:
  stage: test
  script:
    - flutter pub get
    - flutter test --coverage
  coverage: '/lines......: \d+\.\d+%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: lcov
        path: coverage/lcov.info
    paths:
      - coverage/
    expire_in: 1 week
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"

# Build APK
build_android:
  stage: build
  script:
    - flutter pub get
    - flutter build apk --release
  artifacts:
    paths:
      - build/app/outputs/flutter-apk/app-release.apk
    expire_in: 1 week
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_TAG

# Build iOS (requires macOS runner)
build_ios:
  stage: build
  tags:
    - macos
  script:
    - flutter pub get
    - flutter build ios --release --no-codesign
  artifacts:
    paths:
      - build/ios/iphoneos/
    expire_in: 1 week
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_TAG
```

## Full Stack Pipeline (Node.js + React)

```yaml
# .gitlab-ci.yml for Full Stack

stages:
  - install
  - lint
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "18"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - frontend/node_modules/
    - backend/node_modules/

# Install dependencies
install:
  stage: install
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - cd frontend && npm ci
    - cd ../backend && npm ci
  artifacts:
    paths:
      - node_modules/
      - frontend/node_modules/
      - backend/node_modules/
    expire_in: 1 hour

# Lint all code
lint:
  stage: lint
  image: node:${NODE_VERSION}
  needs:
    - install
  script:
    - npm run lint
    - cd frontend && npm run lint
    - cd ../backend && npm run lint

# Test backend
test_backend:
  stage: test
  image: node:${NODE_VERSION}
  needs:
    - install
  services:
    - postgres:14
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: test_user
    POSTGRES_PASSWORD: test_pass
    DATABASE_URL: "postgresql://test_user:test_pass@postgres/test_db"
  script:
    - cd backend
    - npm run test:coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    reports:
      junit: backend/junit.xml
      coverage_report:
        coverage_format: cobertura
        path: backend/coverage/cobertura-coverage.xml

# Test frontend
test_frontend:
  stage: test
  image: node:${NODE_VERSION}
  needs:
    - install
  script:
    - cd frontend
    - npm run test:coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    reports:
      junit: frontend/junit.xml

# Build frontend
build_frontend:
  stage: build
  image: node:${NODE_VERSION}
  needs:
    - lint
    - test_frontend
  script:
    - cd frontend
    - npm run build
  artifacts:
    paths:
      - frontend/dist/
    expire_in: 1 week
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"

# Deploy to staging
deploy_staging:
  stage: deploy
  image: alpine:latest
  needs:
    - build_frontend
    - test_backend
  script:
    - echo "Deploying to staging..."
    # Add your deployment commands
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

# Deploy to production
deploy_production:
  stage: deploy
  image: alpine:latest
  needs:
    - build_frontend
    - test_backend
  script:
    - echo "Deploying to production..."
    # Add your deployment commands
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  when: manual
```

## Data Analysis Pipeline (Python)

```yaml
# .gitlab-ci.yml for Python/Data

image: python:3.11

stages:
  - setup
  - quality
  - test
  - analysis
  - report

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.pip-cache"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .pip-cache/
    - .venv/

# Setup virtual environment
setup:
  stage: setup
  script:
    - python -m venv .venv
    - source .venv/bin/activate
    - pip install --upgrade pip
    - pip install -r requirements.txt
    - pip install -r requirements-dev.txt
  artifacts:
    paths:
      - .venv/
    expire_in: 1 hour

# Code quality
lint:
  stage: quality
  needs:
    - setup
  script:
    - source .venv/bin/activate
    - flake8 src/ tests/
    - black --check src/ tests/
    - isort --check-only src/ tests/
    - mypy src/

# Security scan
security:
  stage: quality
  needs:
    - setup
  script:
    - source .venv/bin/activate
    - bandit -r src/
    - safety check

# Run tests
test:
  stage: test
  needs:
    - setup
  script:
    - source .venv/bin/activate
    - pytest tests/ --cov=src --cov-report=xml --cov-report=html
  coverage: '/TOTAL.*\s+(\d+%)/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
    paths:
      - htmlcov/
    expire_in: 1 week

# Run analysis (on specific branches)
run_analysis:
  stage: analysis
  needs:
    - test
  script:
    - source .venv/bin/activate
    - python src/main.py --output results/
  artifacts:
    paths:
      - results/
    expire_in: 1 month
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_PIPELINE_SOURCE == "schedule"

# Generate report
generate_report:
  stage: report
  needs:
    - run_analysis
  script:
    - source .venv/bin/activate
    - python src/generate_report.py
  artifacts:
    paths:
      - reports/
    expire_in: 1 month
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

---

# Module 4: Pipeline Features

## Conditional Execution

```yaml
# Using rules
job:
  script: echo "Hello"
  rules:
    # Run on merge requests
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    
    # Run on main branch
    - if: $CI_COMMIT_BRANCH == "main"
    
    # Run on tags
    - if: $CI_COMMIT_TAG
    
    # Run when file changes
    - changes:
        - src/**/*
        - tests/**/*
    
    # Manual trigger
    - when: manual
```

## Artifacts and Dependencies

```yaml
build:
  stage: build
  script:
    - make build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week

test:
  stage: test
  needs:
    - build  # Explicitly depend on build job
  script:
    - ls dist/  # Artifacts available
    - make test
```

## Caching

```yaml
cache:
  # Per-branch cache
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .pub-cache/
    - .pip-cache/
  
  # Or per-file cache (invalidate when file changes)
  key:
    files:
      - package-lock.json
    prefix: ${CI_JOB_NAME}
```

## Services

```yaml
test:
  services:
    - postgres:14
    - redis:7
  variables:
    POSTGRES_DB: test
    POSTGRES_USER: user
    POSTGRES_PASSWORD: pass
  script:
    - npm test
```

## Environments

```yaml
deploy_staging:
  environment:
    name: staging
    url: https://staging.example.com
    on_stop: stop_staging

deploy_production:
  environment:
    name: production
    url: https://example.com
  when: manual

stop_staging:
  script:
    - echo "Stopping staging..."
  environment:
    name: staging
    action: stop
  when: manual
```

---

# Module 5: Pipeline Best Practices

## Speed Optimization

```yaml
# 1. Use caching
cache:
  paths:
    - node_modules/

# 2. Parallel jobs
test_unit:
  parallel: 4  # Split tests across 4 jobs

# 3. Use needs for DAG
job_b:
  needs: [job_a]  # Don't wait for entire stage

# 4. Reduce artifact size
artifacts:
  paths:
    - dist/
  exclude:
    - dist/**/*.map

# 5. Use smaller images
image: node:18-alpine
```

## Security Best Practices

```yaml
# Use CI/CD variables for secrets
variables:
  # Don't put secrets here!
  NODE_ENV: production

deploy:
  script:
    # Use masked/protected variables from GitLab settings
    - echo "$DEPLOY_TOKEN" | docker login -u user --password-stdin
    
    # Use environment-specific variables
    - curl -X POST -H "Authorization: Bearer $API_KEY" ...
```

## Reusable Components

### Include Templates

```yaml
# In .gitlab-ci.yml
include:
  - local: .gitlab/ci/test.yml
  - local: .gitlab/ci/deploy.yml
  - template: Security/SAST.gitlab-ci.yml
```

### Extend Jobs

```yaml
.base_job:
  image: node:18
  cache:
    paths:
      - node_modules/

test:
  extends: .base_job
  script:
    - npm test

lint:
  extends: .base_job
  script:
    - npm run lint
```

---

# Module 6: Debugging Pipelines

## Common Issues

| Issue | Solution |
|-------|----------|
| Job stuck | Check runner availability |
| Cache not working | Verify cache key and paths |
| Artifacts missing | Check paths and expiration |
| Environment not set | Verify variable names |
| Permission denied | Check file permissions in script |

## Debugging Commands

```yaml
debug_job:
  script:
    # Print all environment variables
    - printenv | sort
    
    # Show current directory
    - pwd
    - ls -la
    
    # Show system info
    - uname -a
    
    # Check connectivity
    - curl -I https://example.com
    
    # Sleep to keep job running for debugging
    - sleep 3600
```

## Pipeline Validation

```bash
# Validate .gitlab-ci.yml locally
# Using GitLab CI Lint (in GitLab UI)
# CI/CD → Pipelines → CI Lint

# Using gitlab-ci-local tool
npm install -g gitlab-ci-local
gitlab-ci-local
```

---

**Next Module**: [06_exercises_flutter.md](06_exercises_flutter.md) - Hands-on exercises for Flutter developers
