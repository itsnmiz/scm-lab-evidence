# Session 1 Reflection

Method: I used the Git command line (Git Bash) for the local Git work.

## Q1. Why is commit history useful when maintaining software?
A commit history records every change with a message, so I can see what changed and when. If a bug appears, I can look through the history to find which commit caused it and go back to it. In my scm-lab-evidence repository, for example, the commit "Add student name to README" shows exactly when my name line was added. This makes maintenance faster because I do not have to guess.

## Q2. What is the difference between Git and GitHub?
Git is the version control tool that runs on my computer and stores the history of my project. GitHub is an online service that hosts Git repositories and adds features like pull requests. My exercise repository (skills-introduction-to-github) was made and used on GitHub in the browser. My scm-lab-evidence repository was first created with Git on my computer, and then I pushed it to GitHub.

## Q3. Why use a branch and pull request instead of changing main directly?
Working on a branch keeps my unfinished changes away from the main branch, so main stays stable. A pull request lets the changes be checked before they are merged. This lowers the risk of breaking the working version or merging mistakes by accident.

## Q4. Which commands changed only my computer and which changed GitHub?
Only my computer: git init, git add, git commit, git switch, git merge, git branch -d, git restore, git status, git diff, git log, and git remote add. git clone and git pull copied or downloaded data from GitHub to my computer. The command that changed GitHub was git push (git push -u origin main and the teammate's git push). In the browser, creating the repositories, branches, commits and pull requests in the exercise also changed GitHub.

## Concept table
| Term | My definition |
|---|---|
| Repository | A project folder together with its full history of changes. |
| Working tree (working directory) | The files I can see and edit in my folder. |
| Staging area (index) | The list of changes I have chosen for the next commit. |
| Commit | A saved snapshot of the project with a message, author and date. |
| Branch | A movable pointer to a line of commits, used for parallel work. |
| Merge | Combining the work of two branches into one. |
| Remote | A copy of the repository on another server, for example origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads and joins new commits; clone makes a first copy of a remote repository. |