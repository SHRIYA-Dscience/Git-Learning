# Git-Learning

A beginner-friendly repository for learning and practising Git and GitHub commands.

**Author:** Shriya Bassan

---

## 1. Configuring Git

Git configuration is used to set your identity, which is recorded whenever you create a commit.

### Set Git Username

Sets your name as the author of Git commits.

```bash
git config --global user.name "Shriya"
```

### Set Git Email

Sets your email address as part of your Git commit identity.

```bash
git config --global user.email "Shriya@gmail.com"
```

**Important:** Prefer using the email associated with your GitHub account.

### Check Git Configuration

Displays your current Git configuration.

```bash
git config --list
```

---

## 2. Clone and Status

### Git Clone

Cloning means downloading a remote repository from GitHub to your local machine.

```bash
git clone <repository-url>
```

### Git Status

Displays the current state of files in your working directory.

```bash
git status
```

### List Files

In PowerShell:

```powershell
ls
```

Displays files and folders in the current directory.

```powershell
ls -Force
```

Displays all files and folders, including hidden and system items.

---

## 3. Git File Status

Git uses different states to track files.

| Status | Meaning |
|---|---|
| Untracked | New file that Git does not track yet. |
| Modified | Existing file has been changed. |
| Staged | File is added to the staging area and ready to commit. |
| Unmodified | File has not changed since the last commit. |

---

## 4. Add and Commit

### Git Add

Adds new or modified files from the working directory to the staging area.

Add a specific file:

```bash
git add <file-name>
```

Add all changes:

```bash
git add .
```

### Git Commit

A commit records the staged changes in the local repository.

```bash
git commit -m "Your commit message"
```

Example:

```bash
git commit -m "Add Git configuration notes"
```

---

## 5. Git Push Command

Push uploads committed changes from your local repository to a remote repository such as GitHub.

```bash
git push origin main
```

To push for the first time and set the upstream branch:

```bash
git push -u origin main
```

**Note:** `origin` is the default conventional name for a remote repository.

---

## 6. Git Init Command

Initializes a new Git repository in the current directory.

```bash
git init
```

This creates a hidden `.git` directory that stores Git repository information.

---

## 7. Connecting Local Repository to GitHub

### Add Remote Repository

Connects your local repository to a GitHub repository.

```bash
git remote add origin <repository-url>
```

Example:

```bash
git remote add origin https://github.com/username/Git-Learning.git
```

### Verify Remote Repository

Displays configured remote repository URLs.

```bash
git remote -v
```

### Change Remote URL

Updates the URL of an existing remote.

```bash
git remote set-url origin <repository-url>
```

---

## 8. Git Branch Commands

### Check Current Branch

```bash
git branch
```

Displays the available local branches. The current branch is marked with `*`.

### Rename Branch

```bash
git branch -M main
```

Renames the current branch to `main`.

---

## 9. Basic Git Workflow

The following commands represent a typical workflow when working with Git and GitHub.

```bash
# Initialize repository
git init

# Check repository status
git status

# Add files to staging area
git add .

# Commit changes
git commit -m "Initial commit"

# Connect to GitHub
git remote add origin <repository-url>

# Rename branch
git branch -M main

# Push code to GitHub
git push -u origin main
```

---

## 10. Quick Git Commands Reference

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git clone <URL>` | Clone a repository |
| `git status` | Check file status |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save changes in a commit |
| `git push origin main` | Push changes to GitHub |
| `git pull` | Fetch and integrate remote changes |
| `git branch` | List local branches |
| `git branch -M main` | Rename current branch |
| `git remote -v` | View remote URLs |
| `git log` | View commit history |
| `git config --list` | View Git configuration |

---

## Learning Goals

- Understand Git fundamentals.
- Learn repository management.
- Practise Git commands.
- Understand branching and merging.
- Learn how to connect local repositories with GitHub.
- Maintain projects using version control.

---

**Happy Learning!**

*Maintained by Shriya Bassan*
