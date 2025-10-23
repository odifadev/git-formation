# Day 1 - Session 2: Creating and Managing a GitLab Repository on Windows

This session continues from Session 1, where you configured SSH access for GitLab. You will now create a new GitLab project, clone it to your Windows environment, add files, and perform essential Git operations. The focus is on learning by doing.

---

## Objective

By the end of this session, you will be able to:

1. Create a new project on GitLab.
2. Clone the repository to your local machine using SSH.
3. Add, commit, and push files to GitLab.
4. Work with branches and understand how Git tracks changes.

---

## Prerequisites

Before starting, make sure you have:

* Completed **Session 1** and verified SSH authentication with GitLab.
* Installed **Git for Windows** and can access **Git Bash**.
* A GitLab account logged in and ready.

---

## Step 1: Create a New GitLab Project

1. Log in to your **GitLab** account.
2. Click the **New project** button on the dashboard.
3. Choose **Create blank project**.
4. Fill in the project details:

   * **Project name:** `gitlab-session2-demo`
   * **Visibility:** Private (recommended for training)
   * Leave the rest as defaults.
5. Click **Create project**.

GitLab will create your repository and show setup instructions.

---

## Step 2: Clone the Repository to Windows

In **Git Bash**, navigate to a directory where you want to store the project (for example, inside `Documents`):

```bash
cd ~/Documents
```

Copy the SSH URL from GitLab. It looks like this:

```
git@gitlab.com:username/gitlab-session2-demo.git
```

Clone the repository:

```bash
git clone git@gitlab.com:username/gitlab-session2-demo.git
```

Change into the new project directory:

```bash
cd gitlab-session2-demo
```

Verify the connection to GitLab:

```bash
git remote -v
```

Expected output:

```
origin  git@gitlab.com:username/gitlab-session2-demo.git (fetch)
origin  git@gitlab.com:username/gitlab-session2-demo.git (push)
```

---

## Step 3: Add Files to Your Repository

Let’s create a few files to begin working with Git.

```bash
echo "# GitLab Session 2 Demo" > README.md
echo "print('Hello from Session 2!')" > app.py
echo "Session 2 - Notes for Git Practice" > notes.txt
```

Check the file status:

```bash
git status
```

You’ll see these files marked as **untracked**.

---

## Step 4: Stage and Commit Changes

Stage the files:

```bash
git add README.md app.py notes.txt
```

Commit them with a message:

```bash
git commit -m "Initial project setup with sample files"
```

To verify your commit:

```bash
git log --oneline
```

Example output:

```
3f9aabc (HEAD -> main) Initial project setup with sample files
```

---

## Step 5: Push Changes to GitLab

Push your local changes to the GitLab server:

```bash
git push -u origin main
```

Once the command completes, refresh your GitLab project page — you should now see your committed files online.

---

## Step 6: Modify Files and Track Changes

Let’s simulate an update.

Edit a file (using Git Bash echo for simplicity):

```bash
echo "print('This line was added later')" >> app.py
```

Check the difference:

```bash
git diff
```

Stage and commit the update:

```bash
git add app.py
git commit -m "Added a new print statement to app.py"
```

Push again:

```bash
git push
```

---

## Step 7: Create and Work with a New Branch

Branches allow you to work on new features without affecting the main branch.

Create and switch to a new branch named `feature-logging`:

```bash
git checkout -b feature-logging
```

Add a new file:

```bash
echo "print('Logging feature initialized')" > logging.py
```

Commit and push it:

```bash
git add logging.py
git commit -m "Add basic logging feature"
git push -u origin feature-logging
```

Go to your GitLab project in a browser. You’ll see a message suggesting you to create a **Merge Request (MR)**.

Click **Create Merge Request**, review the changes, and submit.

---

## Step 8: Merge and Synchronize Changes

After merging the feature branch on GitLab, synchronize your local repository:

```bash
git checkout main
git pull origin main
```

Your main branch now includes the merged changes from the feature branch.

You can safely delete the branch locally:

```bash
git branch -d feature-logging
```

---

## Step 9: Verify Repository History

Use the following command to visualize your commit history:

```bash
git log --graph --oneline --decorate --all
```

This provides a compact, readable history of your work.

---

## Step 10: Clean Up and Next Steps

You’ve now mastered the foundational Git workflow with GitLab. In the next session, you’ll learn about **collaboration workflows**, including working with multiple contributors, handling conflicts, and using GitLab Merge Requests effectively.

Before moving on, review the following checklist:

* [ ] Created and cloned a GitLab project.
* [ ] Added, committed, and pushed files.
* [ ] Created and merged a feature branch.
* [ ] Pulled updates from GitLab.

---

## Summary

In this session, you practiced:

1. Creating a GitLab repository.
2. Cloning it using SSH.
3. Managing files and commits locally.
4. Pushing and synchronizing with GitLab.
5. Using branches for isolated development.

You now have a complete working environment to begin collaborative development on GitLab from Windows.
