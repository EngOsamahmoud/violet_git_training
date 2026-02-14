# Git & GitLab Exercises - Flutter Track
## Hands-On Practice for Mobile Developers

---

# Exercise 1: Repository Setup (15 minutes)

## Objective
Set up a professional Flutter project with proper Git configuration.

## Tasks

### Task 1.1: Initialize Repository
```bash
# 1. Create new Flutter project
flutter create git_training_app
cd git_training_app

# 2. Initialize Git (if not already done)
git init

# 3. Configure local Git settings
git config user.name "Your Name"
git config user.email "your.email@example.com"

# 4. Verify configuration
git config --list --local
```

### Task 1.2: Create .gitignore
Create a comprehensive `.gitignore` for Flutter:

```bash
# Create .gitignore
cat > .gitignore << 'EOF'
# Flutter/Dart
.dart_tool/
.packages
build/
.flutter-plugins
.flutter-plugins-dependencies
*.iml

# Android
android/.gradle/
android/app/debug/
android/app/profile/
android/app/release/
android/local.properties
*.jks
*.keystore

# iOS
ios/Pods/
ios/.symlinks/
ios/Flutter/Flutter.framework
ios/Flutter/Flutter.podspec
ios/Runner.xcworkspace/
ios/Flutter/Generated.xcconfig

# IDE
.idea/
.vscode/
*.swp
*.swo

# Environment
.env
.env.*
!.env.example

# Coverage
coverage/
*.lcov

# Generated files
*.g.dart
*.freezed.dart
*.mocks.dart

# Misc
.DS_Store
Thumbs.db
EOF
```

### Task 1.3: Create Initial Commit
```bash
# Stage all files
git add .

# Check what will be committed
git status

# Create initial commit
git commit -m "chore: initial Flutter project setup

- Created Flutter project structure
- Added comprehensive .gitignore
- Ready for feature development"
```

### Task 1.4: Connect to GitLab
```bash
# Add remote repository
git remote add origin git@gitlab.com:your-username/git-training-app.git

# Push to GitLab
git push -u origin main
```

## Verification
- [ ] Repository initialized
- [ ] .gitignore includes Flutter-specific entries
- [ ] Initial commit created with proper message
- [ ] Repository pushed to GitLab

---

# Exercise 2: Feature Branch Workflow (25 minutes)

## Objective
Practice the complete feature development workflow.

## Scenario
Add a new "Profile Screen" feature to the app.

### Task 2.1: Create Feature Branch
```bash
# Ensure you're on main and up to date
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/profile-screen

# Verify branch
git branch
```

### Task 2.2: Implement Feature (Step by Step)

**Step 1: Create Profile Entity**

Create `lib/features/profile/domain/entities/profile_entity.dart`:
```dart
import 'package:equatable/equatable.dart';

class ProfileEntity extends Equatable {
  final String id;
  final String name;
  final String email;
  final String? avatarUrl;

  const ProfileEntity({
    required this.id,
    required this.name,
    required this.email,
    this.avatarUrl,
  });

  @override
  List<Object?> get props => [id, name, email, avatarUrl];
}
```

```bash
# Commit this change
git add lib/features/profile/domain/entities/profile_entity.dart
git commit -m "feat(profile): add ProfileEntity

- Create immutable profile entity
- Implement Equatable for value comparison"
```

**Step 2: Create Profile Screen**

Create `lib/features/profile/presentation/screens/profile_screen.dart`:
```dart
import 'package:flutter/material.dart';

class ProfileScreen extends StatelessWidget {
  const ProfileScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Profile'),
      ),
      body: const Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            CircleAvatar(
              radius: 50,
              child: Icon(Icons.person, size: 50),
            ),
            SizedBox(height: 16),
            Text(
              'John Doe',
              style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
            ),
            SizedBox(height: 8),
            Text(
              'john.doe@example.com',
              style: TextStyle(fontSize: 16, color: Colors.grey),
            ),
          ],
        ),
      ),
    );
  }
}
```

```bash
# Commit this change
git add lib/features/profile/presentation/screens/profile_screen.dart
git commit -m "feat(profile): add ProfileScreen UI

- Create basic profile screen layout
- Add avatar, name, and email display"
```

**Step 3: Add Navigation**

Update `lib/main.dart` to include navigation:
```dart
// Add import
import 'features/profile/presentation/screens/profile_screen.dart';

// Add route or navigation
```

```bash
# Commit navigation changes
git add lib/main.dart
git commit -m "feat(profile): integrate profile screen navigation"
```

### Task 2.3: Push Feature Branch
```bash
# Push feature branch to GitLab
git push -u origin feature/profile-screen
```

### Task 2.4: Create Merge Request

In GitLab:
1. Go to your repository
2. Click "Create merge request"
3. Fill in details:
   - Title: `feat(profile): implement user profile screen`
   - Description: Use the MR template
   - Assignee: Yourself
   - Labels: `feature`, `flutter`

### Task 2.5: Simulate Code Review

Add a comment suggesting a change, then implement it:

```bash
# Make requested change (e.g., add const constructor)
# ... edit file ...

# Commit the fix
git add .
git commit -m "fix(profile): address review feedback

- Add const constructors
- Improve widget structure"

# Push changes
git push
```

### Task 2.6: Merge the MR

1. Verify all checks pass
2. Click "Merge"
3. Delete source branch

```bash
# Update local main
git checkout main
git pull origin main

# Delete local feature branch
git branch -d feature/profile-screen
```

## Verification
- [ ] Feature branch created from main
- [ ] Multiple meaningful commits made
- [ ] Branch pushed to GitLab
- [ ] Merge request created with proper description
- [ ] MR merged successfully
- [ ] Local branches cleaned up

---

# Exercise 3: Handling Merge Conflicts (20 minutes)

## Objective
Learn to resolve merge conflicts confidently.

## Setup
This exercise requires two branches with conflicting changes.

### Task 3.1: Create Conflicting Branches

```bash
# Start from main
git checkout main
git pull

# Create first branch
git checkout -b feature/update-theme-colors

# Edit lib/main.dart - change theme
# Change: primarySwatch: Colors.blue
# To: primarySwatch: Colors.purple
git add .
git commit -m "feat(theme): change primary color to purple"
git push -u origin feature/update-theme-colors

# Go back to main
git checkout main

# Create second branch (conflicting)
git checkout -b feature/update-theme-green

# Edit lib/main.dart - change same line
# Change: primarySwatch: Colors.blue
# To: primarySwatch: Colors.green
git add .
git commit -m "feat(theme): change primary color to green"
git push -u origin feature/update-theme-green
```

### Task 3.2: Merge First Branch
```bash
# Merge purple branch first
git checkout main
git merge feature/update-theme-colors
git push origin main
```

### Task 3.3: Experience the Conflict
```bash
# Try to merge green branch
git checkout feature/update-theme-green
git merge main

# You'll see:
# CONFLICT (content): Merge conflict in lib/main.dart
# Automatic merge failed; fix conflicts and then commit the result.
```

### Task 3.4: Resolve the Conflict

Open `lib/main.dart` and find:
```dart
<<<<<<< HEAD
        primarySwatch: Colors.green,
=======
        primarySwatch: Colors.purple,
>>>>>>> main
```

Resolve by choosing one or combining:
```dart
        // Decision: Use purple as primary, green as secondary
        primarySwatch: Colors.purple,
        // Add secondary color
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.purple,
          secondary: Colors.green,
        ),
```

### Task 3.5: Complete the Merge
```bash
# Stage resolved file
git add lib/main.dart

# Complete merge
git commit -m "merge: integrate theme changes

- Resolved conflict between purple and green themes
- Used purple as primary, green as secondary"

# Push resolved branch
git push origin feature/update-theme-green
```

### Task 3.6: Document Your Process
Write down:
1. What caused the conflict?
2. How did you decide what to keep?
3. How would you prevent this in the future?

## Verification
- [ ] Two conflicting branches created
- [ ] Conflict encountered during merge
- [ ] Conflict resolved correctly
- [ ] Merge committed with descriptive message
- [ ] Both changes integrated appropriately

---

# Exercise 4: Release Workflow (20 minutes)

## Objective
Practice creating releases for mobile apps.

## Scenario
Prepare version 1.0.0 of your app for release.

### Task 4.1: Version Bump

Update `pubspec.yaml`:
```yaml
version: 1.0.0+1
```

Update `CHANGELOG.md`:
```markdown
# Changelog

## [1.0.0] - 2024-02-15

### Added
- Initial release
- Profile screen feature
- Theme customization

### Features
- User profile display
- Avatar support
- Dark/Light theme

### Technical
- Clean Architecture implementation
- BLoC state management
```

```bash
# Commit version changes
git add pubspec.yaml CHANGELOG.md
git commit -m "chore(release): prepare version 1.0.0

- Bump version to 1.0.0+1
- Update CHANGELOG with release notes"
```

### Task 4.2: Create Release Branch (GitFlow)
```bash
# Create release branch
git checkout -b release/1.0.0

# Any final fixes go here
# ...

# Push release branch
git push -u origin release/1.0.0
```

### Task 4.3: Merge to Main and Tag
```bash
# Merge to main
git checkout main
git merge --no-ff release/1.0.0 -m "release: version 1.0.0"

# Create annotated tag
git tag -a v1.0.0 -m "Version 1.0.0

Features:
- User profile screen
- Theme customization
- Initial release"

# Push main and tags
git push origin main
git push origin v1.0.0
# Or push all tags: git push --tags
```

### Task 4.4: Create GitLab Release

In GitLab:
1. Go to Deployments → Releases
2. Click "New release"
3. Select tag `v1.0.0`
4. Add release notes from CHANGELOG
5. Attach build artifacts (APK/IPA) if available

### Task 4.5: Merge Back to Develop
```bash
# If using GitFlow, merge to develop
git checkout develop
git merge --no-ff release/1.0.0
git push origin develop

# Delete release branch
git branch -d release/1.0.0
git push origin --delete release/1.0.0
```

## Verification
- [ ] Version bumped in pubspec.yaml
- [ ] CHANGELOG updated
- [ ] Release branch created
- [ ] Tag created with proper message
- [ ] GitLab release created
- [ ] Release merged to main and develop

---

# Exercise 5: Collaborative Workflow (20 minutes)

## Objective
Simulate team collaboration with code review.

## Scenario
Work in pairs or simulate reviewing your own code.

### Task 5.1: Create Feature as Developer A
```bash
# Developer A creates a feature
git checkout main
git pull
git checkout -b feature/settings-screen

# Create settings screen
# lib/features/settings/presentation/screens/settings_screen.dart
```

Create the settings screen:
```dart
import 'package:flutter/material.dart';

class SettingsScreen extends StatefulWidget {
  const SettingsScreen({super.key});

  @override
  State<SettingsScreen> createState() => _SettingsScreenState();
}

class _SettingsScreenState extends State<SettingsScreen> {
  bool _notificationsEnabled = true;
  bool _darkMode = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Settings')),
      body: ListView(
        children: [
          SwitchListTile(
            title: const Text('Enable Notifications'),
            subtitle: const Text('Receive push notifications'),
            value: _notificationsEnabled,
            onChanged: (value) {
              setState(() => _notificationsEnabled = value);
            },
          ),
          SwitchListTile(
            title: const Text('Dark Mode'),
            subtitle: const Text('Use dark theme'),
            value: _darkMode,
            onChanged: (value) {
              setState(() => _darkMode = value);
            },
          ),
          const Divider(),
          ListTile(
            leading: const Icon(Icons.info),
            title: const Text('About'),
            onTap: () {
              // Show about dialog
            },
          ),
        ],
      ),
    );
  }
}
```

```bash
git add .
git commit -m "feat(settings): add settings screen

- Add notification toggle
- Add dark mode toggle
- Add about section"
git push -u origin feature/settings-screen
```

### Task 5.2: Create MR and Request Review

Create MR with description:
```markdown
## Summary
Implements the settings screen with basic app preferences.

## Changes
- Added notification toggle
- Added dark mode toggle
- Added about section

## Testing Done
- [x] Tested on Android emulator
- [x] Tested toggle functionality
- [ ] UI tests (TODO)

## Screenshots
[Add screenshots here]
```

### Task 5.3: Review as Developer B

Review the code and leave comments:

1. **Suggestion**: "Consider extracting toggle logic to a BLoC"
2. **Issue**: "The `_darkMode` state doesn't persist between sessions"
3. **Praise**: "Good use of const constructors!"

### Task 5.4: Address Feedback

```bash
# Address feedback
# Add SharedPreferences for persistence
# (simplified example)

git add .
git commit -m "fix(settings): address review feedback

- Add state persistence using SharedPreferences
- Extract toggle logic for future BLoC integration"
git push
```

### Task 5.5: Approve and Merge

1. Developer B approves the MR
2. Developer A merges
3. Both update their local main

```bash
git checkout main
git pull origin main
```

## Verification
- [ ] Feature branch created
- [ ] MR created with proper description
- [ ] Code review comments provided
- [ ] Feedback addressed
- [ ] MR approved and merged
- [ ] Local repositories updated

---

# Quick Reference: Flutter Git Patterns

## Branch Naming
```
feature/add-login-screen
feature/JIRA-123-user-profile
bugfix/fix-navigation-crash
hotfix/critical-auth-fix
release/1.2.0
refactor/extract-theme-config
```

## Commit Messages
```
feat(auth): add biometric login support
fix(cart): resolve total calculation bug
refactor(api): extract network client
test(profile): add widget tests
docs(readme): update installation guide
chore(deps): update flutter to 3.16
```

## Common Commands
```bash
# Start new feature
git checkout main && git pull && git checkout -b feature/name

# Save work in progress
git stash
git stash pop

# Update feature branch
git fetch origin && git rebase origin/main

# Clean up after merge
git checkout main && git pull && git branch -d feature/name
```

---

**Congratulations!** You've completed the Flutter track exercises. Continue practicing these workflows in your real projects!
