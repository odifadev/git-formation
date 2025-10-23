````markdown
# Day 2 — Lab: Creating and Resolving Git Merge Conflicts (Windows + GitLab)

---

## Objective

In this lab, you’ll **intentionally create and resolve a Git merge conflict** using Git Bash on Windows.

By the end of this exercise, you’ll be able to:
- Understand why merge conflicts occur.
- Reproduce a real-world merge conflict scenario.
- Resolve conflicts safely using Git commands.
- Verify, commit, and push resolved changes to GitLab.

---

## Prerequisites

Before starting, ensure that you have:
- Completed Day 1 sessions.
- Git and Git Bash installed on Windows.
- A working GitLab repository (or a local repo).
- SSH authentication set up.

---

## Scenario

Two developers — Alice and Bob — are working on the same file `data.json` in the same repository.  
Each developer makes a change to **the same line**, creating a merge conflict when both branches are merged into `main`.

You’ll simulate both developers’ actions locally.

---

## Step 1 — Setup the Repository

Open Git Bash and create a new directory:

```bash
mkdir git-conflict-lab
cd git-conflict-lab
````

Initialize a new Git repository:

```bash
git init
```

Create a file named `data.json`:

```bash
echo '[
  {"id": 1, "name": "John", "role": "Developer"},
  {"id": 2, "name": "Ava", "role": "Designer"}
]' > data.json
```

Add and commit:

```bash
git add data.json
git commit -m "Initial commit with data.json"
```

---

## Step 2 — Create Two Feature Branches

### Branch A (Alice)

```bash
git checkout -b feature-branch-A
```

Modify `data.json`:

```bash
echo '[
  {"id": 1, "name": "John", "role": "Developer"},
  {"id": 2, "name": "Ava", "role": "Lead Designer"}
]' > data.json
```

Stage and commit:

```bash
git add data.json
git commit -m "Update Ava's role to Lead Designer"
```

---

### Branch B (Bob)

Switch back to main, then create another branch:

```bash
git checkout main
git checkout -b feature-branch-B
```

Edit the same file, but make a *different* change:

```bash
echo '[
  {"id": 1, "name": "John", "role": "Developer"},
  {"id": 2, "name": "Ava", "role": "UX Designer"}
]' > data.json
```

Stage and commit:

```bash
git add data.json
git commit -m "Update Ava's role to UX Designer"
```

---

## Step 3 — Merge One Branch Successfully

Merge Alice’s branch into main first:

```bash
git checkout main
git merge feature-branch-A
```

This should complete with:

```
Updating 5a9e223..7d2b440
Fast-forward
 data.json | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

---

## Step 4 — Attempt to Merge the Second Branch (Cause Conflict)

Now merge Bob’s branch:

```bash
git merge feature-branch-B
```

You’ll see:

```
Auto-merging data.json
CONFLICT (content): Merge conflict in data.json
Automatic merge failed; fix conflicts and then commit the result.
```

---

## Step 5 — Inspect the Conflict

Open the file `data.json` in a text editor or run:

```bash
cat data.json
```

You’ll see conflict markers like this:

```json
[
  {"id": 1, "name": "John", "role": "Developer"},
<<<<<<< HEAD
  {"id": 2, "name": "Ava", "role": "Lead Designer"}
=======
  {"id": 2, "name": "Ava", "role": "UX Designer"}
>>>>>>> feature-branch-B
]
```

---

## Step 6 — Resolve the Conflict

Decide the final version (for example, merge both ideas):

```json
[
  {"id": 1, "name": "John", "role": "Developer"},
  {"id": 2, "name": "Ava", "role": "Lead UX Designer"}
]
```

Save the file.

Then mark it as resolved:

```bash
git add data.json
```

Commit the merge:

```bash
git commit -m "Resolve merge conflict for Ava's role"
```

---

## Step 7 — Verify Resolution

Check repository status:

```bash
git status
```

Confirm the commit history:

```bash
git log --oneline --graph --decorate --all
```

You should see something like:

```
*   e73a122 (HEAD -> main) Resolve merge conflict for Ava's role
|\
| * 7d2b440 (feature-branch-B) Update Ava's role to UX Designer
* | 5a9e223 (feature-branch-A) Update Ava's role to Lead Designer
|/
* 2c45a11 Initial commit with data.json
```

---

## Step 8 — Push to GitLab (Optional)

If you’re connected to a GitLab remote:

```bash
git push origin main
```

If your merge was part of a Merge Request, GitLab will now automatically mark it as **resolved**.

---

## Step 9 — Clean Up

You can safely delete the temporary branches:

```bash
git branch -d feature-branch-A
git branch -d feature-branch-B
```

To also remove remote branches (if applicable):

```bash
git push origin --delete feature-branch-A
git push origin --delete feature-branch-B
```

---

## Step 10 — Reflection Questions

1. What causes merge conflicts in Git?
2. How can you tell which part of the file comes from which branch?
3. Why should you avoid force pushes on shared branches?
4. What’s the safest way to resolve a merge conflict in GitLab?

---

## Step 11 — Optional Challenge

Try to:

* Create a **third branch** (`feature-branch-C`) that modifies multiple files.
* Merge it in parallel with another branch and resolve multiple-file conflicts.
* Use `git mergetool` to visualize the conflicts if you have one configured.

---

## Summary

In this lab, you learned how to:

* Reproduce a realistic Git merge conflict.
* Understand what conflict markers mean.
* Resolve conflicts manually and commit results.
* Push resolved changes to GitLab.
* Maintain clean, conflict-free collaboration habits.

