# Day 2 - Session 1: Deep Dive into Git and GitLab Basics on Windows

This extended session builds upon Day 1, focusing on mastering the **fundamentals of Git and GitLab** through deeper practice and more real-world examples. You’ll learn how to work confidently with branches, commits, tags, and logs while understanding what’s happening behind the scenes. We’ll use simple text and JSON files to make everything clear and practical.

---

## Objectives

By the end of this session, you will be able to:

1. Confidently perform local and remote Git operations.
2. Understand Git’s internal workflow (working directory, staging area, commit history).
3. Revert, reset, and undo mistakes safely.
4. Compare commits and understand diffs.
5. Use tags, logs, and aliases for productivity.
6. Keep local and remote branches organized.

---

## Step 1: Understanding the Git Workflow

Let’s quickly revisit how Git tracks your changes:

```
Working Directory → Staging Area → Local Repository → Remote Repository
```

| Area              | Description                                   |
| ----------------- | --------------------------------------------- |
| Working Directory | Where you modify files.                       |
| Staging Area      | Files marked for the next commit (`git add`). |
| Local Repository  | Stores your commit history on your computer.  |
| Remote Repository | The GitLab server version of your project.    |

---

## Step 2: Checking Your Current Repository State

Open **Git Bash** and navigate to your project folder:

```bash
cd ~/Documents/gitlab-basics-lab
```

Run the following to check the branch and recent activity:

```bash
git status
git branch
git log --oneline -5
```

Example output:

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

* a32f5b1 Update README file
* 219c6e4 Add data.json with sample records
```

---

## Step 3: Adding and Committing Changes — Detailed Example

Let’s modify your JSON data file and practice staging multiple changes.

### Edit the file:

```bash
echo "  {\"id\": 6, \"name\": \"Eve\"}" >> data.json
echo "  {\"id\": 7, \"name\": \"Frank\"}" >> data.json
```

Check which files have changed:

```bash
git status
```

You’ll see:

```
modified: data.json
```

### View the exact difference:

```bash
git diff data.json
```

You’ll see the added lines highlighted with a `+` sign.

### Stage your changes selectively:

```bash
git add data.json
```

### Confirm what’s staged:

```bash
git diff --staged
```

Then commit your work:

```bash
git commit -m "Add two new user entries: Eve and Frank"
```

Finally, push your work to GitLab:

```bash
git push origin main
```

Now visit your **GitLab repository → Repository → Commits** to view your commit and inspect changes visually.

---

## Step 4: Undoing and Reverting — Common Mistakes and Fixes

### Scenario 1: You made a wrong edit before adding

If you edited the wrong file and haven’t staged yet:

```bash
git restore data.json
```

This resets the file to its last committed version.

### Scenario 2: You added but didn’t commit

If you added a file by mistake:

```bash
git restore --staged data.json
```

### Scenario 3: You already committed

If you committed something wrong:

```bash
git revert HEAD
```

This creates a new commit that undoes the last one safely.

If you need to undo multiple commits (for local cleanup):

```bash
git reset --soft HEAD~2
```

> **Warning:** Avoid `--hard` unless you’re sure, as it discards uncommitted work permanently.

---

## Step 5: Comparing Commits in Depth

Let’s see what changed between commits.

List recent commits:

```bash
git log --oneline
```

Example output:

```
49d3b91 Add two new user entries: Eve and Frank
19e7a52 Add data.json initial file
9a1b3a0 Update README
```

Compare two commits:

```bash
git diff 19e7a52 49d3b91
```

Git shows a line-by-line difference of all modified files between those commits.

To focus on one file:

```bash
git diff 19e7a52 49d3b91 -- data.json
```

You can even compare remote and local branches:

```bash
git diff origin/main main
```

---

## Step 6: Exploring Git History and Metadata

Git provides several powerful log options.

### Standard log:

```bash
git log
```

### One-line concise log:

```bash
git log --oneline
```

### Graphical log:

```bash
git log --oneline --decorate --graph --all
```

Example output:

```
* a32f5b1 (HEAD -> main, origin/main) Add new entries Eve and Frank
* 19e7a52 Add data.json file
* 9a1b3a0 Initial commit
```

### Show changes from a specific commit:

```bash
git show 19e7a52
```

### Find commits by author:

```bash
git log --author="John Doe"
```

---

## Step 7: Working with Tags (in Depth)

Tags help you mark versions or checkpoints.

Create a lightweight tag:

```bash
git tag v1.0
```

Create an annotated tag with a message:

```bash
git tag -a v1.1 -m "Version 1.1 includes new user data"
```

List all tags:

```bash
git tag
```

Show tag details:

```bash
git show v1.1
```

Push all tags to GitLab:

```bash
git push origin --tags
```

Visit **Repository → Tags** on GitLab to see them.

---

## Step 8: Removing Files and Managing .gitignore

Create a file you don’t want to track:

```bash
echo "temporary data" > temp.txt
```

Add and commit it by accident:

```bash
git add temp.txt
git commit -m "Add temp file"
```

To remove it from Git but keep it locally:

```bash
git rm --cached temp.txt
```

Commit the change:

```bash
git commit -m "Stop tracking temp.txt"
```

To prevent tracking similar files in future:

```bash
echo "*.txt" > .gitignore
```

Stage and commit `.gitignore`:

```bash
git add .gitignore
git commit -m "Add .gitignore to exclude text files"
```

Push updates:

```bash
git push origin main
```

---

## Step 9: Branch Cleanup and Syncing

List all branches:

```bash
git branch -a
```

Delete a local branch safely:

```bash
git branch -d feature-json-cleanup
```

Force delete if not merged:

```bash
git branch -D old-experiment
```

Remove stale remote references:

```bash
git fetch --prune
```

Ensure your main branch is up to date:

```bash
git pull origin main
```

---

## Step 10: Using Aliases to Save Time

You can create custom Git shortcuts for long commands.

Example:

```bash
git config --global alias.lg "log --oneline --decorate --graph --all"
git config --global alias.st status
git config --global alias.co checkout
```

Now you can type:

```bash
git lg
git st
git co main
```

---

## Step 11: Practical Exercise — Versioning JSON Files

Create a new branch for experimentation:

```bash
git checkout -b json-restructure
```

Modify `data.json` with the following example:

```bash
echo "  {\"id\": 8, \"name\": \"Grace\", \"role\": \"Developer\"}" >> data.json
```

Commit your changes:

```bash
git add data.json
git commit -m "Add role field for user Grace"
```

Push your branch to GitLab:

```bash
git push -u origin json-restructure
```

Create a **Merge Request** in GitLab to merge this branch into `main`. Review the diff in GitLab’s web UI.

Once merged, pull the updated main branch:

```bash
git checkout main
git pull origin main
```

---

## Step 12: Advanced Comparison and History Analysis

Find commits affecting a specific file:

```bash
git log -- data.json
```

See what changed in each commit:

```bash
git log -p -- data.json
```

Find when a specific line was added or modified:

```bash
git blame data.json
```

Example output:

```
219c6e4 (John Doe 2025-10-18 14:22:03 +0530)   {"id": 5, "name": "David"}
49d3b91 (Jane Smith 2025-10-19 09:10:45 +0530) {"id": 6, "name": "Eve"}
```

This helps trace contributions and debugging changes.

---

## Step 13: Practice Scenarios

1. Create a new branch called `feature-tagging`.
2. Add a new JSON record and commit it.
3. Tag the commit as `v2.0`.
4. Push the branch and tags.
5. Delete the branch locally after merging.
6. View all commit differences using `git lg`.

---

## Step 14: Troubleshooting Common Git Issues

| Problem                          | Cause                             | Fix                                                                        |
| -------------------------------- | --------------------------------- | -------------------------------------------------------------------------- |
| Push rejected (non-fast-forward) | Remote has newer commits          | Run `git pull --rebase origin main` before pushing.                        |
| Merge conflicts                  | Same file edited in two branches  | Use `git status`, edit the file manually, then `git add` and `git commit`. |
| Accidentally deleted a file      | Deleted locally before committing | Run `git restore <filename>` to recover.                                   |
| Wrong commit message             | Typo or unclear                   | Run `git commit --amend` before pushing.                                   |

---

## Step 15: Summary

You’ve now strengthened your Git and GitLab foundation by exploring:

* Staging, committing, and reverting in detail.
* Comparing commits and analyzing history.
* Tagging important points in your repository.
* Managing ignored files and cleaning branches.
* Tracking and attributing changes through `git log` and `git blame`.

In the next session, you’ll extend this knowledge into **collaborative workflows** — understanding forks, merge requests, and team-based GitLab operations with multiple contributors.
