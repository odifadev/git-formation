# Day 2 - Session 2: Mastering Collaboration and Remote Workflows in GitLab on Windows

This session continues to build on the strong foundation you’ve developed with Git and GitLab. You’ll learn how to collaborate effectively, manage remotes, work with multiple branches, handle merge conflicts, and maintain a clean and synchronized project history. All examples are designed for Windows users using **Git Bash** and a GitLab-hosted repository.

---

## Objectives

By the end of this session, you will be able to:

1. Work with multiple remotes and understand origin vs upstream.
2. Collaborate using branches and merge requests.
3. Resolve merge conflicts safely and effectively.
4. Understand the difference between `merge`, `rebase`, and `fetch`.
5. Use `git stash` to save and restore unfinished work.
6. Manage pull requests, forks, and team collaboration through GitLab.

---

## Step 1: Understanding Remote Repositories

A **remote** is simply a connection to another copy of your repository, usually hosted on GitLab.

List your remotes:

```bash
git remote -v
```

You should see something like:

```
origin  git@gitlab.com:yourusername/gitlab-basics-lab.git (fetch)
origin  git@gitlab.com:yourusername/gitlab-basics-lab.git (push)
```

If you ever fork a repository, you’ll have two remotes:

* **origin** — your fork (your copy of the repo).
* **upstream** — the original repository you forked from.

Add a new remote (example for a forked project):

```bash
git remote add upstream git@gitlab.com:originaluser/project.git
```

Fetch all branches from the new remote:

```bash
git fetch upstream
```

You can now merge or rebase updates from the original source into your copy.

---

## Step 2: Creating and Managing Feature Branches

Branching allows you to isolate work on specific features or experiments.

Create a new branch:

```bash
git checkout -b feature-user-enhancements
```

Make some changes to `data.json`:

```bash
echo "  {\"id\": 9, \"name\": \"Hannah\", \"role\": \"Designer\"}" >> data.json
```

Stage and commit:

```bash
git add data.json
git commit -m "Add new user Hannah with role Designer"
```

Push to GitLab:

```bash
git push -u origin feature-user-enhancements
```

Visit your GitLab project and click **Create Merge Request** to start integrating your new branch.

---

## Step 3: Fetching, Merging, and Rebasing

### Fetch

Fetch updates from your remote repository without merging:

```bash
git fetch origin
```

This retrieves all branches and commits from GitLab but doesn’t change your working directory.

### Merge

If new commits were added to `main` while you worked on your branch, merge them:

```bash
git checkout feature-user-enhancements
git merge origin/main
```

If there are no conflicts, Git will automatically integrate them.

### Rebase

Rebasing replays your commits on top of the updated main branch, creating a cleaner history:

```bash
git rebase origin/main
```

If conflicts appear, Git will pause and ask you to resolve them manually.

---

## Step 4: Resolving Merge Conflicts — Hands-On

Create a controlled conflict example.

### Step 4.1: In `main`

Edit your JSON file and add:

```bash
echo "  {\"id\": 10, \"name\": \"Ivan\", \"role\": \"Tester\"}" >> data.json
git add data.json
git commit -m "Add user Ivan to data.json"
git push origin main
```

### Step 4.2: In your feature branch

Switch back and modify the same section differently:

```bash
git checkout feature-user-enhancements
echo "  {\"id\": 10, \"name\": \"Ivan\", \"role\": \"QA Engineer\"}" >> data.json
git add data.json
git commit -m "Update Ivan’s role to QA Engineer"
```

Now try merging main into your branch:

```bash
git merge origin/main
```

Git will show a conflict:

```
CONFLICT (content): Merge conflict in data.json
```

Open `data.json` in your editor — you’ll see something like:

```
<<<<<<< HEAD
  {"id": 10, "name": "Ivan", "role": "QA Engineer"}
=======
  {"id": 10, "name": "Ivan", "role": "Tester"}
>>>>>>> origin/main
```

Edit the file to choose or combine changes, then save:

```
  {"id": 10, "name": "Ivan", "role": "QA Engineer and Tester"}
```

Mark the conflict as resolved:

```bash
git add data.json
git commit -m "Resolve merge conflict for Ivan’s role"
```

Push your branch again:

```bash
git push origin feature-user-enhancements
```

The merge request will now show as conflict-free.

---

## Step 5: Using Git Stash for Temporary Changes

Sometimes you’re working on a file but need to switch branches quickly.

Make a quick edit to your README:

```bash
echo "Temporary note for Day 2 work" >> README.md
```

Instead of committing, stash it:

```bash
git stash save "Work in progress note"
```

Check your stash list:

```bash
git stash list
```

Output example:

```
stash@{0}: On main: Work in progress note
```

Switch to another branch, do your work, then come back and apply your stash:

```bash
git checkout main
git stash apply stash@{0}
```

If it applies cleanly, you can remove it:

```bash
git stash drop stash@{0}
```

---

## Step 6: Working with Forks and Upstream Remotes

In collaborative teams, you may fork a project to your own account.

Clone your fork:

```bash
git clone git@gitlab.com:yourusername/forked-project.git
cd forked-project
```

Add the original as an upstream remote:

```bash
git remote add upstream git@gitlab.com:originaluser/project.git
```

Fetch updates from the upstream repository:

```bash
git fetch upstream
```

Merge updates into your local main branch:

```bash
git checkout main
git merge upstream/main
```

Push the updated main back to your fork:

```bash
git push origin main
```

---

## Step 7: Viewing Collaboration Activity

GitLab provides visual insights into your repository.

Navigate to:

* **Repository → Graph** to see commit relationships.
* **Repository → Compare** to view changes between branches.
* **Merge Requests** to review and merge contributions.

You can also use Git locally to inspect contribution history:

```bash
git shortlog -s -n
```

Example output:

```
12  John Doe
8   Jane Smith
5   Hannah Lee
```

This shows how many commits each contributor made.

---

## Step 8: Best Practices for Collaborative Workflows

| Practice                          | Description                                            |
| --------------------------------- | ------------------------------------------------------ |
| Pull before you push              | Always `git pull --rebase` before pushing new commits. |
| Use feature branches              | Avoid committing directly to `main`.                   |
| Keep commits atomic               | Each commit should represent one logical change.       |
| Write descriptive commit messages | Example: `Add validation for user input in data.json`. |
| Review before merging             | Use GitLab merge requests for code review.             |
| Clean old branches                | Delete merged or unused branches regularly.            |

---

## Step 9: Common Scenarios and Solutions

### Scenario 1: Accidentally pushed to main

Undo the push safely:

```bash
git revert HEAD
```

### Scenario 2: Local branch ahead of remote

Synchronize your work:

```bash
git pull --rebase origin main
```

### Scenario 3: Deleted a remote branch accidentally

Recover from local:

```bash
git push origin feature-branch
```

### Scenario 4: Need to compare two branches

```bash
git diff branch1..branch2
```

### Scenario 5: Verify changes before pushing

```bash
git diff --staged
```

---

## Step 10: Extended Practice Exercise

Let’s simulate a real-world workflow:

1. Create a new branch `feature-bulk-update`.
2. Add multiple new entries to `data.json`.
3. Commit each logical change separately.
4. Merge the main branch into your feature branch.
5. Resolve any merge conflicts.
6. Push the branch and create a merge request.
7. Request a teammate to review your MR.
8. Merge and delete the branch after approval.

---

## Step 11: Productivity and Visualization Tools

* **Git GUI for Windows** – A graphical interface for commits and merges.
* **GitKraken / SourceTree** – Tools for visualizing branches and histories.
* **GitLab Web IDE** – Edit and commit directly in the browser.

You can mix these with Git Bash commands for flexibility.

---

## Step 12: Summary

In this session, you learned to:

1. Manage remotes, branches, and forks effectively.
2. Handle merge conflicts with confidence.
3. Understand and use merge vs rebase.
4. Work collaboratively using GitLab Merge Requests.
5. Apply Git stash and recovery techniques.
6. Maintain clean, readable commit histories.

In the next session, we’ll focus on **collaboration in teams**, setting up contribution guidelines, and maintaining consistency in larger projects.
