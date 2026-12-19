# Migration Propozsal: Moving To Distibuted Git Workflow

**Prepared for:** Engneering leadership and developemnt team, NexusFlow AI.\
**Prepared by:**  Aya Esmail, Configuration Management team, NexusFlow AI.\
**Date:** December 18, 2026.

# 1.Introduction 
## The problem 
our new development pod uses a centralized version cotrol system. the team member overwrite or block each
other's work, our releases are oftem late.\
we propose moving to **Git** a distriputed verion with the shared code hosted on **GitHub**


The **Software Development Life Cycle (SDLC)** is the structured process used to plan, design, build, test, release, and maintain software. A consistent Git workflow supports the SDLC by making changes traceable, reviewable, and easier to coordinate.

## Git and GitHub 
**Git** is a version control software tool that runs on your own computer. you usually use it from command line.
Git works entirely offline and without GitHub. It's usually used from the command line, with optional GUI tools.. Maintains complete history and snapshots of the project locally.

**GitHub** is a cloud platform that hosts repositories and manages team collaboration and access control. provide web based UI + integrations along with git command support.
focuses on collaboration workflows like pull requests , issues and code reviews. Provides role-based access control and permissions.

# 2. Why move : Distributed Vs. Centralized
- In a **centralized** system, version control system operates on a client-server model. the central server hosts the master repository, which contains all versions of the code.
 Developers begin by pulling the latest source code version to their local machines to make modifications.
 Once changes are made, they commit these changes to the central repository, where conflicts are resolved, and the updates are merged.
- In **Distributed** systems , Distributed version control systems (DVCS) function similarly to centralized models in most aspects but with a significant difference.
Instead of a single server holding a repository, each developer maintains their own repository on the local machine.
That local repository contains the entire history and all branches.

**Each developer has a full local copy of the repository and its history, so they can branch, commit, and merge without the server. Branches are lightweight pointers to commits, which makes them quick and cheap to create.**

| Topic | Centralized | Distributed (Git) |
|---|---|---|
| Offline work | Saving a version needs the server | You can commit and view history offline |
| Speed | Many actions wait for the network | Most actions run on your computer |
| Server failure | Everyone's work on shared history stops | Local work continues, and clones can restore the code history |
| Parallel work | Branching is often slow or avoided | Branches are quick and cheap |
| Code review | Often happens after code is shared | Pull requests allow review before merging |

### what this means for our team:
- **Fewer collisions:** each person works on their own branch.
-  **Safer releases:** unfinished work stays away form the stable version.
-   **Less risk:** the code history does not exist in only one place.

  Git does not remove all conflicts. If two people change the same lines, someone still has to choose the correct result. 
  Clones also do not back up GitHub features such as issues and pull request discussions.

# 3. Git Lifecycle:

A change moves through three places.

**1- The working** directory is the folder on your computer where you actually create and edit files. 
It's your active workspace where all the real work happens.
When you open a file in your code editor and make changes, you're working in the working directory.

Any file you create, modify, or delete in your project folder is in the working directory until you tell Git to do something with it.

**2- Staging area** (also called the index) is like a loading dock between your workspace and the permanent storage. 
It's where you prepare and organize changes before committing them. Think of it as a draft of your next commit.
This area lets you choose exactly which changes you want to include in your next snapshot. You might have modified five files, but only want to commit three of them. The staging area makes this possible.

Files in the staging area are ready to be committed but haven't been saved permanently yet. You can add or remove files from this area as many times as you need before making the final commit.

**3- The commit** is where Git permanently stores snapshots of your project. Once you commit changes, they become part of your project's history. This is the database that lives in the hidden .git folder.

Every commit creates a permanent record that includes who made the changes, when they were made, and what was changed. These records are stored efficiently and can be retrieved anytime.

The repository is your project's complete version history. It's what makes Git so powerful for tracking changes and collaborating with others.


```
Working copy  --- git add --->  Staging area  --- git commit --->  Commit (local repository)
```
1. **Edit** a file. The change exists only in your working copy.
2. **Stage** it with `git add login.cs`. You are saying "include this in my next snapshot".
3. **Commit** it with `git commit -m "Add login validation"`.


Useful moves:
 
- `git status` shows which changes are staged and which are not.
- `git restore --staged login.cs` removes a file from the staging area and keeps your edits.
- If you edit a file again after staging it, run `git add` again to include the newer edit.
 
 
## What is a Commit ID?
 
Every commit gets a unique code called a **Commit ID** (or hash), for example `a1b9f3c`. It works like a receipt number: you can use it to find or refer to that exact snapshot.
 
A commit is saved **only on your computer** until you push it.
 
# 4. Branching Strategy: 
 
![Branching strategy](branching_strategy_diagram.png)
 
We keep two long-lived, active branches:
 
- **`main`:** stable, released code.
- **`develop`:** where finished features are combined and tested before release.
 
Each task is done on a short-lived **feature branch**, which is deleted after it is merged.
 
1. Create a feature branch from `develop`.
2. Commit and push your work.
3. Open a pull request into `develop` and get it reviewed.
4. When `develop` is tested and ready, open a pull request from `develop` into `main`.
5. Tag the release on `main` with a version number, such as `v1.0`.
 
Nobody commits directly to `main`.
 
# 5. Daily Command Cheat Sheet
 
## One-time setup
 
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    git clone <repository-url>
    cd <repository-folder>
 
## Start a new task
 
    git switch develop
    git pull --rebase
    git switch -c feature/login
    git push -u origin feature/login
 
The last command creates the branch on GitHub and links your local branch to it.
 
## Every day
 
**1. Retrieve updates:** `git pull --rebase`
 
Downloads new commits from the matching branch on GitHub, then replays your unpushed commits on top of them. This keeps history in a straight, readable line. Commit your work before running it.
 
**2. Save changes:** `git commit`
 
    git status
    git add login.cs
    git commit -m "Add login validation"
 
`git commit` saves the staged changes as a snapshot on your computer. The `-m` option adds a short message explaining the change.
 
**3. Share changes:** `git push`
 
    git pull --rebase
    git push
 
`git push` uploads your commits to GitHub so teammates can see them. Pulling first reduces the chance that GitHub rejects the push.
 
## Getting the latest `develop` into your feature branch
 
    git fetch
    git merge origin/develop
    git push
 
## If there is a conflict
 
Git stops and names the affected files. Open them, choose the correct content and remove the `<<<<<<<`, `=======` and `>>>>>>>` markers. Then:
 
- **During `git pull --rebase`:** run `git add <file>`, then `git rebase --continue`. To cancel, run `git rebase --abort`.
- **During `git merge`:** run `git add <file>`, then `git commit`. To cancel, run `git merge --abort`. 

We use merge here instead of rebase because your feature branch has usually been pushed already. Rebasing rewrites commits, which would require a force-push and could overwrite teammates' work. Merging keeps existing commits unchanged, so a normal git push is safe.
If you are unsure, stop and ask a teammate.
 
# 6. Proposed Migration Steps
 
1. **Train** the pod on this document using a practice repository.
2. **Prepare** the GitHub repository, permissions and branch protection rules.
3. **Import** the existing code, keeping its history where a suitable conversion tool exists.
4. **Pilot** with one small feature.
5. **Switch over** on an agreed date and make the old system read-only. 
