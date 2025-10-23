````markdown
# Git & GitLab Knowledge Check — Quizzes and Opening Discussion Prompts

These exercises are designed to help participants **test their understanding**, **apply practical concepts**, and **initiate meaningful discussions** on Git and GitLab collaboration practices.  
They are structured progressively — from basics to advanced workflows — and can be used for classroom discussion, self-assessment, or group challenges.

---

## 🧭 Opening Discussion Prompts

Use these to start interactive sessions and gauge understanding.

### 1. Conceptual Understanding
- What is the difference between Git and GitLab?
- Why do we use version control systems in software projects?
- What problems does Git solve compared to manual file management?
- Why do we prefer branching over working directly on the `main` branch?
- How does Git ensure every change is traceable and reversible?

### 2. Collaboration Perspective
- What’s the benefit of linking Issues → Merge Requests → Merges?
- How does GitLab help teams collaborate asynchronously?
- Why is it important to use meaningful commit messages?
- What’s the impact of poor naming conventions on collaboration?

### 3. Real-World Situations
- A teammate overwrote your code — what can you do to recover it?
- Two developers worked on the same file. How do you handle the conflict?
- Your production branch was broken — what’s your rollback strategy?
- What would happen if we all pushed directly to `main`?

---

## 🧩 Quiz 1 — Git Basics

**1.** What command initializes a new Git repository in your local directory?  
a) `git start`  
b) `git new`  
c) `git init`  
d) `git create`

**2.** Which of the following commands saves changes to the local repository?  
a) `git push`  
b) `git commit`  
c) `git stage`  
d) `git upload`

**3.** What command displays the state of your working directory and staging area?  
a) `git diff`  
b) `git check`  
c) `git status`  
d) `git verify`

**4.** Which file is not tracked by Git until added?  
a) Staged file  
b) Committed file  
c) Untracked file  
d) Unmerged file

**5.** What is the `.git` folder used for?  
a) To store user configuration only  
b) To save large binary files  
c) To store the entire repository’s history and metadata  
d) To keep temporary build files

---

## 🧠 Quiz 2 — Branching and Workflow

**1.** Which command creates and switches to a new branch?  
a) `git switch new-branch`  
b) `git checkout -b new-branch`  
c) `git create branch new-branch`  
d) `git branch new-branch && git move new-branch`

**2.** After creating a new branch locally, what should you do before pushing your first commit?  
a) Set upstream tracking using `git push -u origin <branch>`  
b) Delete the branch  
c) Rebase main  
d) Run `git revert`

**3.** What’s the difference between `git merge` and `git rebase`?  
- **Merge:**  
- **Rebase:**  

**4.** When would you prefer to use a rebase instead of a merge?  
- Example situation: _______________________________________

**5.** What is the danger of force-pushing (`git push --force`)?  
- ___________________________________________

---

## 🧪 Quiz 3 — Collaboration with GitLab

**1.** What is the recommended workflow order in GitLab?  
a) MR → Issue → Merge → Tag  
b) Issue → Branch → Commit → MR → Merge  
c) Commit → Tag → Issue → MR  
d) Branch → Merge → Commit → Issue

**2.** How can you link a Merge Request to a GitLab issue automatically?  
a) Include the issue ID in the branch name  
b) Use keywords like `Closes #45` in your MR description  
c) Use `git link` command  
d) Use tags only

**3.** What happens when a Merge Request is approved and merged into `main`?  
- The feature branch is _______  
- The linked issue is _______  

**4.** Why should every team member pull from `main` before starting a new branch?

**5.** How can GitLab’s “Protected Branches” feature help maintain code quality?

---

## ⚙️ Quiz 4 — Undo, Reset, and Recovery

**1.** Which command creates a new commit that undoes changes from an earlier commit?  
a) `git undo`  
b) `git reset`  
c) `git revert`  
d) `git roll`

**2.** What is the purpose of `git reflog`?  
a) To list all remote branches  
b) To display HEAD’s movement history  
c) To clean old commits  
d) To view staging area

**3.** You accidentally deleted a local branch — how can you recover it?  
- ___________________________________________

**4.** Which `reset` option preserves your changes in the working directory?  
a) `--soft`  
b) `--hard`  
c) `--mixed`  
d) `--keep`

**5.** What’s the safest way to undo a public commit already pushed to `main`?

---

## 🚀 Quiz 5 — Tags, Releases, and CI/CD

**1.** What’s the purpose of tags in Git?  
- ___________________________________________

**2.** What’s the difference between lightweight and annotated tags?  
- ___________________________________________

**3.** How do you create a tag with a message and push it to GitLab?  
```bash
# Fill in the missing parts
git tag ___ ___ -m "Version 1.0.0"
git push origin ___
````

**4.** What GitLab feature is used to create official downloadable versions?
a) Pipelines
b) Releases
c) Issues
d) Boards

**5.** How could a CI job help enforce commit message conventions?

---

## 🧮 Quiz 6 — Naming Conventions and Commit Practices

**1.** Which of the following is a good branch name?
a) `newbranch`
b) `feature/fixbug`
c) `feature/123-user-login`
d) `main`

**2.** Which commit message follows the Conventional Commits format?
a) `Updated stuff`
b) `fix: corrected timeout logic in API`
c) `Bug fixed`
d) `Hotfix patch`

**3.** What does the prefix `feat:` indicate in a commit message?

* ---

**4.** Why is consistent naming important for automation (CI/CD)?

* ---

**5.** What could be the result of inconsistent branch naming in a large team?

---

## 🧩 Scenario Challenge — Full Workflow Simulation

Walk through this scenario step-by-step to test full GitLab workflow comprehension.

### Situation

You are assigned a new feature (Issue #72: “Add user preference JSON support”).

### Tasks

1. Clone the project from GitLab.
2. Create a new branch:

   ```bash
   git checkout -b feature/72-user-preferences
   ```
3. Make a commit with proper convention:

   ```bash
   git add user/preferences.json
   git commit -m "feat(preferences): add JSON config for user settings"
   ```
4. Push to remote and create a Merge Request linked to Issue #72.
5. A teammate reviews and requests changes → fix and push again.
6. Merge MR in GitLab, auto-closing the issue.
7. Tag release as `v2.0.0-preferences`.
8. Create a Release entry in GitLab with changelog.

**Question:**
What Git and GitLab features were used throughout this flow?
List them in order.

---

## 💬 Group Discussion Topics

* What are some real-world examples where branching strategies improved teamwork?
* How do you balance “commit often” vs. “commit meaningful”?
* What’s the impact of skipping reviews in Merge Requests?
* What are the pros and cons of rebasing instead of merging in team environments?
* When should tags and releases be automated versus manually created?
* How does enforcing naming conventions improve collaboration at scale?
* Which GitLab features have been the most beneficial in your experience so far?

---

## 🧠 Advanced Reflection Questions

* What’s the difference between *resetting history* and *reverting commits*?
* How does GitLab’s merge approval process relate to Git’s distributed nature?
* In what cases would you use `cherry-pick` over merging or rebasing?
* How do tags contribute to project traceability and release governance?
* Why should a team always start from GitLab Issues instead of creating local branches directly?

---

## ✅ Final Review Activity

**Goal:** Build your own mental model of Git workflow.

Draw (on paper or a whiteboard) the lifecycle of:

1. Creating a new Issue → Branch → Commits → Merge Request → Merge → Tag → Release
2. Label each step with the corresponding Git and GitLab command or feature.

Discuss your diagram with your peers or team — refine your understanding together.

---

**End of Quiz & Discussion Reference**

```
```
