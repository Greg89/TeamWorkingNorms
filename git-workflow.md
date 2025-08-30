# Git Workflow & Branching Strategy

**Team Name:** [TEAM NAME]  
**Project/Product:** [PROJECT NAME]  
**Date Created:** [DATE]  
**Last Updated:** [DATE]  
**Next Review:** [DATE]

---

## 🎯 Purpose

A consistent Git workflow and branching strategy ensures our team can collaborate effectively, maintain code quality, and deploy safely. These guidelines establish how we use version control to manage our codebase and coordinate development efforts.

---

## 🌳 Branching Strategy

### Branch Types & Naming Conventions

#### Main Branches
**`main` (or `master`):**
- **Purpose:** Production-ready code
- **Protection:** Always protected, requires PR + reviews
- **Deployment:** Auto-deploys to production
- **Stability:** Must always be in deployable state

**`develop` (if using Git Flow):**
- **Purpose:** Integration branch for features
- **Protection:** Protected, requires PR + reviews  
- **Deployment:** Auto-deploys to staging
- **Merge Source:** Feature branches merge here first

#### Feature Branches
**Naming Convention:** `feature/[ticket-id]-[brief-description]`
**Examples:**
- `feature/USER-123-add-login-functionality`
- `feature/TASK-456-optimize-database-queries`
- `feature/update-payment-processing`

**Guidelines:**
- Branch from `main` (or `develop`)
- One feature per branch
- Short-lived (1-2 weeks maximum)
- Regularly sync with base branch

#### Bug Fix Branches
**Naming Convention:** `bugfix/[ticket-id]-[brief-description]`
**Examples:**
- `bugfix/BUG-789-fix-login-redirect`
- `bugfix/ISSUE-321-resolve-memory-leak`
- `bugfix/fix-responsive-layout`

**Guidelines:**
- Branch from `main` (or `develop`)
- Focus on single issue
- Include tests to prevent regression

#### Hotfix Branches
**Naming Convention:** `hotfix/[ticket-id]-[brief-description]`
**Examples:**
- `hotfix/URGENT-999-fix-payment-crash`
- `hotfix/SECURITY-111-patch-vulnerability`

**Guidelines:**
- Branch from `main`
- For critical production issues only
- Merge to both `main` and `develop`
- Deploy immediately after merge

#### Release Branches (if using Git Flow)
**Naming Convention:** `release/[version-number]`
**Examples:**
- `release/v1.2.0`
- `release/2023.11.15`

**Guidelines:**
- Branch from `develop`
- Only bug fixes and release preparation
- Merge to both `main` and `develop`

### Branch Protection Rules

#### Main Branch Protection
- [ ] **Require pull request reviews** (minimum [2] reviewers)
- [ ] **Dismiss stale reviews** when new commits are pushed
- [ ] **Require status checks** to pass before merging
- [ ] **Require branches to be up to date** before merging
- [ ] **Require linear history** (no merge commits)
- [ ] **Restrict force pushes** and deletions
- [ ] **Require signed commits** (if using commit signing)

#### Review Requirements
**Required Reviewers:**
- At least [2] team members
- Code owner approval for protected paths
- Security team approval for security-related changes
- Architecture review for significant changes

**Required Status Checks:**
- [ ] All CI tests pass
- [ ] Code coverage meets threshold ([80%])
- [ ] Security scan passes
- [ ] Linting passes
- [ ] Build succeeds

---

## 🔄 Workflow Process

### Feature Development Workflow

#### 1. Planning & Setup
```bash
# Start from latest main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/TICKET-123-add-user-profile

# Set upstream tracking
git push -u origin feature/TICKET-123-add-user-profile
```

#### 2. Development Cycle
```bash
# Regular development work
git add .
git commit -m "feat: add user profile form validation"

# Push changes frequently
git push origin feature/TICKET-123-add-user-profile

# Keep branch updated (daily or before major work)
git checkout main
git pull origin main
git checkout feature/TICKET-123-add-user-profile
git rebase main  # or git merge main
```

#### 3. Preparing for Review
```bash
# Interactive rebase to clean up commits
git rebase -i main

# Final sync with main
git rebase main

# Force push if rebased (use with caution)
git push --force-with-lease origin feature/TICKET-123-add-user-profile

# Create pull request via GitHub/GitLab/etc.
```

#### 4. Post-Review & Merge
```bash
# After approval, merge via platform UI
# Or if using command line:
git checkout main
git pull origin main
git merge --squash feature/TICKET-123-add-user-profile
git push origin main

# Clean up
git branch -d feature/TICKET-123-add-user-profile
git push origin --delete feature/TICKET-123-add-user-profile
```

### Hotfix Workflow

#### Emergency Production Fix
```bash
# Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/URGENT-999-fix-payment-crash

# Make minimal fix
# ... edit files ...
git add .
git commit -m "hotfix: resolve payment processing crash"

# Push and create urgent PR
git push -u origin hotfix/URGENT-999-fix-payment-crash
# Create PR with URGENT label
```

#### Post-Hotfix Cleanup
```bash
# After merge to main, also merge to develop (if using Git Flow)
git checkout develop
git pull origin develop
git merge main
git push origin develop

# Clean up hotfix branch
git branch -d hotfix/URGENT-999-fix-payment-crash
git push origin --delete hotfix/URGENT-999-fix-payment-crash
```

---

## 📝 Commit Message Standards

### Commit Message Format
We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit Types
- **feat:** New feature for the user
- **fix:** Bug fix for the user
- **docs:** Documentation changes
- **style:** Code style changes (formatting, missing semicolons, etc.)
- **refactor:** Code refactoring without changing functionality
- **perf:** Performance improvements
- **test:** Adding or updating tests
- **chore:** Maintenance tasks, dependency updates
- **ci:** CI/CD configuration changes
- **build:** Build system or external dependency changes

### Examples
```bash
# Feature
git commit -m "feat(auth): add OAuth2 login integration"

# Bug fix
git commit -m "fix(payment): resolve credit card validation error"

# Documentation
git commit -m "docs: update API documentation for user endpoints"

# Breaking change
git commit -m "feat(api): change user model structure

BREAKING CHANGE: User.name field split into firstName and lastName"

# With scope and issue reference
git commit -m "fix(cart): prevent duplicate items being added

Resolves issue where clicking 'Add to Cart' rapidly would create
duplicate entries in the shopping cart.

Fixes #123"
```

### Commit Message Guidelines
**Do:**
- Use imperative mood ("add" not "added" or "adds")
- Keep first line under 50 characters
- Capitalize first letter of description
- Include ticket/issue references when applicable
- Explain "what" and "why" in the body for complex changes

**Don't:**
- End the subject line with a period
- Use vague messages like "fix bug" or "update code"
- Include debugging or temporary code
- Mix multiple unrelated changes in one commit

---

## 🔀 Merge Strategies

### Merge Options

#### Squash and Merge (Recommended)
**When to Use:** Feature branches, clean history preferred
**Pros:**
- Clean, linear history
- Single commit per feature
- Easy to revert features

**Cons:**
- Loses detailed commit history
- Harder to track incremental changes

```bash
# Via GitHub UI: "Squash and merge"
# Via command line:
git checkout main
git merge --squash feature/branch-name
git commit -m "feat: implement user authentication"
```

#### Merge Commit
**When to Use:** Preserving branch context is important
**Pros:**
- Preserves complete history
- Shows branch structure
- Easy to see feature scope

**Cons:**
- More complex history
- Harder to read git log

```bash
git checkout main
git merge --no-ff feature/branch-name
```

#### Rebase and Merge
**When to Use:** Want linear history with individual commits
**Pros:**
- Linear history
- Preserves individual commits
- Clean git log

**Cons:**
- Rewrites commit history
- Can be confusing for beginners

```bash
git checkout feature/branch-name
git rebase main
git checkout main
git merge --ff-only feature/branch-name
```

### Team Decision
**Our preferred strategy:** [Choose one and document decision]
- ✅ Squash and Merge for feature branches
- ✅ Regular merge for hotfixes and release branches
- ✅ Rebase for keeping feature branches up to date

---

## 🏷️ Tagging & Releases

### Version Tagging Strategy
**Versioning Scheme:** [Semantic Versioning (SemVer) / Date-based / Other]

#### Semantic Versioning (MAJOR.MINOR.PATCH)
```bash
# Major version (breaking changes)
git tag -a v2.0.0 -m "Release v2.0.0: Major API redesign"

# Minor version (new features)
git tag -a v1.4.0 -m "Release v1.4.0: Add user preferences"

# Patch version (bug fixes)
git tag -a v1.3.1 -m "Release v1.3.1: Fix authentication bug"

# Push tags
git push origin --tags
```

#### Release Process
1. **Code freeze** on release branch
2. **Final testing** and bug fixes
3. **Update version** numbers and changelog
4. **Create release tag** on main branch
5. **Deploy to production**
6. **Create release notes** on platform (GitHub/GitLab)

### Release Notes Template
```markdown
# Release v1.4.0 - [Date]

## 🚀 New Features
- Feature description with user benefit
- Another new feature

## 🐛 Bug Fixes  
- Fixed issue with login redirect
- Resolved performance problem in dashboard

## 🔧 Improvements
- Enhanced error messaging
- Updated dependencies

## ⚠️ Breaking Changes
- API endpoint /old-endpoint removed
- Configuration file format changed

## 📖 Migration Guide
- Steps for users to update their integrations
- Configuration changes needed
```

---

## 🔧 Git Configuration & Tools

### Required Git Configuration
```bash
# Set up user information
git config --global user.name "Your Full Name"
git config --global user.email "your.email@company.com"

# Set default branch name
git config --global init.defaultBranch main

# Enable autosquash for interactive rebases
git config --global rebase.autosquash true

# Set up pull strategy
git config --global pull.rebase true

# Enable commit signing (if required)
git config --global commit.gpgsign true
git config --global user.signingkey [YOUR_GPG_KEY_ID]
```

### Recommended Tools & Aliases
```bash
# Useful Git aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'

# Advanced aliases
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
git config --global alias.cleanup "!git branch --merged | grep -v '\\*\\|main\\|develop' | xargs -n 1 git branch -d"
```

### IDE/Editor Integration
**Recommended Extensions:**
- **VS Code:** GitLens, Git Graph, Git History
- **IntelliJ:** Built-in Git integration
- **Command Line:** tig, hub/gh, git-extras

**Pre-commit Hooks:**
```bash
# Install pre-commit framework
pip install pre-commit

# Create .pre-commit-config.yaml
# Add hooks for linting, formatting, etc.

# Install hooks
pre-commit install
```

---

## 🚨 Troubleshooting Common Issues

### Merge Conflicts
```bash
# When merge conflicts occur
git status  # See conflicted files

# Edit files to resolve conflicts
# Look for <<<<<<< ======= >>>>>>> markers

# After resolving conflicts
git add resolved-file.js
git commit -m "resolve merge conflict in user authentication"

# Or during rebase
git rebase --continue
```

### Recovering from Mistakes

#### Undo Last Commit (Not Pushed)
```bash
# Keep changes, undo commit
git reset --soft HEAD~1

# Discard changes and commit
git reset --hard HEAD~1
```

#### Undo Changes After Push
```bash
# Create revert commit
git revert HEAD

# For range of commits
git revert HEAD~3..HEAD
```

#### Recover Deleted Branch
```bash
# Find the commit hash
git reflog

# Recreate branch
git checkout -b recovered-branch [commit-hash]
```

#### Force Push Recovery
```bash
# Check reflog to find previous state
git reflog

# Reset to previous state
git reset --hard HEAD@{n}

# Force push to restore
git push --force-with-lease origin branch-name
```

### Large File Handling
```bash
# If accidentally committed large files
# Use BFG Repo-Cleaner or git filter-branch

# For future large files, use Git LFS
git lfs track "*.psd"
git add .gitattributes
git add large-file.psd
git commit -m "add large design file"
```

---

## 📊 Monitoring & Metrics

### Repository Health Metrics
**Code Quality:**
- Average PR size (lines changed)
- Review time metrics
- Merge frequency
- Branch lifetime

**Team Collaboration:**
- Contributors per release
- Code review participation
- Knowledge sharing (commits across areas)

**Process Adherence:**
- Commit message format compliance
- Branch naming convention adherence
- Direct pushes to main (should be zero)

### Regular Audits
**Monthly Review:**
- Clean up stale branches
- Review large files in repository
- Check for sensitive data leaks
- Assess commit message quality

**Quarterly Review:**
- Repository structure optimization
- Access permissions audit
- Workflow process improvements
- Tool integration assessment

---

## 🎓 Training & Best Practices

### Onboarding New Team Members
**Git Skills Assessment:**
- Basic Git knowledge (clone, commit, push, pull)
- Branching and merging understanding
- Conflict resolution experience
- Tool familiarity

**Training Checklist:**
- [ ] Repository access setup
- [ ] Local Git configuration
- [ ] IDE/editor integration
- [ ] Team workflow walkthrough
- [ ] Practice with safe repository

### Advanced Git Training
**Topics to Cover:**
- Interactive rebasing
- Cherry-picking commits
- Advanced merge strategies
- Git hooks and automation
- Performance optimization

**Resources:**
- Internal Git workshop materials
- External training courses
- Hands-on practice sessions
- Peer mentoring program

---

## 🔒 Security Considerations

### Sensitive Information
**Never Commit:**
- Passwords, API keys, tokens
- Database connection strings
- Private keys or certificates
- Personal information or PII
- Proprietary business data

**Protection Strategies:**
- Use environment variables
- Implement pre-commit hooks
- Regular secret scanning
- .gitignore configuration

### Access Control
**Repository Permissions:**
- Read access: All team members
- Write access: Team members only
- Admin access: Team leads and managers
- External collaborator guidelines

**Branch Protection:**
- Main branch: Maximum protection
- Develop branch: Standard protection
- Feature branches: Minimal protection

---

## ✍️ Team Commitment

We commit to following this Git workflow and branching strategy to ensure consistent, high-quality collaboration and code management.

**Our Commitments:**
- We will follow the established branching strategy
- We will write clear, descriptive commit messages
- We will keep our branches up to date and clean
- We will use pull requests for all changes to protected branches
- We will help each other learn and improve our Git skills

**Team Signatures:**

| Name | Role | Signature | Date |
|------|------|-----------|------|
| [Name] | [Role] | _________________ | _______ |
| [Name] | [Role] | _________________ | _______ |
| [Name] | [Role] | _________________ | _______ |

---

*"Good version control is like good documentation—it tells the story of how our code evolved and why."*

**Last Review:** [DATE]  
**Next Scheduled Review:** [DATE]

---

## 📋 Quick Reference

### Common Commands
```bash
# Start new feature
git checkout main && git pull && git checkout -b feature/TICKET-123-description

# Update feature branch
git checkout main && git pull && git checkout feature/branch && git rebase main

# Clean up merged branches
git branch --merged | grep -v "\\*\\|main\\|develop" | xargs -n 1 git branch -d

# Check what will be pushed
git log origin/main..HEAD --oneline
```

### Emergency Procedures
```bash
# Emergency rollback
git revert HEAD~1  # Revert last commit
git push origin main

# Quick hotfix
git checkout main && git pull && git checkout -b hotfix/urgent-fix
# ... make fix ...
git commit -m "hotfix: critical issue resolution"
```
