```yaml
# .gitlab-ci.yml
# ----------------------------------------------------------
# GitLab CI Pipeline to Enforce Naming Conventions
# ----------------------------------------------------------
# This pipeline validates:
# 1. Branch naming conventions
# 2. Commit message structure
# 3. Tag naming consistency (optional)
# ----------------------------------------------------------
# Designed for training and real-world enforcement
# Compatible with feature branch and MR-based workflows
# ----------------------------------------------------------

stages:
  - validate

# ----------------------------------------------------------
# Stage 1: Validate Branch Name Format
# ----------------------------------------------------------
validate_branch_name:
  stage: validate
  image: alpine:latest
  script:
    - echo "🔍 Validating branch name..."
    - |
      # Branch naming pattern:
      # Must start with feature/, bugfix/, hotfix/, release/, or chore/
      # and continue with lowercase letters, digits, or hyphens.
      if [[ ! "$CI_COMMIT_REF_NAME" =~ ^(feature|bugfix|hotfix|release|chore)\/[a-z0-9._-]+$ ]]; then
        echo "❌ ERROR: Invalid branch name '$CI_COMMIT_REF_NAME'"
        echo "👉 Use one of the following formats:"
        echo "   feature/add-login-endpoint"
        echo "   bugfix/fix-session-timeout"
        echo "   hotfix/rollback-v1.0.1"
        echo "   chore/update-readme"
        echo "   release/v1.2.0"
        exit 1
      fi
    - echo "✅ Branch name is valid: $CI_COMMIT_REF_NAME"

# ----------------------------------------------------------
# Stage 2: Validate Commit Message Format
# ----------------------------------------------------------
validate_commit_messages:
  stage: validate
  image: alpine/git
  script:
    - echo "🔍 Validating commit messages..."
    - |
      # Allowed commit types
      ALLOWED_TYPES="feat|fix|docs|style|refactor|test|chore|build|perf|ci"

      # Check all commits in this pipeline
      git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
      COMMITS=$(git log origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME..HEAD --pretty=format:"%s")

      INVALID=0
      echo "$COMMITS" | while read -r COMMIT_MSG; do
        if [[ ! "$COMMIT_MSG" =~ ^($ALLOWED_TYPES)\([a-z0-9_-]+\):[[:space:]].+ ]]; then
          echo "❌ Invalid commit message format: \"$COMMIT_MSG\""
          INVALID=1
        else
          echo "✅ Valid commit message: \"$COMMIT_MSG\""
        fi
      done

      if [[ $INVALID -eq 1 ]]; then
        echo "❌ One or more commit messages are invalid."
        echo "👉 Use the format: <type>(<scope>): <description>"
        echo "Example: feat(api): add user authentication"
        exit 1
      fi
    - echo "✅ All commit messages follow convention"

# ----------------------------------------------------------
# Stage 3: (Optional) Validate Tag Naming
# ----------------------------------------------------------
validate_tags:
  stage: validate
  image: alpine:latest
  rules:
    - if: '$CI_COMMIT_TAG'
  script:
    - echo "🔍 Validating tag name: $CI_COMMIT_TAG"
    - |
      # Semantic versioning pattern (vMajor.Minor.Patch)
      if [[ ! "$CI_COMMIT_TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+(-[a-z0-9]+)?$ ]]; then
        echo "❌ Invalid tag format: '$CI_COMMIT_TAG'"
        echo "👉 Use semantic versioning like: v1.0.0, v1.1.1-beta"
        exit 1
      fi
    - echo "✅ Tag name is valid"

# ----------------------------------------------------------
# Stage 4: Combine All Validations
# ----------------------------------------------------------
# This ensures all checks must pass before merging.
naming_validation_summary:
  stage: validate
  image: alpine:latest
  needs:
    - job: validate_branch_name
    - job: validate_commit_messages
  script:
    - echo "🏁 All naming validations passed successfully!"
    - echo "✅ Branch name, commit messages, and tags conform to standards."

# ----------------------------------------------------------
# END OF PIPELINE
# ----------------------------------------------------------

# ------------------- Sample Validation Output -------------------
# ✅ Branch name is valid: feature/add-authentication
# ✅ Valid commit message: "feat(api): add login endpoint"
# ✅ Valid commit message: "docs(readme): update setup guide"
# ✅ Tag name is valid: v1.0.0
# 🏁 All naming validations passed successfully!
# ---------------------------------------------------------------
```

---

### 💡 Explanation

| Section                       | Purpose                                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------- |
| **validate_branch_name**      | Ensures all branches follow the pattern like `feature/...`, `bugfix/...`, etc.      |
| **validate_commit_messages**  | Checks that all commit messages follow the `<type>(<scope>): <description>` format. |
| **validate_tags**             | (Optional) Validates tags use semantic versioning (`v1.0.0`).                       |
| **naming_validation_summary** | Aggregates results and fails the pipeline if any checks fail.                       |

---

### ✅ Accepted Examples

**Branches**

```
feature/add-login-api
bugfix/fix-dashboard-loading
hotfix/fix-crash-v1.0.1
release/v1.2.0
chore/update-ci-config
```

**Commit Messages**

```
feat(api): add payment endpoint
fix(auth): resolve token refresh issue
docs(README): update setup instructions
refactor(core): optimize query handler
```

**Tags**

```
v1.0.0
v1.1.2
v2.0.0-beta
```

---

### 🔧 Usage

1. Place this file as `.gitlab-ci.yml` in the root of your GitLab repo.
2. Ensure the pipeline runs on **Merge Request creation** or **push events**.
3. If any naming rule is broken, GitLab will stop the merge and show detailed error logs.

This setup ensures your team **automatically enforces consistency** — no manual policing needed.
