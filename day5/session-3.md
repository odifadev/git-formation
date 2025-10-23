# Day 5 — Session 3: Rollbacks, Resets, Tags, Releases, and Key GitLab Features

---

## Objective

This final session focuses on **safe recovery, controlled resets, tagging best practices, and GitLab release management**.  
By the end, you’ll understand how to recover from mistakes, manage releases properly, and leverage GitLab’s most important built-in features for professional Git workflows.

---

## Step 1 — Understanding the Need for Rollbacks

When collaborating in teams, mistakes happen:
- Wrong commit merged into `main`
- Broken configuration deployed
- Incorrect version tags created

Git’s rollback mechanisms help revert safely **without losing history**.

---

## Step 2 — Review of Key Concepts

| Concept | Purpose | Common Command |
|----------|----------|----------------|
| **Reset** | Move HEAD to a previous commit (local only) | `git reset` |
| **Revert** | Undo a specific commit by creating a new one | `git revert` |
| **Tag** | Mark a specific commit (usually a release) | `git tag` |
| **Release** | GitLab feature to describe tagged versions | Managed in GitLab UI |

---

## Step 3 — Scenario: Reverting a Faulty Commit

1. Simulate a bad commit:
   ```bash
   echo "{ bad: true }" > config/app.json
   git add config/app.json
   git commit -m "fix(app): broken JSON format"
   git push
````

2. Realize the error — team reports broken pipeline.

3. Identify the commit:

   ```bash
   git log --oneline
   ```

   Example output:

   ```
   2f9c8b7 fix(app): broken JSON format
   e3b1a92 feat(app): add logging
   ```

4. Revert safely:

   ```bash
   git revert 2f9c8b7
   ```

   This creates a new commit that undoes the bad one.

5. Push the revert:

   ```bash
   git push origin HEAD
   ```

6. Verify the revert in GitLab:

   * Open the **Commit** tab → you’ll see a new commit with message:

     ```
     Revert "fix(app): broken JSON format"
     ```

---

## Step 4 — Using `git reset` for Local Rollbacks

`git reset` is **local only** — ideal for undoing mistakes before pushing.

### Example 1: Undo last commit but keep changes staged

```bash
git reset --soft HEAD~1
```

### Example 2: Undo last commit and unstage changes

```bash
git reset --mixed HEAD~1
```

### Example 3: Undo last commit and discard changes permanently

```bash
git reset --hard HEAD~1
```

### Example 4: Reset to a specific commit

```bash
git reset --hard e3b1a92
```

**Warning:** Avoid `--hard` on shared branches. It rewrites history.

---

## Step 5 — Restoring Lost Work with Reflog

If you reset accidentally:

```bash
git reflog
```

Example output:

```
e3b1a92 HEAD@{0}: reset: moving to e3b1a92
2f9c8b7 HEAD@{1}: commit: fix(app): broken JSON format
```

Recover the lost commit:

```bash
git checkout -b restore-fix 2f9c8b7
```

---

## Step 6 — Tagging and Release Versioning

Tags represent stable points in your repo — e.g., releases, milestones.

### Create a Tag Locally

```bash
git tag -a v1.4.0 -m "Release version 1.4.0"
```

### Push to GitLab

```bash
git push origin v1.4.0
```

### List Tags

```bash
git tag --list
```

### Delete a Tag

```bash
git tag -d v1.4.0
git push origin :refs/tags/v1.4.0
```

---

## Step 7 — Create a Release from a Tag in GitLab

1. Go to **Repository → Tags**
2. Click **New Tag**
3. Name: `v1.4.0`
4. Target: select latest commit on `main`
5. Add **Release Notes**:

   ```
   ## v1.4.0 (2025-10-19)
   - Added new localization support
   - Fixed API timeout
   - Improved configuration consistency
   ```
6. Click **Create Tag and Release**

GitLab now creates:

* A **release artifact**
* A **downloadable snapshot (ZIP/TAR)**
* A visible **changelog entry**

---

## Step 8 — Automating Version Tagging via GitLab CI/CD

Example `.gitlab-ci.yml` snippet to auto-tag versions:

```yaml
stages:
  - version

auto_tag_release:
  stage: version
  script:
    - echo "Auto-tagging version..."
    - VERSION=$(date +%Y.%m.%d.%H%M)
    - git tag -a "v${VERSION}" -m "Automated release ${VERSION}"
    - git push origin "v${VERSION}"
  only:
    - main
```

This creates time-based tags for each successful main branch merge.

---

## Step 9 — Rolling Back to a Previous Release

### Step 9.1: Checkout an Old Tag

```bash
git fetch --tags
git checkout v1.3.0
```

### Step 9.2: Hotfix from Old Tag

```bash
git checkout -b hotfix/1.3.1
# Apply fix
git add .
git commit -m "fix(core): resolve regression in v1.3.0"
git push -u origin hotfix/1.3.1
```

### Step 9.3: Merge Hotfix Back to `main`

In GitLab:

1. Create MR → target `main`
2. Review and merge
3. Tag as `v1.3.1`

---

## Step 10 — Using GitLab’s Key Repository Features

### 1. **Protected Branches**

* Prevent direct pushes to `main` or `develop`.
* Require MRs and approvals.
* Path: `Settings → Repository → Protected Branches`

### 2. **Approval Rules**

* Require specific team members to approve MRs.
* Example: at least 1 backend and 1 frontend reviewer.

### 3. **CODEOWNERS File**

```
api/* @backend-team
ui/* @frontend-team
```

GitLab auto-requests the right reviewers.

### 4. **Pipeline Status Badges**

Display build status in README:

```markdown
![pipeline status](https://gitlab.com/<user>/<repo>/badges/main/pipeline.svg)
```

### 5. **GitLab Releases Page**

* Summarizes tagged versions.
* Provides changelog and binary attachments.
* Accessible via `Project → Deploy → Releases`.

### 6. **Group-Level Analytics**

* View contribution graphs and MR statistics.
* Path: `Analytics → Repository → Contribution Analytics`

### 7. **Blame View**

* Identify who modified each line.
* Click “Blame” on a file in GitLab’s file view.

---

## Step 11 — Example Rollback Workflow (Full Scenario)

### Situation:

A faulty MR (`issue-41`) introduces a configuration error merged into `main`.

### Steps:

1. Identify the bad commit:

   ```bash
   git log --oneline main | head -5
   ```

   Output:

   ```
   c8f7a9b fix(config): wrong environment variable
   ...
   ```

2. Create a revert branch:

   ```bash
   git checkout -b revert-issue-41
   git revert c8f7a9b
   git push origin revert-issue-41
   ```

3. Open a new MR:
   `revert-issue-41 → main`
   Add title:

   ```
   revert(config): rollback issue-41 bad configuration
   ```

4. Review, approve, and merge the MR.

5. Tag as `v1.4.1-hotfix`.

---

## Step 12 — Best Practices for Rollbacks and Releases

| Category              | Best Practice                                            |
| --------------------- | -------------------------------------------------------- |
| **Rollback**          | Use `git revert` for public history. Avoid force pushes. |
| **Reset**             | Use locally for draft commits only.                      |
| **Tags**              | Annotated tags only (`-a` flag).                         |
| **Release Notes**     | Always document what changed and why.                    |
| **CI/CD Integration** | Automate tag creation and version validation.            |
| **Branch Policy**     | Protect `main`, require MR + approvals.                  |
| **Visibility**        | Use Issues and linked MRs for all changes.               |

---

## Step 13 — Visual Reference Guide

| Concept                        | Image                                |
| ------------------------------ | ------------------------------------ |
| Revert Workflow                | `images/git_revert_flow.png`         |
| Reset and Reflog Recovery      | `images/git_reset_reflog.png`        |
| Tagging and Releases in GitLab | `images/gitlab_tag_release.png`      |
| Protected Branch and Approvals | `images/gitlab_protected_branch.png` |
| CODEOWNERS Workflow            | `images/gitlab_codeowners.png`       |
| CI/CD Tag Automation           | `images/gitlab_auto_tag.png`         |

---

## Step 14 — Practice Exercise

1. Create a bad commit intentionally on a feature branch.
2. Revert it using `git revert`.
3. Push and create MR to main.
4. Tag the merge result as `v2.0.0-beta`.
5. Create a release with changelog and attach your build file (any `.json` or `.zip`).

---

## Step 15 — Summary

In this session, you mastered:

* Rollback methods (`reset`, `revert`, `reflog`)
* Versioning with `tags` and releases
* GitLab repository controls (approvals, protections)
* Automation for consistency and traceability

You now have a complete **end-to-end Git and GitLab skillset** — from initializing repositories to managing real-world releases with confidence and precision.

```
```
