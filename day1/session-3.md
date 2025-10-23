# Day 1 - Session 3: Working with Branches, Merge Requests, and Collaboration in GitLab on Windows

This session continues your journey with GitLab and Git on Windows, focusing on collaboration and version control using simple text and JSON files. You will learn how to manage branches, create Merge Requests (MRs), and handle common situations such as merge conflicts—all within GitLab and Git Bash.

---

## Objective

By the end of this session, you will be able to:

1. Create and manage feature branches.
2. Use Merge Requests to review and integrate changes.
3. Collaborate effectively with others on GitLab.
4. Resolve merge conflicts involving simple text and JSON files.

---

## Prerequisites

Before beginning, ensure that:

* You have completed **Session 2** and successfully pushed a repository to GitLab.
* SSH authentication to GitLab is set up and working.
* **Git Bash** is available on your Windows machine.

---

## Step 1: Review Your Local Repository

Open **Git Bash** and navigate to your local repository:

```bash
cd ~/Documents/gitlab-session2-demo
```

Confirm you are on the main branch and pull the latest changes:

```bash
git checkout main
git pull origin main
```

This ensures you are starting with the latest project version.

---

## Step 2: Create a New Branch for a Feature

We’ll now simulate adding new data to a project using a JSON file.

Create a new branch:

```bash
git checkout -b feature-add-user-data
```

Create a sample JSON file:

```bash
echo '{
  "users": [
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"}
  ]
}' > data.json
```

Check the file status:

```bash
git status
```

Stage and commit the file:

```bash
git add data.json
git commit -m "Add initial user data JSON file"
```

Push the branch to GitLab:

```bash
git push -u origin feature-add-user-data
```

---

## Step 3: Create a Merge Request (MR) in GitLab

1. Visit your project in **GitLab**.
2. You will see a banner offering to create a **Merge Request** for the new branch.
3. Click **Create Merge Request**.
4. Fill in details:

   * **Title:** Add initial user data file
   * **Description:** Introduces a JSON file containing basic user data for testing.
   * **Target branch:** main
5. Click **Submit Merge Request**.

Your MR is now created and ready for review.

---

## Step 4: Review and Merge the Request

In GitLab:

1. Review the changes under the **Changes** tab.
2. Optionally, comment on any lines if this were a team project.
3. When ready, click **Merge**.

After merging, delete the branch in GitLab if prompted.

Back in Git Bash, synchronize your repository:

```bash
git checkout main
git pull origin main
```

---

## Step 5: Simulate a Concurrent Update (Collaboration Example)

Let’s assume another collaborator updated the same JSON file remotely.

Simulate this by editing `data.json` locally:

```bash
echo '{
  "users": [
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"},
    {"id": 3, "name": "Charlie"}
  ]
}' > data.json
```

Commit your change:

```bash
git add data.json
git commit -m "Add Charlie to user data"
```

Push your branch:

```bash
git push origin main
```

Now, imagine a collaborator also added a different user on GitLab directly, creating a conflict.

---

## Step 6: Handle Merge Conflicts in JSON Files

Pull the latest changes from GitLab to simulate the conflict:

```bash
git pull origin main
```

You may see output similar to:

```
Auto-merging data.json
CONFLICT (content): Merge conflict in data.json
Automatic merge failed; fix conflicts and then commit the result.
```

Open the file (`data.json`) and locate conflict markers:

```
<<<<<<< HEAD
  {"id": 3, "name": "Charlie"}
=======
  {"id": 3, "name": "Eve"}
>>>>>>> origin/main
```

Edit the file to resolve the conflict — for example, keeping both users:

```json
{
  "users": [
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"},
    {"id": 3, "name": "Charlie"},
    {"id": 4, "name": "Eve"}
  ]
}
```

Stage and commit the resolution:

```bash
git add data.json
git commit -m "Resolve JSON merge conflict and include both new users"
git push
```

---

## Step 7: Collaboration Best Practices

* Always **pull** from `main` before starting new work.
* Commit frequently with clear messages.
* Use **Merge Requests** for all feature changes.
* Resolve conflicts manually and test merged content.
* Delete merged branches to keep your repo organized.

---

## Step 8: Reviewing Project Activity and History

In GitLab:

* Go to **Repository → Activity** to view recent commits and merges.
* Under **Repository → Graph**, visualize your branch history.

In Git Bash:

```bash
git log --graph --oneline --decorate --all
```

Example output:

```
* 51d2c1d (HEAD -> main, origin/main) Resolve JSON merge conflict and include both new users
* 7b4e123 Add Charlie to user data
* a2b8e9f Add initial user data JSON file
```

---

## Step 9: Clean Up Local Branches

After your feature is merged:

```bash
git branch -d feature-add-user-data
```

Confirm only active branches remain:

```bash
git branch
```

---

## Summary

In this session, you learned to:

1. Create feature branches and manage them effectively.
2. Use Merge Requests for safe integration.
3. Collaborate using GitLab’s review and merge process.
4. Resolve merge conflicts in text or JSON files.

These practices form the foundation of effective version control and teamwork in GitLab. Next, you’ll move to **Session 4: Automating Workflows with GitLab CI/CD**, where you’ll learn how to build and test automatically using pipelines.
