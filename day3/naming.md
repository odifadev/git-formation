```markdown
# Day 3 — Special Lab: Git Naming Conventions & Commit Discipline

---

## Objective

By the end of this lab, learners will:

- Understand **Git naming conventions** for branches, commits, and tags.
- Learn **why naming consistency** matters in collaboration.
- Practice **creating branches and commits** that follow professional naming standards.
- Develop habits that make team collaboration easier and cleaner.

This lab focuses entirely on **naming discipline**, a crucial skill in every real-world Git and GitLab workflow.

---

## Step 1 — Why Naming Conventions Matter

Before touching Git commands, let’s understand the *why*:

- Names communicate **purpose and context**.
- Clear naming helps teammates identify changes quickly.
- Standardized names allow automation (CI/CD, scripts, etc.) to recognize patterns.

Bad naming examples:
```

branch1
fix
stuff
temp-change

```

Good naming examples:
```

feature/add-login-api
bugfix/fix-user-auth
hotfix/rollback-payment-endpoint

````

---

## Step 2 — Standard Branch Naming Conventions

In professional Git workflows, branch names follow a **category/purpose-description** format.

| Category | Prefix | Example | Use Case |
|-----------|---------|----------|-----------|
| Feature | `feature/` | `feature/add-login-api` | New feature or module |
| Bug Fix | `bugfix/` | `bugfix/fix-login-error` | Non-critical bug fix |
| Hotfix | `hotfix/` | `hotfix/fix-production-crash` | Urgent production patch |
| Release | `release/` | `release/v1.0.0` | Pre-release or version prep |
| Experiment | `experiment/` | `experiment/test-new-ui` | Experimental work |
| Chore | `chore/` | `chore/update-dependencies` | Maintenance or non-functional updates |

---

## Step 3 — Set Up a Practice Repository

If you already have one, use it; otherwise:

```bash
git clone git@gitlab.com:yourusername/git-naming-lab.git
cd git-naming-lab
````

Ensure your main branch is up-to-date:

```bash
git checkout main
git pull origin main
```

---

## Step 4 — Create Practice Branches

### Example 1: Feature branch

```bash
git checkout -b feature/add-user-registration
echo '{"feature": "user registration"}' > user_registration.json
git add user_registration.json
git commit -m "feat(user): add user registration module"
git push -u origin feature/add-user-registration
```

### Example 2: Bugfix branch

```bash
git checkout main
git checkout -b bugfix/fix-login-timeout
echo '{"bugfix": "login timeout issue fixed"}' > bugfix_login.json
git add bugfix_login.json
git commit -m "fix(auth): resolve login timeout under slow network"
git push -u origin bugfix/fix-login-timeout
```

### Example 3: Chore branch

```bash
git checkout main
git checkout -b chore/update-readme
echo "# Updated documentation" >> README.md
git add README.md
git commit -m "chore(docs): update project documentation for setup"
git push -u origin chore/update-readme
```

---

## Step 5 — Standard Commit Message Structure

Professional teams use **structured commit messages** to keep history readable.

**Format:**

```
<type>(<scope>): <short description>
```

### Example Types

| Type     | Description            | Example                                     |
| -------- | ---------------------- | ------------------------------------------- |
| feat     | A new feature          | `feat(api): add user login endpoint`        |
| fix      | A bug fix              | `fix(ui): correct button alignment`         |
| docs     | Documentation changes  | `docs(readme): add API usage section`       |
| style    | Code style changes     | `style(css): format dashboard layout`       |
| refactor | Code refactor          | `refactor(core): simplify validation logic` |
| test     | Adding or fixing tests | `test(auth): add login failure test cases`  |
| chore    | Maintenance            | `chore(deps): update dependencies`          |

---

## Step 6 — Commit Naming Exercises

Run through several naming drills.

### Exercise 1

Bad:

```bash
git commit -m "added something"
```

Good:

```bash
git commit -m "feat(reports): add JSON export functionality"
```

### Exercise 2

Bad:

```bash
git commit -m "fixes"
```

Good:

```bash
git commit -m "fix(user): correct password reset link"
```

### Exercise 3

Bad:

```bash
git commit -m "docs"
```

Good:

```bash
git commit -m "docs(README): clarify installation instructions"
```

---

## Step 7 — Tag Naming Conventions

Tag names follow **semantic versioning** for clarity.

| Tag Type    | Example         | Meaning                           |
| ----------- | --------------- | --------------------------------- |
| Major       | `v1.0.0`        | Major release                     |
| Minor       | `v1.1.0`        | New features, no breaking changes |
| Patch       | `v1.1.1`        | Small fixes, no new features      |
| Pre-release | `v2.0.0-beta`   | Testing release                   |
| Hotfix      | `v1.0.1-hotfix` | Urgent production fix             |

Create a tag:

```bash
git tag -a v1.0.0 -m "Initial stable release"
git push origin v1.0.0
```

---

## Step 8 — Combine It All in a Workflow

Let’s simulate a full naming cycle.

### Step 8.1 — Create feature branch

```bash
git checkout -b feature/add-payment-api
```

Add content:

```bash
echo '{"feature": "payment gateway integration"}' > payment.json
git add payment.json
```

Commit with proper naming:

```bash
git commit -m "feat(payment): integrate payment gateway API"
git push -u origin feature/add-payment-api
```

### Step 8.2 — Create merge request in GitLab

Title:

```
feat(payment): integrate payment gateway API
```

Description:

```
- Added new payment.json module
- Implements basic transaction flow
- Related issue: #15
```

---

## Step 9 — Naming for Merge Requests and Issues

### Merge Request Titles

Use the same structured language:

```
feat(user): implement user settings page
fix(auth): correct session timeout handling
chore(build): update npm dependencies
```

### GitLab Issues

Issue titles should also reflect type and purpose:

```
[Feature] Implement password reset flow
[Bug] Dashboard not loading on Safari
[Chore] Update CI/CD runner version
```

---

## Step 10 — Naming Consistency Drill

Perform this short exercise:

| Action         | Bad Example    | Good Example                              |
| -------------- | -------------- | ----------------------------------------- |
| Branch Name    | `login`        | `feature/add-login-form`                  |
| Commit Message | `added fixes`  | `fix(api): correct user token refresh`    |
| MR Title       | `change stuff` | `refactor(core): optimize query handling` |
| Tag            | `release1`     | `v1.2.0`                                  |
| File Name      | `temp.txt`     | `user_profile_schema.json`                |

---

## Step 11 — Enforcing Naming Rules (Optional)

For teams that want consistency, GitLab allows **commit message and branch name rules** in settings or CI pipelines.

For example, `.gitlab-ci.yml` validation step:

```yaml
validate_branch:
  script:
    - |
      if [[ ! "$CI_COMMIT_REF_NAME" =~ ^(feature|bugfix|hotfix|chore|release)\/[a-z0-9._-]+$ ]]; then
        echo "Invalid branch name format!"
        exit 1
      fi
```

---

## Step 12 — Cleanup and Reflection

After practice:

```bash
git checkout main
git branch -D feature/add-user-registration
git branch -D bugfix/fix-login-timeout
git branch -D chore/update-readme
git branch -D feature/add-payment-api
git fetch --prune
```

### Reflect

1. Which naming convention did you find hardest to follow?
2. Why do teams adopt semantic commit messages?
3. How do branch and commit naming conventions improve team collaboration?

---

## Visual Aids

| Concept                       | Image                                     |
| ----------------------------- | ----------------------------------------- |
| Branch naming hierarchy       | `images/git_branch_naming_hierarchy.png`  |
| Commit message structure      | `images/git_commit_message_structure.png` |
| Semantic version tags         | `images/git_semantic_versioning.png`      |
| Naming consistency workflow   | `images/git_naming_workflow.png`          |
| MR and issue naming alignment | `images/git_mr_issue_naming.png`          |

