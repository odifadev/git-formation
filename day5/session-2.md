# Day 5 — Session 2: Advanced Collaboration with Issue-Driven Workflow and Merge Request Strategy

---

## Objective

In this session, we will take the issue-driven GitLab workflow from Session 1 and deepen your understanding through **advanced collaboration techniques**.  
You will handle multiple branches, chained merge requests, multi-assignee issues, advanced conflict resolution, and controlled release merging — all while adhering to strict naming and commit standards.

This session simulates a **real production sprint** where many developers work in parallel on related features.

---

## Step 1 — Sprint Setup: Shared Backlog of Issues

The instructor or team lead will create a sprint board in GitLab with the following Issues:

| ID | Title | Description | Labels |
|----|--------|--------------|---------|
| #31 | Add localization support | Add translation keys to `ui.json` | feature, ui |
| #32 | Add API pagination | Add `"pageSize": 20` to `api.json` | feature, backend |
| #33 | Update logging format | Add `"format": "json"` to `app.json` | improvement, core |
| #34 | Fix inconsistent timeout | Ensure all services use `"timeout": 5000` | fix, backend |

Each participant will be assigned one or more issues.

---

## Step 2 — Create Branches from Issues

Every Issue becomes a branch created directly from GitLab.

Example for Issue #32:
1. Open Issue #32.
2. Click **“Create merge request” → “Create branch”**.
3. GitLab generates:
```

issue-32-add-api-pagination

````
4. Confirm that a **draft MR** is also created and linked.

You can verify locally:
```bash
git fetch origin
git checkout -b issue-32-add-api-pagination origin/develop
````

---

## Step 3 — Implement Your Change

Open your assigned file and make the required edits.

Example for #32:
Edit `config/api.json`:

```json
{
  "endpoint": "https://api.example.com",
  "version": "1.1.0",
  "enabled": true,
  "timeout": 5000,
  "pageSize": 20
}
```

Stage, commit, and push:

```bash
git add config/api.json
git commit -m "feat(api): add pagination support (closes #32)"
git push
```

---

## Step 4 — Collaborate on Related Features

Some issues are interdependent.
For example:

* #31 (Localization) modifies `ui.json`
* #34 (Timeout) modifies multiple files including `api.json`

To coordinate:

1. Communicate through the **GitLab issue comments**.
2. Use **“Assign to multiple users”** for shared issues.
3. Create **chained MRs** where one MR depends on another.

Example:

```
MR#88 (issue-34) depends on MR#87 (issue-32)
```

Set this by commenting in MR#88:

```
Depends on !87
```

GitLab will automatically visualize this dependency chain.

---

## Step 5 — Multi-Developer Conflict Scenario

To simulate collaboration stress:

1. Two people work on the same section of `config/api.json`:

   **Developer A:**

   ```json
   { "timeout": 6000 }
   ```

   Commit message:

   ```
   fix(api): increase timeout for heavy operations
   ```

   **Developer B:**

   ```json
   { "timeout": 4000 }
   ```

   Commit message:

   ```
   fix(api): reduce timeout for lightweight calls
   ```

2. Developer A’s MR is merged first.

3. Developer B’s MR now shows:

   ```
   Conflicts detected in config/api.json
   ```

---

## Step 6 — Resolving Conflicts via GitLab Web IDE

1. In Developer B’s MR, click **“Resolve conflicts”**.
2. GitLab opens the conflict editor showing both versions.
3. Choose **“Edit inline”** and merge manually:

   ```json
   { "timeout": 5000 }
   ```

   Add a note explaining the decision.
4. Commit the resolution:

   * GitLab creates a new merge commit automatically.
   * The pipeline runs again.
5. Reviewer verifies and approves the MR.

---

## Step 7 — Merge Request Review Best Practices

In your MR:

* **Title:** concise and conventional commit style.

  ```
  feat(ui): add localization keys (closes #31)
  ```
* **Description:**

  * Include “Closes #issue-number”
  * Provide test steps or screenshots if applicable.
* **Labels:** `feature`, `review`, `frontend`
* **Reviewer:** at least one teammate.

During review:

* Comment inline using “Start review”.
* Use **“Resolve Thread”** after discussions are settled.
* Approve when ready.

---

## Step 8 — Merging Rules and Merge Strategies

### GitLab Merge Strategies:

| Strategy             | Description                   | Recommended For        |
| -------------------- | ----------------------------- | ---------------------- |
| **Merge Commit**     | Keeps full history            | Default, safe option   |
| **Squash and Merge** | Combines all commits into one | Cleanup before release |
| **Rebase and Merge** | Linear history, advanced use  | Experienced teams only |

For this workshop, use **“Squash and Merge”** for clean commit history.

Enable it in project settings:

> Settings → General → Merge Requests → “Squash commits when merging”

---

## Step 9 — Validating Branch Naming and Commit Messages

Ensure your MR follows conventions:

* **Branch Name:**
  `issue-<number>-<short-description>`

  ```
  issue-32-add-api-pagination
  ```
* **Commit Message:**

  ```
  <type>(scope): <description> (closes #<issue>)
  ```

  Example:

  ```
  feat(api): add pagination support (closes #32)
  ```

If your project includes CI naming validation (from previous sessions), GitLab will block invalid commits.

---

## Step 10 — Group Testing and Integration in `develop`

Once all feature branches are merged:

```bash
git checkout develop
git pull origin develop
```

List all merged branches:

```bash
git branch -r --merged origin/develop
```

Review combined commits:

```bash
git log --oneline --decorate --graph origin/main..origin/develop
```

Example output:

```
* feat(api): add pagination support (closes #32)
* feat(ui): add localization keys (closes #31)
* fix(core): normalize timeout values (closes #34)
```

---

## Step 11 — Creating a Release Issue and Branch

1. In GitLab → Issues → New Issue:

   * **Title:** “Prepare release v1.3.0”
   * **Description:**

     ```
     Merge latest features into main branch for release v1.3.0
     - Includes Issues #31–#34
     ```
   * **Labels:** `release`

2. From the issue, create a branch:

   ```
   issue-35-prepare-release-v1.3.0
   ```

3. Locally:

   ```bash
   git fetch origin
   git checkout -b issue-35-prepare-release-v1.3.0 origin/develop
   ```

4. Update version file:

   ```bash
   echo '{ "version": "1.3.0" }' > version.json
   git add version.json
   git commit -m "chore(release): prepare v1.3.0 (closes #35)"
   git push -u origin issue-35-prepare-release-v1.3.0
   ```

5. Create MR: `issue-35-prepare-release-v1.3.0 → main`.

---

## Step 12 — Tagging and Announcing the Release

Once MR is merged:

* Open **Repository → Tags → New Tag**
* Tag name: `v1.3.0`
* Release note:

  ```
  Release v1.3.0
  - Added localization keys (issue #31)
  - Added API pagination (issue #32)
  - Updated logging format (issue #33)
  - Fixed inconsistent timeouts (issue #34)
  ```
* Click **Create Tag and Release**.

---

## Step 13 — Automation and MR Pipelines (Optional Advanced)

Optionally, your `.gitlab-ci.yml` can validate MRs:

```yaml
stages:
  - lint

validate_naming:
  stage: lint
  script:
    - echo "Checking branch and commit naming..."
    - |
      if [[ ! "$CI_COMMIT_REF_NAME" =~ ^issue-[0-9]+-[a-z0-9-]+$ ]]; then
        echo "Invalid branch name: $CI_COMMIT_REF_NAME"
        exit 1
      fi
    - git log -1 --pretty=%s | grep -E "^(feat|fix|chore|docs|refactor|test)\(.*\):"
  only:
    - merge_requests
```

This ensures consistency across all MRs automatically.

---

## Step 14 — Final Verification

In GitLab:

1. **Issues → Closed**: verify #31–#35 are closed.
2. **Merge Requests → Merged**: confirm all MRs are merged.
3. **Repository → Graph**: visualize the release history.
4. **Repository → Tags**: confirm `v1.3.0` is present.
5. **Pipeline → Passed**: ensure CI validation succeeded.

---

## Step 15 — Retrospective Discussion

**Questions for the Team:**

1. What worked best in your collaboration?
2. How did starting from Issues improve visibility?
3. What were the biggest merge challenges?
4. Should the team use merge commits, squash, or rebase for production?
5. How would you automate versioning and changelog creation?

---

## Visual References

| Concept                               | Image                                    |
| ------------------------------------- | ---------------------------------------- |
| GitLab Issue Board with Active Sprint | `images/gitlab_sprint_board.png`         |
| Issue-to-Branch MR Workflow           | `images/gitlab_issue_to_branch_mr.png`   |
| Conflict Resolution Interface         | `images/gitlab_conflict_web_editor.png`  |
| Squash Merge Option                   | `images/gitlab_squash_merge_option.png`  |
| Tagging and Release Screen            | `images/gitlab_tag_release_page.png`     |
| Repository Graph Visualization        | `images/gitlab_branch_graph_release.png` |

---

```
```
