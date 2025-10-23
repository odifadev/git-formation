````markdown
# Day 3 — Session 3: Feature Branch Mastery Lab (Windows + GitLab)

---

## Objective

By this session, learners should not only *understand* feature branching — they should be able to perform it with confidence and consistency.

In this lab, we’ll:
- Reinforce the **feature branching model**.
- Practice end-to-end **feature development workflows**.
- Perform **multiple feature merges** into a shared main branch.
- Handle **collaboration, conflicts, and cleanup** like a professional team.

This will be a deep, practical, repetition-heavy lab to make feature branching second nature.

---

## Scenario

You are part of a collaborative development team working on a shared project.  
Each developer works on their **own feature branch** and merges it into `main` through **Merge Requests (MRs)** on GitLab.

You will:
1. Create multiple feature branches.
2. Work on separate JSON-based files.
3. Push them to GitLab.
4. Review, merge, and clean up branches.

---

## Step 1 — Repository Setup

If you already have a working repository, navigate to it.  
Otherwise, clone your GitLab project:

```bash
git clone git@gitlab.com:yourusername/feature-branch-lab.git
cd feature-branch-lab
````

Make sure your local `main` is up to date:

```bash
git fetch --all
git checkout main
git pull origin main
```

---

## Step 2 — Visualize the Feature Branch Model

**The model:**

```
main
  ├── feature/add-user-module
  ├── feature/add-dashboard
  ├── feature/add-reports
```

Every feature is developed in its own branch, isolated from others.
No direct commits to `main`.

---

## Step 3 — Create the First Feature Branch

Create a new branch for the user module:

```bash
git checkout -b feature/add-user-module
```

Add a file:

```bash
echo '{
  "module": "user",
  "version": "1.0",
  "description": "Handles user registration and login."
}' > user_module.json
```

Stage, commit, and push:

```bash
git add user_module.json
git commit -m "Add user module feature file"
git push -u origin feature/add-user-module
```

---

## Step 4 — Create a Merge Request for the Feature

In GitLab:

1. Open your repository.
2. GitLab will suggest: “Create a merge request for `feature/add-user-module`.”
3. Click **Create Merge Request**.
4. Set target branch to `main`.
5. Add details:

   * Title: Add user module feature
   * Description: Introduces user registration and authentication JSON spec.
6. Submit MR.

---

## Step 5 — Create a Second Feature Branch

Go back to `main`:

```bash
git checkout main
git pull origin main
```

Then create another branch:

```bash
git checkout -b feature/add-dashboard
```

Add another file:

```bash
echo '{
  "module": "dashboard",
  "version": "1.0",
  "widgets": ["users", "activity", "statistics"]
}' > dashboard.json
```

Commit and push:

```bash
git add dashboard.json
git commit -m "Add dashboard feature JSON"
git push -u origin feature/add-dashboard
```

Create another MR in GitLab targeting `main`.

---

## Step 6 — Create a Third Feature Branch

This branch will introduce reports.

```bash
git checkout main
git pull origin main
git checkout -b feature/add-reports
```

Add another file:

```bash
echo '{
  "module": "reports",
  "version": "1.0",
  "exports": ["pdf", "csv", "xlsx"]
}' > reports.json
```

Commit and push:

```bash
git add reports.json
git commit -m "Add reports feature module"
git push -u origin feature/add-reports
```

Create a third Merge Request in GitLab.

---

## Step 7 — Simulate Parallel Development

Let’s simulate that while MRs are open, you make new updates.

### In `feature/add-user-module`

```bash
git checkout feature/add-user-module
echo '"status": "Ready for testing"' >> user_module.json
git add user_module.json
git commit -m "Mark user module as ready for testing"
git push
```

### In `feature/add-dashboard`

```bash
git checkout feature/add-dashboard
echo '"theme": "light"' >> dashboard.json
git add dashboard.json
git commit -m "Add dashboard theme setting"
git push
```

GitLab automatically updates both MRs with these new commits.

---

## Step 8 — Review and Approve Merge Requests

In GitLab:

1. Review each MR’s **Changes** tab.
2. Leave a comment like:
   “Looks good. Approving for merge.”
3. Approve and merge each MR one by one.
4. Select **Delete source branch after merge** for cleanup.

---

## Step 9 — Verify Locally After Merging

Pull the updated main branch:

```bash
git checkout main
git pull origin main
```

List the files:

```bash
ls
```

You should now have:

```
user_module.json
dashboard.json
reports.json
```

Confirm contents:

```bash
cat user_module.json
cat dashboard.json
cat reports.json
```

All three modules are now part of the `main` branch.

---

## Step 10 — Simulate a Merge Conflict in Feature Branches

Let’s practice a conflict scenario to strengthen memory.

### Step 10.1 — Create Two branches touching the same file

```bash
git checkout main
git checkout -b feature/add-user-email
```

Edit user module:

```bash
echo '"emailVerification": true' >> user_module.json
git add user_module.json
git commit -m "Add email verification flag to user module"
git push -u origin feature/add-user-email
```

Now create another branch:

```bash
git checkout main
git checkout -b feature/add-user-preferences
```

Edit the same file in a different way:

```bash
echo '"preferences": {"theme": "dark"}' >> user_module.json
git add user_module.json
git commit -m "Add user preferences support"
git push -u origin feature/add-user-preferences
```

Create MRs for both.

### Step 10.2 — Merge the first MR

Merge `feature/add-user-email` in GitLab.

### Step 10.3 — Try merging the second MR

GitLab reports:

> **Merge conflict in user_module.json**

---

## Step 11 — Resolve the Merge Conflict Locally

Fetch and fix manually:

```bash
git checkout main
git pull origin main
git fetch origin
git checkout feature/add-user-preferences
git merge origin/main
```

Inspect conflict:

```bash
cat user_module.json
```

You’ll see:

```
<<<<<<< HEAD
"preferences": {"theme": "dark"}
=======
"emailVerification": true
>>>>>>> origin/main
```

Combine both logically:

```bash
{
  "emailVerification": true,
  "preferences": {"theme": "dark"}
}
```

Stage and commit:

```bash
git add user_module.json
git commit -m "Merge email verification and user preferences features"
git push
```

Merge request now succeeds in GitLab.

---

## Step 12 — Practice Branch Naming Standards

Branch names should follow patterns like:

```
feature/add-<feature-name>
bugfix/fix-<issue>
hotfix/urgent-<patch>
```

Examples:

* `feature/add-payment-module`
* `bugfix/fix-login-timeout`
* `hotfix/urgent-rollback-v1.2`

This ensures clarity and consistency across the team.

---

## Step 13 — Practice Rebase to Keep Branches Up to Date

Rebase keeps your branch history clean and linear.

Example:

```bash
git checkout feature/add-reports
git fetch origin
git rebase origin/main
```

If you fix conflicts, continue:

```bash
git add .
git rebase --continue
```

Then push safely:

```bash
git push --force-with-lease
```

---

## Step 14 — Cleanup Routine

After all MRs are merged and branches are deleted remotely:

Clean up local branches:

```bash
git checkout main
git branch -d feature/add-user-module
git branch -d feature/add-dashboard
git branch -d feature/add-reports
git branch -d feature/add-user-email
git branch -d feature/add-user-preferences
git fetch --prune
```

---

## Step 15 — Summary Exercise

1. Create two new branches:

   * `feature/add-analytics`
   * `feature/add-notifications`
2. Each branch:

   * Adds a new `.json` file.
   * Commits and pushes.
   * Opens an MR on GitLab.
   * Gets reviewed and merged.
3. Delete both after merge.

Repeat this full cycle **until it feels effortless**.

---

## Step 16 — Reflection

Discuss or journal answers:

1. Why is isolating work in feature branches safer?
2. What happens if two people edit the same file in `main` directly?
3. Why do we delete branches after merge?
4. How does rebase help maintain a readable project history?

---

## Visual Aids

| Concept                          | Image                                              |
| -------------------------------- | -------------------------------------------------- |
| Feature branch workflow overview | `images/git_feature_branch_overview.png`           |
| Merge request lifecycle          | `images/git_merge_request_cycle.png`               |
| Conflict resolution example      | `images/git_feature_conflict_example.png`          |
| Clean branch tree visualization  | `images/git_clean_branch_tree.png`                 |
| Collaboration best practices     | `images/git_team_collaboration_best_practices.png` |

