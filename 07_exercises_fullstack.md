# Git & GitLab Exercises - Full Stack Track
## Hands-On Practice for Web Developers

---

# Exercise 1: Monorepo Setup (15 minutes)

## Objective
Set up a professional full-stack monorepo with proper Git configuration.

## Tasks

### Task 1.1: Create Project Structure
```bash
# Create monorepo structure
mkdir fullstack-app
cd fullstack-app

# Initialize Git
git init

# Create folder structure
mkdir -p backend/src frontend/src shared docs

# Initialize package.json for root
cat > package.json << 'EOF'
{
  "name": "fullstack-app",
  "private": true,
  "workspaces": [
    "backend",
    "frontend",
    "shared"
  ],
  "scripts": {
    "backend": "npm -w backend",
    "frontend": "npm -w frontend",
    "dev": "concurrently \"npm run backend dev\" \"npm run frontend dev\"",
    "test": "npm run backend test && npm run frontend test",
    "lint": "npm run backend lint && npm run frontend lint"
  }
}
EOF

# Initialize backend
cd backend
npm init -y
cd ..

# Initialize frontend
cd frontend
npm init -y
cd ..
```

### Task 1.2: Create .gitignore
```bash
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
.pnpm-store/

# Build outputs
dist/
build/
.next/
out/

# Environment
.env
.env.local
.env.*.local

# IDE
.idea/
.vscode/
*.swp

# Logs
logs/
*.log
npm-debug.log*

# Testing
coverage/
.nyc_output/

# OS
.DS_Store
Thumbs.db

# Misc
*.tgz
.eslintcache
EOF
```

### Task 1.3: Create Initial Commit
```bash
git add .
git commit -m "chore: initialize fullstack monorepo

- Set up workspace structure
- Add backend and frontend packages
- Configure npm workspaces"
```

### Task 1.4: Push to GitLab
```bash
git remote add origin git@gitlab.com:your-username/fullstack-app.git
git push -u origin main
```

## Verification
- [ ] Monorepo structure created
- [ ] Workspaces configured
- [ ] Comprehensive .gitignore
- [ ] Pushed to GitLab

---

# Exercise 2: API Feature Development (25 minutes)

## Objective
Practice feature branch workflow for API development.

## Scenario
Add a user authentication API.

### Task 2.1: Create Feature Branch
```bash
git checkout main
git pull
git checkout -b feature/auth-api
```

### Task 2.2: Implement Backend Auth

**Step 1: Create User Model**

Create `backend/src/models/user.js`:
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
  },
  password: {
    type: String,
    required: true,
    minlength: 8,
  },
  name: {
    type: String,
    required: true,
    trim: true,
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
});

userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

userSchema.methods.comparePassword = async function(candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

```bash
git add backend/src/models/user.js
git commit -m "feat(backend): add User model with password hashing"
```

**Step 2: Create Auth Routes**

Create `backend/src/routes/auth.js`:
```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const User = require('../models/user');

const router = express.Router();

// Register
router.post('/register', async (req, res) => {
  try {
    const { email, password, name } = req.body;
    
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ error: 'Email already registered' });
    }
    
    const user = new User({ email, password, name });
    await user.save();
    
    const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, {
      expiresIn: '7d',
    });
    
    res.status(201).json({
      message: 'User created successfully',
      token,
      user: { id: user._id, email: user.email, name: user.name },
    });
  } catch (error) {
    res.status(500).json({ error: 'Registration failed' });
  }
});

// Login
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findOne({ email });
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, {
      expiresIn: '7d',
    });
    
    res.json({
      token,
      user: { id: user._id, email: user.email, name: user.name },
    });
  } catch (error) {
    res.status(500).json({ error: 'Login failed' });
  }
});

module.exports = router;
```

```bash
git add backend/src/routes/auth.js
git commit -m "feat(backend): add auth routes for register and login

- POST /auth/register - create new user
- POST /auth/login - authenticate user
- JWT token generation"
```

**Step 3: Create Auth Middleware**

Create `backend/src/middleware/auth.js`:
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/user');

const authMiddleware = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    const user = await User.findById(decoded.userId);
    if (!user) {
      return res.status(401).json({ error: 'User not found' });
    }
    
    req.user = user;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

module.exports = authMiddleware;
```

```bash
git add backend/src/middleware/auth.js
git commit -m "feat(backend): add JWT auth middleware"
```

### Task 2.3: Add Tests

Create `backend/src/routes/auth.test.js`:
```javascript
const request = require('supertest');
const app = require('../app');
const User = require('../models/user');

describe('Auth Routes', () => {
  beforeEach(async () => {
    await User.deleteMany({});
  });

  describe('POST /auth/register', () => {
    it('should create a new user', async () => {
      const res = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'password123',
          name: 'Test User',
        });
      
      expect(res.status).toBe(201);
      expect(res.body).toHaveProperty('token');
      expect(res.body.user.email).toBe('test@example.com');
    });

    it('should reject duplicate email', async () => {
      await User.create({
        email: 'test@example.com',
        password: 'password123',
        name: 'Existing User',
      });

      const res = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'password456',
          name: 'New User',
        });
      
      expect(res.status).toBe(400);
    });
  });

  describe('POST /auth/login', () => {
    beforeEach(async () => {
      await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'password123',
          name: 'Test User',
        });
    });

    it('should login with valid credentials', async () => {
      const res = await request(app)
        .post('/auth/login')
        .send({
          email: 'test@example.com',
          password: 'password123',
        });
      
      expect(res.status).toBe(200);
      expect(res.body).toHaveProperty('token');
    });

    it('should reject invalid password', async () => {
      const res = await request(app)
        .post('/auth/login')
        .send({
          email: 'test@example.com',
          password: 'wrongpassword',
        });
      
      expect(res.status).toBe(401);
    });
  });
});
```

```bash
git add backend/src/routes/auth.test.js
git commit -m "test(backend): add auth route tests

- Test user registration
- Test duplicate email rejection
- Test login success and failure"
```

### Task 2.4: Create MR
```bash
git push -u origin feature/auth-api
```

Create MR with description:
```markdown
## Summary
Implements user authentication API with JWT tokens.

## Endpoints
- `POST /auth/register` - Register new user
- `POST /auth/login` - Authenticate user

## Technical Details
- Password hashing with bcrypt (12 rounds)
- JWT tokens with 7-day expiration
- Auth middleware for protected routes

## Testing
- [x] Unit tests added
- [x] Manual testing with Postman

## Security Checklist
- [x] Passwords hashed
- [x] JWT secret from environment
- [x] Input validation
- [x] No sensitive data in responses
```

## Verification
- [ ] Feature branch created
- [ ] Model, routes, middleware implemented
- [ ] Tests written and passing
- [ ] MR created with security checklist

---

# Exercise 3: Frontend Integration with Conflicts (20 minutes)

## Objective
Add frontend auth while handling potential conflicts.

### Task 3.1: Create Frontend Auth Branch
```bash
git checkout main
git pull
git checkout -b feature/auth-frontend
```

### Task 3.2: Implement Auth Service

Create `frontend/src/services/auth.ts`:
```typescript
interface User {
  id: string;
  email: string;
  name: string;
}

interface AuthResponse {
  token: string;
  user: User;
}

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:3001';

export const authService = {
  async register(email: string, password: string, name: string): Promise<AuthResponse> {
    const response = await fetch(`${API_URL}/auth/register`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password, name }),
    });
    
    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Registration failed');
    }
    
    return response.json();
  },

  async login(email: string, password: string): Promise<AuthResponse> {
    const response = await fetch(`${API_URL}/auth/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password }),
    });
    
    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Login failed');
    }
    
    return response.json();
  },

  getToken(): string | null {
    return localStorage.getItem('auth_token');
  },

  setToken(token: string): void {
    localStorage.setItem('auth_token', token);
  },

  removeToken(): void {
    localStorage.removeItem('auth_token');
  },

  isAuthenticated(): boolean {
    return !!this.getToken();
  },
};
```

```bash
git add frontend/src/services/auth.ts
git commit -m "feat(frontend): add auth service

- Implement register and login API calls
- Add token management with localStorage"
```

### Task 3.3: Create Login Component

Create `frontend/src/components/LoginForm.tsx`:
```typescript
import React, { useState } from 'react';
import { authService } from '../services/auth';

interface LoginFormProps {
  onSuccess: () => void;
}

export const LoginForm: React.FC<LoginFormProps> = ({ onSuccess }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    setLoading(true);

    try {
      const { token } = await authService.login(email, password);
      authService.setToken(token);
      onSuccess();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Login failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="login-form">
      <h2>Login</h2>
      
      {error && <div className="error-message">{error}</div>}
      
      <div className="form-group">
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>
      
      <div className="form-group">
        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>
      
      <button type="submit" disabled={loading}>
        {loading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
};
```

```bash
git add frontend/src/components/LoginForm.tsx
git commit -m "feat(frontend): add LoginForm component

- Email and password inputs
- Loading and error states
- Token storage on success"
```

### Task 3.4: Handle Potential Conflict

Simulate a conflict by updating shared code:

```bash
# Someone else merged changes to frontend/src/App.tsx
# When you try to merge, you get conflicts

git fetch origin
git rebase origin/main

# If conflicts occur:
# 1. Open conflicted files
# 2. Resolve conflicts
# 3. git add <resolved-files>
# 4. git rebase --continue

git push -u origin feature/auth-frontend
```

## Verification
- [ ] Frontend auth service created
- [ ] Login component implemented
- [ ] Conflicts resolved (if any)
- [ ] MR created and ready for review

---

# Exercise 4: Database Migration Workflow (20 minutes)

## Objective
Practice handling database migrations with Git.

### Task 4.1: Create Migration Branch
```bash
git checkout main
git pull
git checkout -b feature/user-roles-migration
```

### Task 4.2: Create Migration Files

Create `backend/migrations/001_add_user_roles.js`:
```javascript
module.exports = {
  async up(db) {
    // Add role field to users
    await db.collection('users').updateMany(
      { role: { $exists: false } },
      { $set: { role: 'user' } }
    );
    
    // Create index
    await db.collection('users').createIndex({ role: 1 });
  },

  async down(db) {
    // Remove role field
    await db.collection('users').updateMany(
      {},
      { $unset: { role: '' } }
    );
    
    // Drop index
    await db.collection('users').dropIndex({ role: 1 });
  },
};
```

```bash
git add backend/migrations/001_add_user_roles.js
git commit -m "feat(db): add user roles migration

- Add 'role' field to existing users (default: 'user')
- Create index on role field
- Include rollback capability"
```

### Task 4.3: Update User Model

Update `backend/src/models/user.js`:
```javascript
// Add to schema
role: {
  type: String,
  enum: ['user', 'admin', 'moderator'],
  default: 'user',
},
```

```bash
git add backend/src/models/user.js
git commit -m "feat(backend): add role field to User model

- Support user, admin, moderator roles
- Default role is 'user'"
```

### Task 4.4: Add Role-Based Middleware

Create `backend/src/middleware/roles.js`:
```javascript
const requireRole = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Authentication required' });
    }
    
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
};

module.exports = { requireRole };
```

```bash
git add backend/src/middleware/roles.js
git commit -m "feat(backend): add role-based authorization middleware

- requireRole middleware for route protection
- Support multiple allowed roles"
```

### Task 4.5: Document Migration

Create `backend/migrations/README.md`:
```markdown
# Database Migrations

## Running Migrations

\```bash
# Run all pending migrations
npm run migrate

# Rollback last migration
npm run migrate:down

# Check migration status
npm run migrate:status
\```

## Migration Naming Convention

\`{number}_{description}.js\`

Example: \`001_add_user_roles.js\`

## Writing Migrations

Each migration must export:
- \`up(db)\` - Apply the migration
- \`down(db)\` - Rollback the migration

## Current Migrations

| Migration | Description | Status |
|-----------|-------------|--------|
| 001_add_user_roles | Adds role field to users | Pending |
```

```bash
git add backend/migrations/README.md
git commit -m "docs(db): add migration documentation"
git push -u origin feature/user-roles-migration
```

## Verification
- [ ] Migration file created with up/down methods
- [ ] Model updated with new field
- [ ] Middleware for role checking
- [ ] Documentation added
- [ ] All changes committed with clear messages

---

# Exercise 5: Hotfix Workflow (15 minutes)

## Objective
Practice emergency hotfix process.

## Scenario
Critical bug in production - users can't login!

### Task 5.1: Create Hotfix Branch
```bash
# Start from main (production)
git checkout main
git pull

# Create hotfix branch
git checkout -b hotfix/fix-login-crash
```

### Task 5.2: Implement Fix
```javascript
// backend/src/routes/auth.js
// Bug: Missing null check causing crash

// Before (buggy):
const user = await User.findOne({ email });
const isValid = await user.comparePassword(password);

// After (fixed):
const user = await User.findOne({ email });
if (!user) {
  return res.status(401).json({ error: 'Invalid credentials' });
}
const isValid = await user.comparePassword(password);
```

```bash
git add backend/src/routes/auth.js
git commit -m "fix(auth): add null check before password comparison

Fixes #123 - Users unable to login

The login endpoint was crashing when attempting to call
comparePassword on a null user object. Added explicit
null check before comparison."
```

### Task 5.3: Add Regression Test
```javascript
// Add to auth.test.js
it('should handle non-existent user gracefully', async () => {
  const res = await request(app)
    .post('/auth/login')
    .send({
      email: 'nonexistent@example.com',
      password: 'password123',
    });
  
  expect(res.status).toBe(401);
  expect(res.body.error).toBe('Invalid credentials');
});
```

```bash
git add backend/src/routes/auth.test.js
git commit -m "test(auth): add regression test for null user login"
```

### Task 5.4: Merge and Deploy
```bash
# Push hotfix
git push -u origin hotfix/fix-login-crash

# Create MR with expedited review
# After approval, merge to main

git checkout main
git merge --no-ff hotfix/fix-login-crash
git tag -a v1.0.1 -m "Hotfix: fix login crash for non-existent users"
git push origin main --tags

# Also merge to develop
git checkout develop
git merge --no-ff hotfix/fix-login-crash
git push origin develop

# Cleanup
git branch -d hotfix/fix-login-crash
git push origin --delete hotfix/fix-login-crash
```

## Verification
- [ ] Hotfix branch from main
- [ ] Bug fixed with proper commit message
- [ ] Regression test added
- [ ] Merged to main and develop
- [ ] Tag created for hotfix release
- [ ] Branch cleaned up

---

# Quick Reference: Full Stack Git Patterns

## Branch Naming
```
feature/add-auth-api
feature/JIRA-456-user-dashboard
bugfix/fix-cors-issue
hotfix/security-patch-jwt
release/2.0.0
refactor/split-monolith
```

## Commit Messages
```
feat(api): add user registration endpoint
fix(frontend): resolve form validation bug
refactor(db): optimize query performance
test(auth): add integration tests
docs(api): update OpenAPI specification
chore(deps): update React to v18
```

## Monorepo Commands
```bash
# Work on specific package
cd backend && git add .
git commit -m "feat(backend): add feature"

# Or from root
git add backend/
git commit -m "feat(backend): add feature"

# Commit both packages
git add backend/ frontend/
git commit -m "feat: implement full-stack auth"
```

---

**Congratulations!** You've completed the Full Stack track exercises. Apply these workflows to your real projects!
