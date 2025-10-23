# Git & GitLab Workshop — Complete Reference (Days 1–5)

This document is a comprehensive, in-depth reference that consolidates all workshop content across Days 1–5. It is designed to be the *single go-to resource* for practical Git and GitLab work on Windows (Git Bash + optional GUI tools). Use it as a cheat sheet, troubleshooting guide, and process handbook.

---

## Contents

1. Quick start (prerequisites & verification)
2. Core Git concepts & workflow (working directory → staging → commits → remote)
3. Day 1 — Fundamentals: init, clone, add, commit, push, pull, simple branching
4. Day 2 — Reinforce basics: diff, restore, reset, revert, stash, tags, .gitignore, logs
5. Day 3 — Collaboration: feature branches, Merge Requests, conflict creation & resolution, remotes, forks, rebases vs merges
6. Day 4 — Team at scale: code review practices, issues & boards, protected branches, CODEOWNERS, approvals
7. Day 5 — Releases & recovery: tags, releases, revert/reset/reflog, hotfix workflow, CI/CD integration for governance
8. VS Code & GUI tools quick reference (GitLens, Git Graph, GitLab Workflow)
9. Naming conventions: branch names, commit messages, tags, MR titles, issue titles
10. GitLab CI snippet: enforce naming & commit style (example)
11. Troubleshooting common problems (with commands and fixes)
12. Practical labs summary (conflict lab, naming lab, feature-branch labs)
13. Best practices checklist & policies
14. Quick command cheat sheets (commonly used commands grouped by task)
15. Further reading and tools

---

## 1 — Quick start (Windows + Git Bash)

Prerequisites:

* Git for Windows installed (includes Git Bash) — [https://git-scm.com](https://git-scm.com)
* GitLab account and project
* (Recommended) Visual Studio Code + GitLens + Git Graph + GitLab Workflow extensions
* SSH key setup (preferred) — generate with `ssh-keygen -t ed25519 -C "you@example.com"`, add `.pub` to GitLab, `ssh-add ~/.ssh/id_ed25519`

Verify environment:

```bash
git --version
ssh -T git@gitlab.com    # should greet your GitLab username
```

---

## 2 — Core Git concepts

* **Working Directory** — files you edit.
* **Staging Area (Index)** — files added with `git add`, ready for commit.
* **Local Repository** — commit history stored locally.
* **Remote Repository** — GitLab-hosted repo (commonly `origin`).
* **Branch** — pointer to a commit; used to isolate work.
* **HEAD** — currently checked out commit/branch.

Standard workflow:

1. `git status` — inspect
2. `git add <files>` — stage
3. `git commit -m "..."` — commit locally
4. `git pull --rebase origin <branch>` — sync (recommended before pushing)
5. `git push origin <branch>` — publish

---

## 3 — Day 1 — Fundamentals

Goals: create repo, clone, create files, commit, push, basic branch.

Create and clone:

```bash
# Initialize local repo
git init

# Or clone existing GitLab repo (SSH preferred)
git clone git@gitlab.com:username/repo-name.git
cd repo-name
```

Add files, stage, commit:

```bash
echo '# Project' > README.md
git add README.md
git commit -m "docs(readme): add basic README"
```

Push:

```bash
git push -u origin main   # first push sets upstream
```

Create and switch branch:

```bash
git checkout -b feature/example
# work...
git add .
git commit -m "feat(example): add sample file"
git push -u origin feature/example
```

Create MR in GitLab UI, review and merge there (recommended process: Issue → branch → MR → review → merge).

---

## 4 — Day 2 — Reinforce basics (diffs, undo, logs, tags)

### Inspecting changes

* `git status` — current state
* `git diff` — unstaged changes
* `git diff --staged` — staged changes
* `git log --oneline --graph --decorate --all` — history visualization

### Undoing changes

* Discard unstaged changes for a file:

  ```bash
  git restore <file>
  ```
* Unstage:

  ```bash
  git restore --staged <file>
  ```
* Revert a commit by creating a new commit that negates it (safe on shared branches):

  ```bash
  git revert <commit-id>
  ```

### Reset (local history editing — be cautious)

* Soft (keep staged work):

  ```bash
  git reset --soft HEAD~1
  ```
* Mixed (keep work, unstage):

  ```bash
  git reset --mixed HEAD~1
  ```
* Hard (discard local changes):

  ```bash
  git reset --hard HEAD~1
  ```

> Do **not** use `--hard` on shared or pushed branches unless you understand the consequences.

### Stash (save unfinished work)

```bash
git stash save "WIP: message"
git stash list
git stash apply stash@{0}
git stash drop stash@{0}
```

### Tags

* Annotated tag:

  ```bash
  git tag -a v1.0.0 -m "Release v1.0.0"
  git push origin v1.0.0
  ```
* List tags: `git tag --list`

### .gitignore

Add ignore patterns and commit `.gitignore` to prevent unwanted files being tracked.

---

## 5 — Day 3 — Collaboration & Feature Branching

### Branching strategy (feature branching)

* Always branch from `develop` or the latest `main`:

  * `feature/` for features
  * `bugfix/` or `fix/` for bugs
  * `hotfix/` for urgent production fixes
  * `release/` for release preparation
* Branch naming convention: `feature/<short-descriptor>` or `issue-<id>-<short>`

### Typical feature flow (Issue-driven)

1. Create GitLab Issue and assign.
2. Create branch from Issue (via GitLab UI or locally: `git checkout -b issue-23-add-beta-ui origin/develop`).
3. Implement, commit with conventional message, push.
4. Create MR (linking Issue with `closes #<id>`).
5. Review, approve, merge via GitLab (prefer MR merges, not direct pushes).

### Merge Requests (MR)

* MR content:

  * Title: conventional commit style (e.g., `feat(api): add pagination (closes #32)`)
  * Description: purpose, test steps, related issues.
  * Reviewers & labels.
  * Use “Draft” for WIP MRs.
* Merge options: merge commit / squash / rebase. Squash is preferred for clean history.

### Conflict reproduction (practical example)

Commands to reproduce:

```bash
# initial setup
git init conflict-demo
cd conflict-demo
echo '[{"id":2,"name":"Ava","role":"Designer"}]' > data.json
git add data.json
git commit -m "chore(init): add data.json"

# branch A
git checkout -b feature-A
echo '[{"id":2,"name":"Ava","role":"Lead Designer"}]' > data.json
git commit -am "feat: update Ava role to Lead Designer"
git push -u origin feature-A

# branch B
git checkout main
git checkout -b feature-B
echo '[{"id":2,"name":"Ava","role":"UX Designer"}]' > data.json
git commit -am "feat: update Ava role to UX Designer"
git push -u origin feature-B

# merge A into main
git checkout main
git merge feature-A

# attempt merge B -> causes conflict
git merge feature-B
# conflict markers appear in data.json
```

Resolve, `git add data.json`, `git commit -m "Resolve merge conflict..."`, `git push`.

### Rebase vs Merge

* `merge` preserves branch history and creates merge commits.
* `rebase` rewrites history to produce a linear history — cleaner but *dangerous* on shared branches.
* Recommended: rebase local/feature branches before merging if your team prefers linear history; use `git rebase origin/main`, resolve conflicts, and then `git push --force-with-lease`.

---

## 6 — Day 4 — Team collaboration & GitLab features

### Issues and Boards

* Create Issues for all work.
* Boards (Issue boards) track progress (To Do → In Progress → Review → Done).
* Link MRs to Issues: include `Closes #<issue>` in commit or MR description to auto-close.

### Merge Request best practices

* Small, focused MRs.
* Clear description and acceptance criteria.
* Add reviewers, use comments and threads; resolve threads.
* Use approvals & CODEOWNERS to require specific reviewers.

### Protected branches

* Protect `main` and `develop`:

  * Allow merge only via MR
  * Require approvals & passing pipelines
  * Restrict who can push

### CODEOWNERS

Create `CODEOWNERS` in repo root to auto-request reviews:

```
api/* @backend-team
ui/* @frontend-team
```

### Pipeline & CI basics (governance)

* Use minimal pipelines to enforce checks (naming, tests, linters).
* Example CI job types: lint, test, validate naming, build, deploy (optional).
* Configure Merge Request pipelines to validate MRs before merge.

---

## 7 — Day 5 — Releases, rollback, reset, reflog, CI governance

### Revert vs Reset

* **git revert**: safe for shared branches — creates a commit that undoes an earlier commit.
* **git reset**: local history modification; `--soft`, `--mixed`, `--hard`.
* **git reflog**: local history of HEAD movements — use to find lost commits:

  ```bash
  git reflog
  git checkout -b restore HEAD@{3}
  ```

### Hotfix & release workflow

* Create `release/vX.Y.Z` from `develop`, add version bump and changelog, create MR to `main`.
* Tag `main` after merging release MR:

  ```bash
  git tag -a v1.2.0 -m "Release v1.2.0"
  git push origin v1.2.0
  ```
* Create release notes in GitLab Releases.

### Rollback example (bad commit on main)

1. Identify commit: `git log --oneline`
2. Revert:

   ```bash
   git revert <sha>
   git push origin main
   ```
3. Optionally create hotfix branch from tag or release for corrections.

### Automating tags (example)

* CI can create tags automatically (time-based or version-file based). Use careful permissions and protected tag policies.

### GitLab features to leverage

* Protected branches, approvals, merge request templates, code owners, pipeline rules, issue boards, milestones, release pages, security scans (if enabled), wiki, project-level settings.

---

## 8 — VS Code & GUI tools brief

### VS Code (recommended extensions)

* GitLens — inline blame, file/line history.
* Git Graph — visual commit graph.
* GitLab Workflow — create MR, list MRs, open issues.
* Source Control (built-in) – stage/commit/push/pull.

Key VS Code flows:

* Clone (Command Palette → Git: Clone)
* Create branch (status bar branch menu)
* Stage (Source Control panel + click +)
* Commit (message box → Ctrl+Enter)
* Push/Sync (status bar icons)

### Other GUI tools

* **GitKraken** — visual, powerful merges, paid tiers.
* **Sourcetree** — Atlassian GUI, free.
* **GitHub Desktop** — simpler, beginner-friendly.
* Use GUI for visualization; continue to master CLI commands.

---

## 9 — Naming conventions (recommended standard)

### Branch naming

* `feature/<short-description>` — new features
* `bugfix/<short-description>` or `fix/<short>` — bug fixes
* `hotfix/<short>` — urgent patches
* `release/vX.Y.Z` — release prep
* `issue-<id>-<short>` — when creating branch from GitLab Issue

Examples:

```
feature/add-login-api
bugfix/fix-login-timeout
issue-23-add-beta-ui-toggle
release/v1.2.0
```

### Commit message format (Conventional Commits style)

```
<type>(<scope>): <short description>
<BLANK LINE>
<body> (optional)
<BLANK LINE>
<footer> (optional, e.g., closes #<issue>)
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`

Examples:

```
feat(api): add pagination support (closes #32)
fix(ui): correct color contrast on header
docs(readme): update installation steps
```

### MR titles

Match commit subject, include issue references:

```
feat(api): add pagination support (closes #32)
```

### Tag naming

* Use semantic versioning: `v1.0.0` or `v1.2.0-beta`
* Annotated tags for releases: `git tag -a v1.0.0 -m "Release v1.0.0"`

---

## 10 — Example GitLab CI snippet to validate naming (concise)

Place in `.gitlab-ci.yml` to guard MR naming & commit message formats:

```yaml
stages:
  - validate

validate_branch:
  stage: validate
  image: alpine:latest
  script:
    - |
      if [[ ! "$CI_COMMIT_REF_NAME" =~ ^(feature|bugfix|hotfix|release|issue)-[a-z0-9._-]+$ ]]; then
        echo "Invalid branch name: $CI_COMMIT_REF_NAME"
        exit 1
      fi

validate_commits:
  stage: validate
  image: alpine/git
  script:
    - git fetch origin $CI_MERGE_REQUEST_TARGET_BRANCH_NAME
    - COMMITS=$(git log origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME..HEAD --pretty=format:"%s")
    - echo "$COMMITS" | while read -r MSG; do
        if [[ ! "$MSG" =~ ^(feat|fix|docs|chore|refactor|test|perf|ci)\([a-z0-9_-]+\):\ .+ ]]; then
          echo "Invalid commit: $MSG"
          exit 1
        fi
      done
  only:
    - merge_requests
```

Adjust regex and types to your team preferences.

---

## 11 — Troubleshooting common problems

### `Permission denied (publickey)`

* Ensure SSH key added to GitLab
* `ssh-add ~/.ssh/id_ed25519`
* Test: `ssh -T git@gitlab.com`

### Push rejected (non-fast-forward)

* Remote has new commits — run:

  ```bash
  git pull --rebase origin <branch>
  # resolve conflicts if any, then:
  git push
  ```
* If truly intentional rewrite, coordinate and use `git push --force-with-lease` (safer than `--force`).

### Merge conflict workflow

* When merging: `git merge branch` and conflict appears:

  * Open file, edit between `<<<<<<<`, `=======`, `>>>>>>>`
  * Choose resolution, `git add <file>`, `git commit`, then `git push`
* Use `git mergetool` if configured.

### Restore accidentally deleted files

* If committed:

  ```bash
  git checkout HEAD -- path/to/file
  ```
* If lost after reset, find commit in `git reflog` and restore via `git checkout -b restore <ref>`.

### Recover a pushed but removed branch

* If branch deleted remotely but local copy exists, push again:

  ```bash
  git push -u origin branch-name
  ```

### Undo an accidental commit

* Before pushing:

  ```bash
  git reset --soft HEAD~1   # keep changes staged
  ```
* After pushing: use `git revert <sha>` to create a reversing commit.

---

## 12 — Practical labs summary (quick pointers)

### Conflict lab

* Reproduce: have two branches change the same line
* Merge, observe conflict markers, resolve manually, commit and push

### Naming lab

* Practice branch and commit patterns, use CI validator to enforce rules

### Feature branch lab

* Issue → branch → work → MR → review → merge → delete branch

### Rollback lab

* Create faulty commit, revert safely, create MR to `main`, merge

---

## 13 — Best practices checklist

* Always start work from an Issue (traceability).
* Branch per feature/bug; keep branches short-lived.
* Pull latest `main`/`develop` before starting (`git fetch --all && git pull --rebase origin main`).
* Use clear, conventional commit messages.
* Use MR for every merge — do not push directly to protected branches.
* Request at least one reviewer; incorporate feedback via commits.
* Run tests/linters locally and in CI before merge.
* Use protected branches and required approvals for critical branches.
* Tag releases and publish release notes in GitLab.
* Back up private keys in a secure place; rotate keys if compromised.

---

## 14 — Quick command cheat sheets

### Create & share

```bash
git clone git@gitlab.com:org/repo.git
git checkout -b feature/short-desc
git add .
git commit -m "feat(scope): short description"
git push -u origin feature/short-desc
```

### Syncing

```bash
git fetch --all
git pull --rebase origin main
```

### Branch operations

```bash
git branch           # list local
git branch -r        # list remote
git branch -a        # all
git checkout -b name origin/name   # create from remote
git branch -d name   # delete local (merged)
git push origin --delete name   # delete remote
git fetch --prune    # cleanup stale remotes
```

### History / diff

```bash
git log --oneline --graph --decorate --all
git diff              # unstaged
git diff --staged     # staged
git show <commit>
git blame <file>
```

### Undo & recovery

```bash
git restore <file>                # discard local edits
git restore --staged <file>       # unstage
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit>               # safe undo
git reflog                         # show HEAD changes
```

### Tags & releases

```bash
git tag -a v1.0.0 -m "release v1.0.0"
git push origin v1.0.0
git push origin --tags
```

### Stash

```bash
git stash save "WIP message"
git stash list
git stash apply stash@{0}
git stash pop
git stash drop stash@{0}
```

---

## 15 — Further reading & tools

* Git Book — Pro Git: [https://git-scm.com/book/en/v2](https://git-scm.com/book/en/v2)
* GitLab Docs: [https://docs.gitlab.com](https://docs.gitlab.com)
* Conventional Commits: [https://www.conventionalcommits.org](https://www.conventionalcommits.org)
* Semantic Versioning: [https://semver.org](https://semver.org)
* VS Code GitLens: [https://gitlens.amod.io](https://gitlens.amod.io)

Recommended utilities:

* `tig` — text-mode git history viewer (Linux-friendly)
* `gitk` — graphical history viewer
* `gh` or `lab` CLI tools for GitHub/GitLab integrations (optional)

---

## Appendix — Quick MR checklist for reviewers

1. Does the MR implement/close the linked Issue? (Check `closes #`)
2. Are commits atomic, descriptive, and follow the naming convention?
3. Are there any obvious logic or configuration errors in diffs?
4. Are tests present/updated if applicable?
5. Does the MR include necessary docs/comments/usage?
6. Is the target branch correct (develop vs main)?
7. Are pipelines passing?
8. After merging, should the branch be deleted?

---

This document is intentionally dense — keep a copy in your repository (e.g., `docs/gitlab-workshop-reference.md`) and update it to fit your team’s conventions and CI rules. Use the labs from earlier days to practice the commands and processes until the workflows become muscle memory.
