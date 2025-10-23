```markdown
# Day 5 — Session 1: Final Lab — Complete Workflow with Issues, Feature Branches, and Merge Requests on GitLab

---

## Objective

In this final hands-on lab, you will combine everything learned about Git and GitLab into a **complete, real-world team workflow**.  
We will focus on **feature-branch development** strictly following this process:

> **GitLab Issue → Feature Branch → Merge Request → Code Review → Merge (in GitLab)**

No direct commits to `main` or `develop` are allowed — everything flows through Merge Requests.

---

## Step 1 — Understand the GitLab Issue-Driven Workflow

### The Workflow in One Diagram:

```

┌──────────────┐        ┌────────────────┐       ┌────────────────┐       ┌────────────────┐
│  GitLab Issue│  →     │ Feature Branch │  →    │ Merge Request  │  →    │ Merge & Close  │
└──────────────┘        └────────────────┘       └────────────────┘       └────────────────┘

````

Every piece of work begins as an **Issue** in GitLab.  
Each Issue leads to a **branch**, which is implemented locally, reviewed in a **Merge Request**, and merged by GitLab’s merge pipeline.

---

## Step 2 — Create a New GitLab Issue

1. Go to your **team project** (e.g., `teamX-product-configs`).
2. Navigate to **Issues → New Issue**.
3. Fill in the form:
   - **Title:** `Add new feature toggle for beta UI`
   - **Description:**
     ```
     Implement a new feature flag in ui.json to enable or disable beta UI.
     Acceptance:
     - ui.json includes "betaUI": true|false
     - Configurable via environment
     ```
   - **Labels:** `feature`, `frontend`
   - **Assignee:** yourself

4. Click **Create Issue**.

---

## Step 3 — Create a Branch Directly from the Issue

In the Issue view, click:
> **“Create merge request” → “Create branch”**

GitLab will automatically:
- Generate a branch named:
````

issue-23-add-beta-ui-toggle

````
- Create an associated (draft) Merge Request.
- Link both together.

Alternatively, from the command line:
```bash
git fetch origin
git checkout -b issue-23-add-beta-ui-toggle origin/develop
````

---

## Step 4 — Implement the Feature

In VS Code or your preferred editor, open the project folder and edit:

```
config/ui.json
```

Add the new key:

```json
{
  "theme": "dark",
  "layout": "grid",
  "betaUI": false
}
```

Stage and commit your changes:

```bash
git add config/ui.json
git commit -m "feat(ui): add betaUI toggle for feature #23"
```

Push the branch:

```bash
git push -u origin issue-23-add-beta-ui-toggle
```

GitLab automatically updates the linked Merge Request.

---

## Step 5 — Review Your Merge Request in GitLab

Go to **Merge Requests → issue-23-add-beta-ui-toggle**.

Fill out the MR details:

* **Title:** `feat(ui): add betaUI toggle for feature #23`
* **Description:**

  ```
  Implements issue #23 — Added a new feature toggle in ui.json
  for enabling beta UI during testing.
  - Added field "betaUI"
  - Default value: false
  ```

Request a reviewer (another teammate).

---

## Step 6 — Reviewer Workflow

The reviewer opens the MR and uses:

* Inline comments for suggestions
* The “Resolve thread” button after changes are applied

If a minor fix is needed, the MR author:

```bash
# Make corrections
git add config/ui.json
git commit -m "fix(ui): set default betaUI to false"
git push
```

GitLab automatically updates the MR.

Once the reviewer is satisfied, they click **Approve**.

---

## Step 7 — Merge Through GitLab Interface

After approval and pipeline success:

* The MR author selects **“Merge when pipeline succeeds”**
* GitLab merges the MR into `develop`
* GitLab automatically **closes the linked Issue**

Verify in GitLab:

* Issue #23 is marked **Closed**
* Merge Request shows “Merged”
* Branch is automatically deleted (if the setting is enabled)

---

## Step 8 — Team Exercise: Parallel Feature Development

Each team member repeats the process with different issues:

| Issue | Branch                        | Description                     |
| ----- | ----------------------------- | ------------------------------- |
| #24   | `issue-24-update-api-timeout` | Adjust API timeout to 7s        |
| #25   | `issue-25-add-debug-flag`     | Add debug flag in app.json      |
| #26   | `issue-26-fix-color-theme`    | Correct UI theme color mismatch |

Everyone creates their branch **from `develop`**, works locally, commits changes, and creates MRs in GitLab.

After merging, the `develop` branch contains all completed features.

---

## Step 9 — Handle Merge Conflicts Between MRs

To simulate conflicts:

1. Two participants modify the same file, e.g. `config/ui.json`.

   * Alex’s branch: adds `"betaUI": true`
   * Nina’s branch: adds `"compactMode": true`

When Nina merges after Alex:

* GitLab detects a **merge conflict**.

Nina resolves it:

1. Click **“Resolve conflicts”** in the MR.
2. GitLab opens a side-by-side conflict editor:

   * Choose which lines to keep or merge manually.
3. Save resolution and click **Commit to source branch**.

After re-running pipelines and review, merge the MR.

---

## Step 10 — Release Preparation Using GitLab Interface

When all MRs are merged:

1. Navigate to **Repository → Branches**.

2. Create a new branch:

   ```
   release/v1.2.0
   ```

3. Open an Issue:

   * **Title:** “Prepare release v1.2.0”
   * **Description:**

     ```
     Finalize version 1.2.0 with all merged features.
     Steps:
     - Update version.json
     - Generate changelog
     - Tag release
     ```

4. Commit updates in `release/v1.2.0` branch:

   ```bash
   echo '{ "version": "1.2.0" }' > version.json
   git add version.json
   git commit -m "chore(release): prepare v1.2.0"
   git push -u origin release/v1.2.0
   ```

5. Create an MR from `release/v1.2.0` → `main` using GitLab.

---

## Step 11 — Tag the Release and Close the Cycle

After merging the release MR:

1. Open **Repository → Tags → New Tag**
2. Name the tag: `v1.2.0`
3. Add a message:

   ```
   Release v1.2.0
   - Added beta UI toggle
   - Updated API timeout
   - Added debug flag
   - Fixed color theme
   ```

GitLab automatically generates a Release page.

---

## Step 12 — Verify in GitLab

1. Go to **Issues → All → Closed** to confirm all issues are completed.
2. Go to **Merge Requests → Merged** to see the entire history.
3. Review **Repository → Tags** to confirm `v1.2.0` exists.
4. Use **Repository → Graph** to visualize the branching structure.

---

## Step 13 — Visualize the Complete Flow

```
[Issue #23] ─┬─> [Branch: issue-23-add-beta-ui-toggle]
              │         ↓
              │     [Commit + Push]
              │         ↓
              │     [Merge Request #45]
              │         ↓
              │     [Review + Approve]
              │         ↓
              └────> [Merged into develop] → [Release v1.2.0]
```

---

## Step 14 — Summary

**What You Practiced Today:**

* Creating branches directly from GitLab Issues.
* Maintaining strict feature branching workflow.
* Using GitLab’s MR for code review and merging.
* Resolving conflicts within GitLab’s merge editor.
* Preparing and tagging releases entirely through GitLab.

---

## Step 15 — Reflection Questions

1. How does issue-driven branching help maintain project traceability?
2. What are the advantages of merging only through GitLab instead of the CLI?
3. How can teams improve MR descriptions to speed up reviews?
4. What could be automated next (naming validation, changelog generation, etc.)?

---

## Visual References

| Concept                      | Image                                   |
| ---------------------------- | --------------------------------------- |
| Issue → Branch → MR Workflow | `images/gitlab_issue_to_mr_flow.png`    |
| GitLab MR Review View        | `images/gitlab_mr_review_view.png`      |
| Conflict Resolution UI       | `images/gitlab_conflict_resolution.png` |
| Release Tagging in GitLab    | `images/gitlab_release_tagging.png`     |
| Branch Visualization         | `images/gitlab_branch_graph.png`        |

```
```
