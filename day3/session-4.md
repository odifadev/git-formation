````markdown
# Day 3 — Session 2: Advanced Git Collaboration and Team Workflow (Windows + GitLab)

---

## Objective

In this lab, we’ll take collaboration beyond the basics.  
You’ll simulate a **multi-developer environment** using advanced Git workflows and GitLab features — handling rebasing, branching standards, multiple Merge Requests (MRs), reviews, resolving conflicts, and syncing across multiple contributors.

By the end of this session, you will:
- Work with multiple contributors on a shared project.
- Use feature and bugfix branches effectively.
- Handle simultaneous MRs and conflict resolutions.
- Understand rebase workflows vs. merge workflows.
- Synchronize and maintain a clean, organized repository.

---

## Prerequisites

- Completed Day 3, Session 1.
- You have a GitLab repository accessible via SSH.
- Git installed on Windows.
- Basic familiarity with creating and merging branches and MRs.

---

## Scenario

Imagine a team of three developers:  
- **Alice**: Adds a new feature (`feature-user-profile`)  
- **Bob**: Fixes a bug (`bugfix-email-validation`)  
- **Charlie**: Improves documentation (`feature-doc-update`)

All are working on the same GitLab repository at the same time.  
You’ll simulate these workflows from a single local setup (representing each developer’s perspective).

---

## Step 1 — Prepare the Environment

Clone your shared GitLab repository (if not done already):

```bash
git clone git@gitlab.com:yourusername/git-collaboration-advanced.git
cd git-collaboration-advanced
````

Ensure you’re up-to-date:

```bash
git fetch --all
git pull origin main
```

---

## Step 2 — Create Three Feature Branches

### Alice’s Feature Branch

```bash
git checkout -b feature-user-profile
```

Create a file to simulate Alice’s work:

```bash
echo '{
  "feature": "User Profile",
  "status": "In Progress"
}' > user_profile.json
```

Commit and push:

```bash
git add user_profile.json
git commit -m "Add initial user profile feature"
git push -u origin feature-user-profile
```

---

### Bob’s Bugfix Branch

Switch back to `main` first:

```bash
git checkout main
```

Then create Bob’s branch:

```bash
git checkout -b bugfix-email-validation
```

Modify or create a file:

```bash
echo '{
  "bug": "Invalid email validation",
  "status": "Fixed"
}' > email_fix.json
```

Commit and push:

```bash
git add email_fix.json
git commit -m "Fix email validation bug"
git push -u origin bugfix-email-validation
```

---

### Charlie’s Documentation Branch

Switch to `main` again:

```bash
git checkout main
git pull origin main
```

Create documentation branch:

```bash
git checkout -b feature-doc-update
```

Add a README file:

```bash
echo "# Advanced Git Collaboration Lab

This project demonstrates Git feature branching, merge requests, and collaboration workflows.
" > README.md
```

Commit and push:

```bash
git add README.md
git commit -m "Add project documentation"
git push -u origin feature-doc-update
```

---

## Step 3 — Create Merge Requests for Each Branch

Go to your GitLab repository:

1. For each pushed branch, click **Create merge request**.
2. Set target branch as **main**.
3. Add clear titles:

   * “Add user profile feature”
   * “Fix email validation issue”
   * “Add project documentation”

---

## Step 4 — Simulate Parallel Development

Now simulate concurrent work.

### Alice continues working:

```bash
git checkout feature-user-profile
echo '"lastUpdated": "2025-10-19"' >> user_profile.json
git add user_profile.json
git commit -m "Update user profile metadata"
git push
```

### Bob discovers another bug fix in the same file:

```bash
git checkout bugfix-email-validation
echo '"verified": true' >> email_fix.json
git add email_fix.json
git commit -m "Add verification flag to email fix"
git push
```

### Charlie modifies README again:

```bash
git checkout feature-doc-update
echo "## Contributors

Alice, Bob, and Charlie" >> README.md
git add README.md
git commit -m "Add contributors section to README"
git push
```

---

## Step 5 — Review and Discussion Workflow in GitLab

On GitLab:

* Each MR shows a **“Changes”** tab — review diffs.
* Comment inline on specific lines (e.g., “Please update author name.”).
* Add general comments in the discussion section.
* Request changes or approve.

Example:

* Bob reviews Alice’s MR and leaves a comment:
  *“Can you include a createdAt timestamp?”*
* Alice will make the update and push again.

---

## Step 6 — Alice Updates Her MR Based on Feedback

```bash
git checkout feature-user-profile
echo '"createdAt": "2025-10-19T10:00:00Z"' >> user_profile.json
git add user_profile.json
git commit -m "Add createdAt timestamp to user profile"
git push
```

The Merge Request in GitLab updates automatically.

---

## Step 7 — Merge Order and Conflict Simulation

Let’s simulate a **merge conflict** by editing the same line in two branches.

### Step 7.1 — Bob modifies README (same as Charlie’s branch)

```bash
git checkout bugfix-email-validation
echo "## Bugfix Notes

Fixed validation issue and updated email logic." >> README.md
git add README.md
git commit -m "Add bugfix notes to README"
git push
```

### Step 7.2 — Merge Charlie’s MR first in GitLab

1. Open MR for `feature-doc-update`.
2. Click **Merge**.
3. GitLab merges it successfully.

### Step 7.3 — Try merging Bob’s MR next

GitLab detects:

> **Merge conflict in README.md**

---

## Step 8 — Resolve Conflict Locally

Pull both branches and fix the conflict locally.

```bash
git checkout main
git pull origin main
git merge origin/bugfix-email-validation
```

You’ll see:

```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
```

Open the file and you’ll see conflict markers:

```
<<<<<<< HEAD
## Contributors

Alice, Bob, and Charlie
=======
## Bugfix Notes

Fixed validation issue and updated email logic.
>>>>>>> origin/bugfix-email-validation
```

Merge the sections manually into:

```
## Contributors

Alice, Bob, and Charlie

## Bugfix Notes

Fixed validation issue and updated email logic.
```

Then stage and commit:

```bash
git add README.md
git commit -m "Resolve conflict between docs and bugfix branches"
git push origin main
```

GitLab will automatically mark the conflict as resolved.

---

## Step 9 — Rebase Workflow Example

Now Alice rebases her feature branch to ensure it’s up-to-date before merging.

```bash
git checkout feature-user-profile
git fetch origin
git rebase origin/main
```

If conflicts appear, fix them as before, then:

```bash
git add .
git rebase --continue
```

Push after successful rebase:

```bash
git push --force-with-lease
```

GitLab will update the MR with a cleaner history.

---

## Step 10 — Approvals and Merging Workflow

In GitLab, enable **merge request approvals** (Settings → General → Merge Request approvals).

Simulate a review process:

1. Assign reviewers to Alice’s MR.
2. Reviewers approve it.
3. Click **Merge** after approval.

---

## Step 11 — Synchronizing After All Merges

Once all MRs are merged:

```bash
git checkout main
git pull origin main
```

List branches and delete merged ones:

```bash
git branch -d feature-user-profile
git branch -d bugfix-email-validation
git branch -d feature-doc-update
```

Clean remote references:

```bash
git fetch --prune
```

---

## Step 12 — Team Visualization and History

View history of collaboration:

```bash
git log --oneline --graph --decorate --all
```

Example output:

```
*   9e5f123 (HEAD -> main, origin/main) Merge branch 'bugfix-email-validation'
|\
| * 4a7b82c Add verification flag to email fix
* |   8a4b91a Merge branch 'feature-doc-update'
|\ \
| |/
| * 9d3c012 Add contributors section to README
|/
*   6b2e8d4 Merge branch 'feature-user-profile'
|\
| * 1a2d9af Add createdAt timestamp to user profile
* | Initial commit
```

---

## Step 13 — Advanced GitLab Collaboration Tips

1. Use **labels** (`feature`, `bugfix`, `docs`, etc.) to categorize MRs.
2. Use **assignees** and **reviewers** to manage workflows.
3. Reference issues in MRs:

   * Example: `Fixes #42` in your commit or MR description.
4. Use **draft merge requests** when work is not yet ready for review.
5. Enable **Squash commits** to maintain clean history.

---

## Step 14 — Reflection and Group Exercise

Form small groups:

* One creates a branch and opens an MR.
* Another reviews and requests a change.
* A third merges after approval.

Discuss:

1. What was challenging about managing multiple MRs?
2. How did you handle merge conflicts?
3. What GitLab features helped streamline collaboration?

---

## Visual Aids

| Concept                             | Image                                     |
| ----------------------------------- | ----------------------------------------- |
| Multi-branch collaboration workflow | `images/git_multi_branch_workflow.png`    |
| Merge Request approval flow         | `images/gitlab_mr_approval.png`           |
| Rebase vs Merge visualization       | `images/git_rebase_vs_merge.png`          |
| Conflict resolution process         | `images/git_conflict_resolution_flow.png` |
| Team branching structure            | `images/git_team_branch_structure.png`    |

---
