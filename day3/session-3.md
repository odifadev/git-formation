````markdown
# Day 3 — Session 1: Git Collaboration and Feature Branch Workflow (Windows + GitLab)

---

## Objective

In this session, you’ll learn how to **collaborate effectively using Git and GitLab**.  
You’ll create and manage **feature branches**, open and handle **Merge Requests (MRs)**, review code, and synchronize team changes — simulating a real-world Git workflow.

By the end of this lab, you will:
- Create and manage feature branches.
- Push and track branches in GitLab.
- Create and review Merge Requests (MRs).
- Resolve issues that occur during collaboration.

---

## Prerequisites

- Git installed on Windows (use Git Bash).
- A GitLab account and a repository (either your own or a shared one).
- SSH authentication configured.
- Basic understanding of commits, branching, and merging (from Day 1 and Day 2).

---

## Scenario

Your team is building a shared project.  
Each team member works on a **feature branch** and merges it back into `main` through a **Merge Request** (MR).  
We’ll simulate this process step-by-step on GitLab.

---

## Step 1 — Clone the Project from GitLab

If you don’t already have a local copy:

```bash
git clone git@gitlab.com:yourusername/git-collaboration-lab.git
cd git-collaboration-lab
````

Check available branches:

```bash
git branch -a
```

Ensure you’re on `main`:

```bash
git checkout main
```

---

## Step 2 — Update Your Local Repository

Before starting new work, always synchronize your main branch:

```bash
git fetch --all
git pull origin main
```

---

## Step 3 — Create a New Feature Branch

Create a feature branch for your task:

```bash
git checkout -b feature-add-json-support
```

Now you’re working in an isolated branch.
This is where you’ll make your changes.

---

## Step 4 — Add and Modify Files

Create a new JSON configuration file:

```bash
echo '{
  "app": "Git Collaboration Lab",
  "version": "1.0.0",
  "author": "Your Name"
}' > config.json
```

Stage and commit:

```bash
git add config.json
git commit -m "Add initial config.json file"
```

---

## Step 5 — Push Your Feature Branch to GitLab

Push the new branch to the remote repository:

```bash
git push -u origin feature-add-json-support
```

This command creates the remote branch on GitLab and links it to your local branch.

---

## Step 6 — Create a Merge Request (MR) on GitLab

1. Log in to your GitLab repository.
2. You’ll see a message like:
   **"You’ve just pushed branch `feature-add-json-support`. Create a merge request?"**
3. Click **Create merge request**.
4. Fill in:

   * **Title**: Add config.json for application setup
   * **Description**: Created a base configuration file for app version tracking.
   * **Target branch**: main
5. Click **Submit merge request**.

---

## Step 7 — Review Process

A teammate (or you, for this lab) will:

1. Open the Merge Request in GitLab.
2. Click on the **Changes** tab to review the diff.
3. Add comments or suggestions inline.
4. Approve or request modifications.

If you’re simulating this solo:

* Add a self-comment for testing:
  “Consider adding author email.”

---

## Step 8 — Update Based on Feedback

Switch back to your branch locally:

```bash
git checkout feature-add-json-support
```

Modify the file:

```bash
echo '{
  "app": "Git Collaboration Lab",
  "version": "1.0.0",
  "author": "Your Name",
  "email": "yourname@example.com"
}' > config.json
```

Stage, commit, and push changes:

```bash
git add config.json
git commit -m "Add author email to config.json"
git push
```

GitLab will automatically update your open Merge Request with the new commit.

---

## Step 9 — Merge the Request

Once approved:

1. Go to your Merge Request in GitLab.
2. Click **Merge**.
3. Select **Delete source branch after merge** (recommended).
4. Confirm merge.

GitLab will:

* Merge your branch into `main`.
* Optionally delete the feature branch.

---

## Step 10 — Sync Local Repository After Merge

After merging, return to your local environment:

```bash
git checkout main
git pull origin main
```

Confirm the new file exists:

```bash
cat config.json
```

---

## Step 11 — Create and Merge a Second Feature Branch

Repeat the process to solidify your understanding.

```bash
git checkout -b feature-add-readme
echo "# Git Collaboration Project" > README.md
git add README.md
git commit -m "Add project README"
git push -u origin feature-add-readme
```

Then create and merge a new MR in GitLab.

---

## Step 12 — Handling Merge Conflicts in Collaboration

If two branches modify the same file (e.g., `config.json`), GitLab will detect a conflict during MR.

To fix:

1. Pull both branches locally.
2. Merge one into the other and resolve conflicts in Git Bash:

   ```bash
   git merge origin/feature-add-json-support
   ```
3. Edit and fix the conflict.
4. Stage and commit resolved files:

   ```bash
   git add .
   git commit -m "Resolve merge conflict in config.json"
   ```
5. Push changes and GitLab will mark conflict as resolved.

---

## Step 13 — Branch Cleanup

After merging and confirming in `main`, delete local branches to stay organized:

```bash
git branch -d feature-add-json-support
git branch -d feature-add-readme
```

Clean up remote references if needed:

```bash
git fetch --prune
```

---

## Step 14 — Visualizing Collaboration

Use the following commands to see the history:

```bash
git log --oneline --graph --decorate --all
```

Example output:

```
*   e82a7f1 (HEAD -> main, origin/main) Merge branch 'feature-add-readme'
|\
| * 7f3b9de (origin/feature-add-readme) Add project README
* |   14b2c12 Merge branch 'feature-add-json-support'
|\ \
| |/
| * 2abfe1b Add author email to config.json
|/
* 3a7df6d Initial commit
```

This graph shows all branches and merges in a collaborative workflow.

---

## Step 15 — Reflection Questions

1. Why should every new feature be developed in its own branch?
2. What are the benefits of creating Merge Requests instead of pushing directly to `main`?
3. How can code review improve collaboration quality?
4. What are best practices for naming branches in a team project?

---

## Visual Aids

| Concept                     | Image                                 |
| --------------------------- | ------------------------------------- |
| Git feature branching model | `git_feature_branch_model.png` |
| Merge Request flow          | `git_merge_request_flow.png`   |
| Code review process         | `git_code_review.png`          |
| Merge conflict in GitLab    | `gitlab_conflict_example.png`  |
| Clean branch management     | `git_branch_cleanup.png`       |

---
