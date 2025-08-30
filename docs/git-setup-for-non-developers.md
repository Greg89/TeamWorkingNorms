# Git Setup Guide for Non-Developers

**Audience:** Scrum Masters, Product Owners, Team Leads, and other non-developer team members  
**Time Required:** 30-45 minutes  
**Difficulty:** Beginner-friendly  

---

## 🎯 What You'll Learn

By the end of this guide, you'll be able to:
- ✅ Install and configure Git on your computer
- ✅ Create accounts on GitHub/GitLab/Azure DevOps
- ✅ Clone this team working agreements repository
- ✅ Make simple changes to team documents
- ✅ Save and share your changes with the team

## 🤔 Why Do I Need Git?

**Git** is a tool that helps teams collaborate on documents and track changes over time. Think of it like:
- **Google Docs version history** - but more powerful
- **Track Changes in Word** - but for any type of file
- **Shared folder** - but with full history of who changed what and when

**For team working agreements, Git helps you:**
- See how your team's processes have evolved
- Make sure everyone is working on the latest version
- Safely experiment with changes without breaking anything
- Collaborate with multiple team members simultaneously

---

## 🖥️ Step 1: Install Git

### For Windows Users

#### Option A: Git for Windows (Recommended)
1. **Download Git:**
   - Go to [https://git-scm.com/download/win](https://git-scm.com/download/win)
   - Click "Download for Windows"
   - The download should start automatically

2. **Install Git:**
   - Run the downloaded file (`Git-2.x.x-64-bit.exe`)
   - **Important settings during installation:**
     - ✅ **Default editor:** Choose "Use Visual Studio Code" (if you have it) or "Use Notepad"
     - ✅ **PATH environment:** Choose "Git from the command line and also from 3rd-party software"
     - ✅ **HTTPS transport backend:** Choose "Use the native Windows Secure Channel library"
     - ✅ **Line ending conversions:** Choose "Checkout Windows-style, commit Unix-style"
     - ✅ **Terminal emulator:** Choose "Use MinTTY"
     - ✅ For other options, the defaults are fine

3. **Verify Installation:**
   - Press `Windows + R`, type `cmd`, press Enter
   - Type: `git --version`
   - You should see something like: `git version 2.42.0.windows.1`

#### Option B: GitHub Desktop (Easier for Beginners)
1. **Download GitHub Desktop:**
   - Go to [https://desktop.github.com/](https://desktop.github.com/)
   - Click "Download for Windows"

2. **Install and Sign In:**
   - Run the installer
   - Sign in with your GitHub account (create one if needed)
   - GitHub Desktop includes Git automatically

### For Mac Users

#### Option A: Using Homebrew (Recommended)
```bash
# Install Homebrew first (if you don't have it)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Git
brew install git
```

#### Option B: Download from Git Website
1. Go to [https://git-scm.com/download/mac](https://git-scm.com/download/mac)
2. Download and run the installer
3. Follow the installation prompts

#### Option C: GitHub Desktop for Mac
1. Go to [https://desktop.github.com/](https://desktop.github.com/)
2. Download and install GitHub Desktop
3. Sign in with your GitHub account

---

## 🌐 Step 2: Create Online Accounts

### GitHub Account (Most Common)
1. **Go to GitHub:**
   - Visit [https://github.com](https://github.com)
   - Click "Sign up"

2. **Choose Username Wisely:**
   - Use your real name or professional handle
   - Examples: `sarah-johnson`, `mike.chen`, `scrum-master-alex`
   - Avoid: `coolguy123`, `temporary-account`

3. **Verify Your Email:**
   - Check your email and click the verification link
   - This is important for team collaboration

### Alternative Platforms
**GitLab:** [https://gitlab.com](https://gitlab.com)  
**Azure DevOps:** [https://dev.azure.com](https://dev.azure.com)  
**Bitbucket:** [https://bitbucket.org](https://bitbucket.org)

*Ask your development team which platform your organization uses.*

---

## ⚙️ Step 3: Configure Git

### Set Up Your Identity
Open your terminal/command prompt and run these commands:

```bash
# Set your name (use your real name)
git config --global user.name "Sarah Johnson"

# Set your email (use the same email as your GitHub account)
git config --global user.email "sarah.johnson@company.com"

# Set default branch name
git config --global init.defaultBranch main
```

### Optional: Make Git Easier to Use
```bash
# Colorful output (makes Git easier to read)
git config --global color.ui auto

# Better log formatting
git config --global alias.lg "log --oneline --graph --decorate"

# Easier commands
git config --global alias.st status
git config --global alias.co checkout
```

### Verify Your Configuration
```bash
git config --list
```

You should see your name and email in the output.

---

## 📂 Step 4: Get the Team Working Agreements Repository

### Method 1: Using Command Line (Recommended)

1. **Choose a Location:**
   - Create a folder like `C:\MyTeam\` (Windows) or `~/MyTeam/` (Mac)
   - Navigate to this folder in your terminal

2. **Clone the Repository:**
   ```bash
   # Replace 'your-organization' and 'repository-name' with actual values
   git clone https://github.com/your-organization/team-working-norms.git
   
   # Navigate into the folder
   cd team-working-norms
   ```

3. **Verify It Worked:**
   ```bash
   ls  # (Mac/Linux) or dir (Windows)
   ```
   You should see files like `README.md`, `team-working-agreement.md`, etc.

### Method 2: Using GitHub Desktop

1. **Open GitHub Desktop**
2. **Clone Repository:**
   - Click "Clone a repository from the Internet"
   - Enter the repository URL
   - Choose where to save it on your computer
   - Click "Clone"

### Method 3: Download ZIP (Simple but Limited)

1. **Go to the Repository Website**
2. **Click the "Code" Button**
3. **Select "Download ZIP"**
4. **Extract the ZIP File** to your desired location

*Note: This method doesn't give you Git features like version control.*

---

## 📝 Step 5: Make Your First Change

Let's practice by updating the team working agreement with your information.

### Open the Files
**Recommended Editors:**
- **Visual Studio Code** (free, great for beginners)
- **Notepad++** (Windows)
- **TextEdit** (Mac) - make sure it's in plain text mode
- **Any text editor** - avoid Word or Google Docs

### Make a Simple Change
1. **Open `team-working-agreement.md`**
2. **Find the team members section** (around line 20-30)
3. **Replace placeholder text:**
   ```markdown
   # Before:
   | [Name] | [Role] | [Key responsibilities] | [Email/Slack] |
   
   # After:
   | Sarah Johnson | Scrum Master | Facilitation, coaching | sarah.j@company.com |
   ```

### Save Your Changes
- Press `Ctrl+S` (Windows) or `Cmd+S` (Mac)
- Make sure you save as plain text, not rich text

---

## 💾 Step 6: Save Changes to Git

### Check What Changed
```bash
# See what files you modified
git status

# See exactly what changed
git diff
```

### Save Your Changes (Called "Committing")
```bash
# Add your changes to staging
git add team-working-agreement.md

# Commit with a descriptive message
git commit -m "Add Sarah Johnson to team members list"
```

### Share Your Changes (Called "Pushing")
```bash
# Send your changes to the online repository
git push
```

**If this is your first push, you might need to:**
```bash
git push -u origin main
```

---

## 🔄 Step 7: Working as a Team

### Getting Updates from Your Team
```bash
# Download the latest changes from your teammates
git pull
```

**Run this command regularly**, especially before making changes!

### Creating Your Team's Version

When your team is ready to customize the templates:

```bash
# Create a new branch for your team
git checkout -b team/your-team-name

# Make your changes to the documents
# Then save and push your team's version
git add .
git commit -m "Customize working agreements for [Your Team Name]"
git push -u origin team/your-team-name
```

---

## 🚨 Troubleshooting Common Issues

### "Permission Denied" or Authentication Errors

**Problem:** Git can't verify who you are.

**Solutions:**
1. **Check your credentials:**
   ```bash
   git config --global user.name
   git config --global user.email
   ```

2. **Set up authentication:**
   - **For GitHub:** Set up a Personal Access Token
   - Go to GitHub → Settings → Developer settings → Personal access tokens
   - Generate a new token with "repo" permissions
   - Use this token instead of your password

3. **Use SSH keys** (ask your dev team for help with this)

### "Merge Conflicts"

**Problem:** You and a teammate changed the same part of a file.

**Simple Solution:**
```bash
# Cancel the merge and start over
git merge --abort

# Get the latest changes first
git pull

# Make your changes again
```

**Better Solution:** Ask a developer teammate to help resolve the conflict.

### "Detached HEAD State"

**Problem:** You're in a weird Git state.

**Solution:**
```bash
# Get back to the main branch
git checkout main

# If you made changes you want to keep, ask for help
```

### File Not Showing Changes

**Problem:** You made changes but Git doesn't see them.

**Check:**
1. Did you save the file?
2. Are you in the right folder? (`pwd` or `cd` to check)
3. Did you modify the right file? (`git status` to check)

---

## 🎓 Understanding Git Concepts (Optional Deep Dive)

### Repository (Repo)
Think of this as a **project folder** that tracks all changes over time.

### Commit
A **snapshot** of your files at a specific point in time, like saving your progress in a video game.

### Branch
A **parallel version** of your repository. Like having multiple drafts of a document.

### Clone
Making a **local copy** of an online repository on your computer.

### Pull
**Downloading** the latest changes from the online repository.

### Push
**Uploading** your changes to the online repository.

### Merge
**Combining** changes from different branches or contributors.

---

## 🔗 Next Steps

### Once You're Comfortable
1. **Learn about branching** - safely experiment with changes
2. **Understand pull requests** - formal way to propose changes
3. **Practice with markdown** - formatting language for documentation
4. **Explore your platform** - GitHub/GitLab features beyond basic Git

### Helpful Resources
- **GitHub Guides:** [https://guides.github.com/](https://guides.github.com/)
- **Git Handbook:** [https://guides.github.com/introduction/git-handbook/](https://guides.github.com/introduction/git-handbook/)
- **Interactive Git Tutorial:** [https://learngitbranching.js.org/](https://learngitbranching.js.org/)

### Getting Help
1. **Ask your development team** - they love helping people learn Git
2. **Use GitHub/GitLab web interface** for simple edits
3. **Google error messages** - someone else has had the same problem
4. **Practice in a test repository** first

---

## ✅ Quick Reference

### Essential Commands
```bash
# Get latest changes
git pull

# See what you've changed
git status
git diff

# Save your changes
git add filename.md
git commit -m "Describe what you changed"
git push

# Switch branches
git checkout branch-name

# Create new branch
git checkout -b new-branch-name
```

### When Things Go Wrong
```bash
# Undo uncommitted changes
git checkout -- filename.md

# Get back to main branch
git checkout main

# Get help
git help command-name
```

### Before Making Changes
1. `git pull` - get latest changes
2. Make sure you're on the right branch
3. Make your changes
4. Test that everything looks right
5. Commit and push

---

## 🏆 Congratulations!

You now have the basic skills to:
- ✅ Use Git for team collaboration
- ✅ Access and modify team working agreements
- ✅ Track changes to your team's processes
- ✅ Collaborate safely with your development team

Remember: **Git has a learning curve, but you don't need to learn everything at once.** Start with the basics and gradually learn more advanced features as you need them.

**Most importantly:** Don't be afraid to ask for help! Your development team wants you to succeed and will be happy to help you learn.

---

*This guide was created by developers for their non-developer teammates. Got suggestions for improvement? Create an issue or ask your team!*
