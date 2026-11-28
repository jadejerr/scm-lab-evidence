## Session 1: Reflection

**Q1: Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.**

A commit history allows developers to track previous changes made to the software. When a bug appears, developers can review the commit history to identify which changes may have caused the bug. For example, I can compare my previous commits to identify when a problem was introduced.


**Q2: Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.**

Git is a version control tool that tracks changes made to files, while GitHub is an online platform that hosts Git repositories. In the exercise repository, I learned basic Git operations such as creating branches, making commits and pushing changes. The `scm-lab-evidence` repository on GitHub is used to store and share code online.


**Q3: In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?**

Working on a separate branch prevents unfinished changes from directly affecting the main branch. Creating a pull request allows developers to review changes and identify potential bugs or conflicts before merging. This reduces the risk of breaking the existing working code.


**Q4: State which of your commands changed only your computer and which changed GitHub.**

`git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore` and `git remote add` only made changes on my local computer. The `git clone` and `git pull` commands downloaded changes from GitHub to my local computer without changing the remote repository. Only the `git push` command made changes to the repository on GitHub by uploading my local commits.

---



## Concept Table

| Term | Your definition in one sentence |
| --- | --- |
| Repository | A place to store the project's files and its full history of changes |
| Working tree (working directory) | The local project folder containing files that we can view and edit |
| Staging area (index) | A place where changes are selected and prepared for the next commit |
| Commit | A saved snapshot of the project's changes that includes a message, author and date |
| Branch | A movable pointer to a line of commits that allows developers to work separately |
| Merge | The action of combining changes from two branches |
| Remote | A copy of the repository hosted on another server, such as GitHub |
| Push/Pull/Clone | Push uploads local commits to a remote repository, pull downloads and integrates remote changes, and clone creates a local copy of a remote repository |