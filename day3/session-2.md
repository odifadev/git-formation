# Day 2 - Session 3: Advanced Git Fundamentals and History Management

This session builds on everything covered in the previous lessons. We’ll focus on mastering the history of your Git repository, cleaning up commits, exploring the commit tree, managing tags, working with reflogs, and recovering from mistakes. By the end of this session, you’ll have a confident grasp of how Git truly tracks your project’s evolution.

---

## Objectives

By completing this session, you will learn to:

1. Explore and understand the commit history in depth.
2. Rewrite history using interactive rebase.
3. Recover lost commits using `git reflog`.
4. Work effectively with tags and releases.
5. Clean and organize your repository for long-term maintenance.
6. Apply advanced comparison and log filtering techniques.

---

## Step 1: Exploring the Commit History

The commit history tells the story of your project’s evolution. Let’s start with some examples.

List all commits:

```bash
git log
```

This shows every commit with author, date, and message. You can also format this for better readability:

```bash
git log --oneline --graph --decorate --all
```

Example output:

```
* e73a122 (HEAD -> main, origin/main) Merge branch 'feature-bulk-update'
* 7d2b440 Add users batch 2
* 98ac99e Add users batch 1
* 5a9e223 Initialize data.json
```

To see who changed what in a specific file:

```bash
git blame data.json
```

To compare commits:

```bash
git diff 98ac99e 7d2b440
```

This shows the line-by-line difference between two versions of `data.json`.

---

## Step 2: Filtering and Searching History

Sometimes you only want to see commits by a specific author or keyword.

Commits by a particular author:

```bash
git log --author="John Doe" --oneline
```

Commits mentioning a keyword:

```bash
git log --grep="data.json"
```

To find when a specific line changed in a file:

```bash
git log -L :5,10:data.json
```

This tracks changes made between lines 5–10 of `data.json`.

---

## Step 3: Cleaning Up Commits with Interactive Rebase

Let’s say you made several small commits that should be one logical change. You can combine them with **interactive rebase**.

View recent commits:

```bash
git log --oneline -5
```

Run interactive rebase:

```bash
git rebase -i HEAD~3
```

You’ll see something like:

```
pick 7d2b440 Add users batch 2
pick 98ac99e Add users batch 1
pick 5a9e223 Fix typo in JSON
```

To merge the last two commits into the first, change the file to:

```
pick 7d2b440 Add users batch 2
squash 98ac99e Add users batch 1
squash 5a9e223 Fix typo in JSON
```

Save and close the editor. Git will combine them into one commit. Update the message and finalize:

```bash
git push origin main --force-with-lease
```

> **Note:** Only rewrite history on branches you exclusively control.

---

## Step 4: Using Git Reflog to Recover Lost Work

`git reflog` is your safety net. It logs every action you perform locally, even resets or rebases.

View the reflog:

```bash
git reflog
```

Example output:

```
e73a122 HEAD@{0}: commit: Merge branch 'feature-bulk-update'
7d2b440 HEAD@{1}: rebase -i (finish): returning to refs/heads/main
5a9e223 HEAD@{2}: commit: Fix typo in JSON
```

If you accidentally reset or deleted a commit, you can restore it:

```bash
git checkout -b recovery HEAD@{2}
```

This creates a new branch from the lost commit so you can inspect and recover work.

---

## Step 5: Tagging and Versioning

Tags mark specific points in your project’s history, often for releases.

Create a lightweight tag:

```bash
git tag v1.0
```

Create an annotated tag with a message:

```bash
git tag -a v1.1 -m "Stable release with updated data.json"
```

List all tags:

```bash
git tag
```

Push all tags to GitLab:

```bash
git push origin --tags
```

To view details of a tag:

```bash
git show v1.1
```

---

## Step 6: Undoing Changes Safely

Sometimes you make a commit too early or modify the wrong file. Let’s learn recovery strategies.

Undo the last commit but keep your changes staged:

```bash
git reset --soft HEAD~1
```

Undo the last commit and unstage changes:

```bash
git reset --mixed HEAD~1
```

Discard local changes completely (use carefully):

```bash
git reset --hard HEAD~1
```

To restore a deleted file from history:

```bash
git checkout HEAD~1 -- data.json
```

---

## Step 7: Comparing Branches and Tags

To see what changed between branches:

```bash
git diff main feature-bulk-update
```

To compare two tags:

```bash
git diff v1.0 v1.1
```

Generate a patch from the difference:

```bash
git diff v1.0 v1.1 > update.patch
```

Apply the patch elsewhere:

```bash
git apply update.patch
```

---

## Step 8: Cleaning Up Your Repository

Remove untracked files (preview first):

```bash
git clean -n
```

Actually remove them:

```bash
git clean -f
```

Remove merged local branches:

```bash
git branch --merged | grep -v "main" | xargs git branch -d
```

---

## Step 9: Creating a Release Workflow

Now that you can tag and organize commits, let’s simulate a release:

1. Ensure your `main` branch is clean:

   ```bash
   git status
   ```
2. Create a new version tag:

   ```bash
   git tag -a v2.0 -m "Major update with improved JSON data"
   ```
3. Push the tag:

   ```bash
   git push origin v2.0
   ```
4. In GitLab, go to **Repository → Tags → Create Release**.
5. Add release notes describing changes between `v1.1` and `v2.0`.

---

## Step 10: Practical Exercises

1. Create 3 dummy commits modifying `data.json`.
2. Use `git log` and `git diff` to explore differences.
3. Combine two commits using `git rebase -i`.
4. Create and push a tag named `practice-v1`.
5. Intentionally reset a commit, then restore it using `git reflog`.
6. Generate a patch between two tags and apply it in a new branch.

---

## Step 11: Summary

You have now reached a strong intermediate level in Git. You can:

* Explore, search, and filter project history efficiently.
* Rewrite and organize commits using rebase.
* Use `reflog` for powerful recovery.
* Manage tags and releases with confidence.
* Compare and clean up branches and commits.

In the next day’s sessions, we’ll continue with **real-world project organization**, best practices for large teams, and preparing for collaborative GitLab workflows.
