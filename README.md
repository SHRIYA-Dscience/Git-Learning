# Git-Learning
This Git Learning and Practice Repo 

*Author: Shriya Bassan*

---
### Configuring Git

Purpose: Sets your name as the author of Git commits.

Whenever you make a commit, Git records this name in the commit history.

`git config --global user.name "Shriya"`

Purpose: Sets your email address as part of your Git commit identity.

Git records this email with every commit you create.

Important: Prefer using the same email address associated with your GitHub account. You can also use your GitHub-provided private noreply email.

`git config --global user.email "Shriya@gmail.com"`

Purpose: Displays your current Git configuration.

This helps you verify whether your Git identity has been configured correctly.

`git config --list`

---
### Clone & Status
Clone - Cloning the repository on our local machine 

`git clone <source link>`

Status - display the state of code 

`git status`

ls -Force - In PowerShell, ls -Force means list all files and folders, including hidden and system items.

Breakdown
- ls – Lists files and directories in the current location.
- -Force – Also displays hidden files, system files, and other normally hidden items.

` ls `

` ls -Force `

---

**untracked**

new file that git doesn't yet track 

**modified**
changed

**staged**
file is already to be committed

**unmodified**
unchanged

---

## Add & Commit

add - add new or chnaged file in your working diractory to the git stagging area. 

`git add <file name>`

commit - it is the record of chnage 

`git commit -m <Some message>`

---
## Push Command 

push - upload local repo content to remote repo 

`git push orign main`   