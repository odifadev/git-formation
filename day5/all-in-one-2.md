````markdown
# Git & GitLab Comprehensive Reference Guide

A single go-to document for mastering Git and GitLab — covering concepts, commands, workflows, and practical tips for daily professional use.

---

## 1. Understanding Git

Git is a **distributed version control system** that records changes to files over time.  
It allows multiple people to collaborate, track changes, and manage versions of source code efficiently.

---

## 2. Git Architecture Overview

| Component | Description |
|------------|--------------|
| **Working Directory** | The local folder where you make changes. |
| **Staging Area (Index)** | Holds changes that will be included in the next commit. |
| **Repository (.git)** | Stores all commits, branches, and metadata. |
| **Remote** | The version of your repository hosted on GitLab or another server. |

---

## 3. Git Core Concepts

| Concept | Explanation |
|----------|--------------|
| **Commit** | A snapshot of your project’s state. |
| **Branch** | A separate line of development. |
| **Merge** | Combines changes from one branch into another. |
| **Checkout** | Switch between branches or commits. |
| **Clone** | Copy an existing remote repository. |
| **Pull** | Fetch and merge changes from a remote repository. |
| **Push** | Upload local commits to a remote repository. |
| **Rebase** | Reapply commits on top of another base commit. |
| **Stash** | Temporarily store uncommitted changes. |
| **Tag** | Mark specific commits, often used for releases. |

---

## 4. Essential Daily Commands

| Task | Command | Description |
|------|----------|-------------|
| Initialize repo | `git init` | Create a new Git repository. |
| Clone repo | `git clone <url>` | Copy a remote repository. |
| Check status | `git status` | See modified, staged, and untracked files. |
| Stage changes | `git add <file>` | Add file(s) to the staging area. |
| Commit changes | `git commit -m "message"` | Record staged changes. |
| View history | `git log --oneline --graph --decorate --all` | Visual commit history. |
| Check differences | `git diff` | Show changes not yet staged. |
| Show staged changes | `git diff --staged` | Compare staged files with last commit. |
| Push changes | `git push origin <branch>` | Upload commits to remote. |
| Pull changes | `git pull` | Fetch + merge from remote. |
| Fetch only | `git fetch` | Download remote branches without merging. |
| Create branch | `git branch <branch>` | Create a new branch. |
| Switch branch | `git checkout <branch>` | Move to another branch. |
| Rename branch | `git branch -m <new_name>` | Rename current branch. |
| Delete branch | `git branch -d <branch>` | Delete local branch. |

---

## 5. Branching and Merging

### Create and Switch Branch
```bash
git checkout -b feature/add-login
````

### Merge Branch into Main

```bash
git checkout main
git merge feature/add-login
```

### Delete After Merge

```bash
git branch -d feature/add-login
```

### Rebase Instead of Merge

```bash
git checkout feature/add-login
git rebase main
```

---

## 6. Working with Remotes

| Task                | Command                       |
| ------------------- | ----------------------------- |
| Add remote          | `git remote add origin <url>` |
| View remotes        | `git remote -v`               |
| Fetch all branches  | `git fetch --all`             |
| Set upstream branch | `git push -u origin <branch>` |
| Remove remote       | `git remote remove origin`    |

---

## 7. Undoing and Resetting

| Use Case                           | Command                       | Notes                                         |
| ---------------------------------- | ----------------------------- | --------------------------------------------- |
| Undo last commit (keep changes)    | `git reset --soft HEAD~1`     | Moves HEAD back, keeps staged files.          |
| Undo last commit (unstage files)   | `git reset --mixed HEAD~1`    | Keeps files in working directory.             |
| Undo last commit (discard changes) | `git reset --hard HEAD~1`     | Permanently deletes changes.                  |
| Revert a commit                    | `git revert <commit>`         | Creates a new commit that undoes the old one. |
| Restore a deleted file             | `git checkout HEAD -- <file>` | Recover file from last commit.                |
| View all HEAD movements            | `git reflog`                  | Useful for recovery after reset.              |

---

## 8. Stashing

Temporarily save work without committing.

```bash
git stash save "WIP: feature/login"
git stash list
git stash apply stash@{0}
git stash drop stash@{0}
git stash pop
```

---

## 9. Tags and Releases

| Task                 | Command                                        |
| -------------------- | ---------------------------------------------- |
| Create annotated tag | `git tag -a v1.0.0 -m "Version 1.0.0 release"` |
| Push tag to remote   | `git push origin v1.0.0`                       |
| List tags            | `git tag --list`                               |
| Delete tag           | `git tag -d v1.0.0`                            |
| Delete remote tag    | `git push origin :refs/tags/v1.0.0`            |

---

## 10. GitLab Feature Branch Workflow

### Standard Flow

1. Start from a GitLab **Issue**.
2. Create a branch linked to that issue:

   ```bash
   git checkout -b feature/issue-45-add-login
   ```
3. Make commits:

   ```bash
   git add .
   git commit -m "feat(login): add login JSON handler"
   git push origin feature/issue-45-add-login
   ```
4. Open **Merge Request** (MR) in GitLab → target `main`.
5. Peer reviews, approvals, and merge handled via GitLab UI.
6. GitLab auto-closes linked issue when MR is merged.

---

## 11. Handling Merge Conflicts

### To Create a Conflict

1. Two users edit the same line in `config/settings.json` on different branches.
2. Both commit and push their branches.
3. Merging one into main → success.
4. Merging the second branch → triggers conflict.

### To Resolve

```bash
git pull origin main
# Edit conflicted files manually
git add <file>
git commit -m "fix: resolve merge conflict in settings.json"
git push
```

---

## 12. Commit Message Convention (Conventional Commits)

| Type        | Meaning              | Example                               |
| ----------- | -------------------- | ------------------------------------- |
| `feat:`     | New feature          | `feat(login): add login endpoint`     |
| `fix:`      | Bug fix              | `fix(api): handle timeout issue`      |
| `docs:`     | Documentation change | `docs(readme): update setup section`  |
| `style:`    | Code style change    | `style(css): format login form`       |
| `refactor:` | Code restructuring   | `refactor(utils): simplify parser`    |
| `test:`     | Add or update tests  | `test(api): add login endpoint tests` |
| `chore:`    | Maintenance tasks    | `chore(deps): update dependencies`    |

---

## 13. Branch Naming Convention

| Category      | Format                                   | Example                   |
| ------------- | ---------------------------------------- | ------------------------- |
| Feature       | `feature/<issue-id>-<short-description>` | `feature/45-user-login`   |
| Bug Fix       | `bugfix/<issue-id>-<short-description>`  | `bugfix/62-timeout-error` |
| Hotfix        | `hotfix/<version>-<description>`         | `hotfix/v1.2.1-config`    |
| Release       | `release/<version>`                      | `release/v1.3.0`          |
| Documentation | `docs/<topic>`                           | `docs/setup-guide`        |

---

## 14. Viewing History and Logs

| Task                  | Command                                      |
| --------------------- | -------------------------------------------- |
| Short log             | `git log --oneline`                          |
| Visual graph          | `git log --graph --decorate --oneline --all` |
| Show commit details   | `git show <commit>`                          |
| File history          | `git log <file>`                             |
| Author stats          | `git shortlog -sn`                           |
| Who changed each line | `git blame <file>`                           |

---

## 15. Useful Configurations

| Setting                 | Command                                            |
| ----------------------- | -------------------------------------------------- |
| Set username            | `git config --global user.name "Your Name"`        |
| Set email               | `git config --global user.email "you@example.com"` |
| Show config             | `git config --list`                                |
| Set default branch name | `git config --global init.defaultBranch main`      |
| Enable colored output   | `git config --global color.ui auto`                |

---

## 16. VS Code Integration

1. Install **Git Extension** (built-in in VS Code).
2. Use the **Source Control** panel:

   * Stage files with the `+` icon.
   * Write commit messages in the top box.
   * Push/Pull using the Sync icon.
3. Manage branches via the **bottom-left status bar**.
4. Use **Git Graph** extension for visual history.

---

## 17. Common Git Terminology (Quick Reference)

| Term               | Meaning                                              |
| ------------------ | ---------------------------------------------------- |
| HEAD               | Current branch reference pointer.                    |
| Origin             | Default remote name.                                 |
| Detached HEAD      | When HEAD points directly to a commit, not a branch. |
| Upstream           | The branch your local branch tracks.                 |
| Fast-forward merge | A merge with no divergence between branches.         |
| Reflog             | History of HEAD and branch movements.                |
| Staged             | Files added to index, ready to commit.               |
| Untracked          | Files not yet added to Git.                          |
| Clean working tree | No uncommitted changes.                              |

---

## 18. Troubleshooting Commands

| Scenario                | Command                                             |
| ----------------------- | --------------------------------------------------- |
| See remote connection   | `git remote -v`                                     |
| Verify authentication   | `ssh -T git@gitlab.com`                             |
| Fix detached HEAD       | `git checkout -b new-branch`                        |
| Recover deleted branch  | `git reflog` → `git checkout -b recovered <commit>` |
| Discard local changes   | `git restore .`                                     |
| Compare local vs remote | `git diff origin/main`                              |

---

## 19. Quick GitLab CI Example — Validate Commit and Branch Naming

```yaml
stages:
  - validate

validate_naming:
  stage: validate
  script:
    - echo "Checking commit messages..."
    - if git log -1 --pretty=%s | grep -Eq '^(feat|fix|docs|style|refactor|test|chore)\(.+\): .+'; then
        echo "Commit message is valid.";
      else
        echo "Invalid commit message format!"; exit 1;
      fi
    - echo "Checking branch name..."
    - if [[ "$CI_COMMIT_REF_NAME" =~ ^(feature|bugfix|hotfix|release|docs)\/[a-z0-9._-]+$ ]]; then
        echo "Branch name is valid.";
      else
        echo "Invalid branch name format!"; exit 1;
      fi
```

---

## 20. Git Survival Summary

| Category         | Command                                      | Description                     |
| ---------------- | -------------------------------------------- | ------------------------------- |
| Start Project    | `git init` / `git clone`                     | Initialize or clone repository. |
| Save Work        | `git add . && git commit -m ""`              | Stage and commit changes.       |
| Share Work       | `git push origin <branch>`                   | Push commits to remote.         |
| Get Updates      | `git pull`                                   | Fetch and merge latest changes. |
| Work Safely      | `git stash`, `git revert`, `git reset`       | Manage and recover work.        |
| Collaborate      | `git fetch --all`, `git merge`, `git rebase` | Coordinate with teammates.      |
| Mark Release     | `git tag -a vX.Y.Z -m ""`                    | Create a version tag.           |
| Trace History    | `git log`, `git reflog`, `git blame`         | Explore commit history.         |
| Manage Conflicts | Edit → `git add` → `git commit`              | Resolve merge issues.           |

---

## 21. Best Practices

* Commit small, frequent, and meaningful changes.
* Always pull before pushing.
* Use feature branches for every change.
* Never commit directly to `main`.
* Use descriptive branch and commit names.
* Always review and merge via Merge Requests.
* Tag releases consistently (e.g., `v1.0.0`).
* Protect main branches in GitLab settings.
* Regularly prune stale branches:

  ```bash
  git fetch --prune
  ```

---

## 22. Git Mindset Summary

> “Commit often, push regularly, branch purposefully, review collaboratively, and release confidently.”

A great Git user doesn’t just know the commands — they understand **why** and **when** to use them.

```
```
