# Day 2 — Deep Dive into Git & GitLab Fundamentals (Windows)

## Overview

Welcome to **Day 2** of the Git and GitLab workshop!  
Today we’ll reinforce everything learned on Day 1, dive deeper into local Git workflows, and explore real-world collaboration using GitLab — including intentionally creating and resolving conflicts.

---

## Objectives

By the end of this session, learners will:

- Review and strengthen Day 1 concepts.
- Learn practical Git operations: branching, merging, comparing, and undoing.
- Collaborate on GitLab with merge requests.
- Create, understand, and resolve merge conflicts confidently.
- Practice proper Git hygiene for teamwork.

---

## Part 1 — Recap: Core Git Workflow

```bash
git status
git add <file>
git commit -m "Meaningful message"
git push origin main
````

**Diagram:**
![Git Workflow](images/git_workflow.png)

---

## Part 2 — Working with Branches

### Create and Switch Branches

```bash
git checkout -b feature-update
```

Edit `data.json`:

```json
[
  {"id": 1, "name": "John", "role": "Developer"},
  {"id": 2, "name": "Ava", "role": "Designer"}
]
```

Commit and push:

```bash
git add data.json
git commit -m "Add Ava to data.json"
git push origin feature-update
```

### Merge Example

After review, merge it back:

```bash
git checkout main
git merge feature-update
```

---

## Part 3 — Undoing and Correcting Mistakes

### Undo Last Commit but Keep Changes

```bash
git reset --soft HEAD~1
```

### Discard Local Changes

```bash
git checkout -- filename
```

### Revert a Commit

```bash
git revert <commit-id>
```

---

## Part 4 — Comparing Changes

```bash
git diff
```

Compare commits:

```bash
git diff commit1 commit2
```

**Example output:**

```diff
- "role": "Tester"
+ "role": "QA Engineer"
```

---

## Part 5 — Collaborating on GitLab

Clone and set up:

```bash
git clone git@gitlab.com:yourusername/gitlab-basics.git
```

Pull latest:

```bash
git pull origin main
```

Push changes:

```bash
git push origin feature-update
```

Create a Merge Request in GitLab:

1. Go to **Merge Requests → New Merge Request**.
2. Choose your branch (`feature-update`) → `main`.
3. Add description and submit for review.

---

## Part 6 — Creating and Resolving Conflicts

### Scenario: How to Create a Merge Conflict

1. **Start with the latest main branch**

   ```bash
   git checkout main
   git pull origin main
   ```

2. **Create two new branches**

   ```bash
   git checkout -b feature-branch-A
   git checkout -b feature-branch-B
   ```

3. **Edit the same file differently in each branch**

   In `feature-branch-A`, open `data.json` and modify:

   ```json
   [
     {"id": 1, "name": "John", "role": "Developer"},
     {"id": 2, "name": "Ava", "role": "Designer"}
   ]
   ```

   Change Ava’s role to “Lead Designer”.

   ```json
   [
     {"id": 1, "name": "John", "role": "Developer"},
     {"id": 2, "name": "Ava", "role": "Lead Designer"}
   ]
   ```

   Commit your change:

   ```bash
   git add data.json
   git commit -m "Update Ava's role to Lead Designer"
   git push origin feature-branch-A
   ```

4. **Now switch to feature-branch-B**

   ```bash
   git checkout feature-branch-B
   ```

   Change the same line, but set Ava’s role to “UX Designer”:

   ```json
   [
     {"id": 1, "name": "John", "role": "Developer"},
     {"id": 2, "name": "Ava", "role": "UX Designer"}
   ]
   ```

   Commit and push:

   ```bash
   git add data.json
   git commit -m "Update Ava's role to UX Designer"
   git push origin feature-branch-B
   ```

5. **Create a merge request for `feature-branch-A` and merge it into main** (in GitLab).

6. **Now create a merge request for `feature-branch-B` → main.**

   GitLab will detect a **merge conflict**, because both branches modified the same line differently.

---

### How to Resolve the Conflict (locally)

1. Pull the latest main branch:

   ```bash
   git checkout main
   git pull origin main
   ```

2. Merge your branch:

   ```bash
   git merge feature-branch-B
   ```

3. Git shows:

   ```
   Auto-merging data.json
   CONFLICT (content): Merge conflict in data.json
   ```

4. Open `data.json` to see the conflict markers:

   ```bash
   <<<<<<< HEAD
     {"id": 2, "name": "Ava", "role": "Lead Designer"}
   =======
     {"id": 2, "name": "Ava", "role": "UX Designer"}
   >>>>>>> feature-branch-B
   ```

5. Decide on the final version. Example resolution:

   ```json
   [
     {"id": 1, "name": "John", "role": "Developer"},
     {"id": 2, "name": "Ava", "role": "Lead UX Designer"}
   ]
   ```

6. Save the file, then stage and commit:

   ```bash
   git add data.json
   git commit -m "Resolve merge conflict for Ava’s role"
   ```

7. Push the resolved changes:

   ```bash
   git push origin main
   ```

8. GitLab will now automatically update the merge request and mark it as resolved.

---

## Part 7 — Stashing and Cleaning Up

Stash temporary changes:

```bash
git stash
```

Switch branches and bring them back:

```bash
git checkout main
git stash pop
```

Remove merged branches:

```bash
git branch --merged | grep -v "main" | xargs git branch -d
```

---

## Part 8 — Tagging and Versioning

Create and push a tag:

```bash
git tag -a v1.0 -m "Stable release"
git push origin v1.0
```

---

## Part 9 — Practice Exercises

### Exercise 1: Intentional Conflict

* Form pairs.
* Both modify the same JSON field differently on two branches.
* Merge both to main and resolve conflict together.

### Exercise 2: Undo and Recover

* Make a mistake.
* Use `git reset` or `git revert` to fix it.
* Use `git reflog` to see what happened.

### Exercise 3: Branch Cleanup

* Create multiple branches.
* Merge and clean them locally and remotely.

---

## Part 10 — Summary

Today you learned:

* How to handle real collaboration issues.
* The mechanics of merge conflicts.
* Safe recovery, undo, and cleanup workflows.
* Confidence working with GitLab and Git commands on Windows.

Next: Day 3 will introduce branching models, teamwork strategies, and practical GitLab workflows.

---

## Visual Aids

* `images/git_conflict_scenario.png` — How a conflict occurs
* `images/git_conflict_resolution.png` — Conflict resolution example
* `images/git_merge_flow.png` — Branch merge sequence
* `images/git_workflow.png` — Basic Git workflow
* `images/git_stash.png` — Stashing explained

```