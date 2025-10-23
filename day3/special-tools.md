```markdown
# Day 3 — Special Lab: Working with Git Extensions and GUI Tools (Windows + GitLab)

---

## Objective

This lab introduces students to **graphical Git clients** — focusing on the **Git extension for Visual Studio Code** and other major tools like **GitHub Desktop**, **GitKraken**, and **Sourcetree**.

By the end of this session, learners will:
- Use VS Code to perform all common Git operations visually.
- Connect VS Code to GitLab through SSH or HTTPS.
- Understand the similarities and differences between major Git GUI tools.
- Comfortably switch between CLI and GUI workflows.

---

## Step 1 — Install and Prepare Tools

### Required Tools:
1. **Git for Windows**
   - [Download](https://git-scm.com/download/win)
   - During setup, enable:  
     - “Git from the command line and also from 3rd-party software”
     - “Use Visual Studio Code as Git’s default editor”

2. **Visual Studio Code**
   - [Download](https://code.visualstudio.com/)
   - Install extensions:
     - **GitLens — Git supercharged**
     - **Git Graph**
     - **GitLab Workflow**

3. **Optional GUI Clients**
   - **Sourcetree:** [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/)
   - **GitKraken:** [https://www.gitkraken.com/](https://www.gitkraken.com/)
   - **GitHub Desktop:** [https://desktop.github.com/](https://desktop.github.com/)

---

## Step 2 — Clone a GitLab Repository Using VS Code

### Option 1: Using the Command Palette
1. Open VS Code.
2. Press `Ctrl + Shift + P` → Type: **Git: Clone**
3. Enter your GitLab repo URL (SSH or HTTPS):
```

[git@gitlab.com](mailto:git@gitlab.com):yourusername/vscode-lab.git

````
4. Choose a local folder (e.g., `C:\gitlab-labs`).
5. VS Code will open the cloned repo automatically.

### Option 2: Using Source Control Panel
- Open the **Source Control (Ctrl + Shift + G)** sidebar.
- Click **Clone Repository** → paste the GitLab URL.

---

## Step 3 — Configure Git in VS Code

Open the integrated terminal (`Ctrl + ``):
```bash
git config --global user.name "John Doe"
git config --global user.email "john.doe@example.com"
````

In VS Code:

1. Go to **Settings → Git**.
2. Enable options:

   * ✔ Auto Fetch
   * ✔ Confirm Sync
   * ✔ Enable Smart Commit

---

## Step 4 — Create a New Branch (GUI)

1. Click the **Git branch icon** in the bottom-left corner.
2. Choose **Create new branch**.
3. Name it following your naming convention:

   ```
   feature/add-contact-form
   ```
4. Confirm that the branch is created — VS Code now shows:

   ```
   feature/add-contact-form ⎯⎯✓
   ```

---

## Step 5 — Make and Stage Changes

Create a new file:

1. In the Explorer pane → Right-click → “New File”
2. Name it `contact.json`
3. Add sample content:

   ```json
   {
     "form": "contact",
     "fields": ["name", "email", "message"]
   }
   ```

In the **Source Control** tab:

* The file appears under **Changes**.
* Hover over it and click the **+ (Stage Changes)** icon.

---

## Step 6 — Commit Using VS Code GUI

1. In the message box above the commit area, enter:

   ```
   feat(contact): add contact form JSON file
   ```
2. Press **Ctrl + Enter** or click the **✔ Commit** button.
3. The file moves to **Staged Changes → Committed**.

---

## Step 7 — Push to Remote Repository

1. Click the **Sync Changes** icon (🔁) in the Source Control panel.
2. VS Code will:

   * Push your branch to GitLab.
   * Set up remote tracking.
3. You’ll see confirmation in the output:

   ```
   [feature/add-contact-form] Branch 'feature/add-contact-form' set up to track remote branch 'feature/add-contact-form' from 'origin'.
   ```

---

## Step 8 — Create a Merge Request (via GitLab Workflow Extension)

1. Press `Ctrl + Shift + P` → type **GitLab: Create New Merge Request**.
2. Choose your source branch:
   `feature/add-contact-form`
3. Target branch:
   `main`
4. Add MR title and description:

   ```
   feat(contact): add contact form JSON file
   Implements issue #5 — creates form definition for new contact form
   ```
5. Submit — the MR opens automatically in GitLab’s web view.

---

## Step 9 — Viewing Git History and Graphs

Install **Git Graph** extension if not already done.

### View Branch History:

1. Press `Ctrl + Shift + P` → type **Git Graph: View Git Graph**
2. You’ll see:

   * Branches visually displayed
   * Commits per branch
   * Merge relationships
   * Authors and messages

### Example Visual:

```
* (HEAD -> feature/add-contact-form) feat(contact): add contact form JSON
| * (origin/main) fix(login): correct timeout error
|/
* feat(user): add registration module
```

---

## Step 10 — Using GitLens for Deep Insights

**GitLens** enhances VS Code with inline commit details and file annotations.

### Try these features:

1. Open any file.
2. Hover over a line — you’ll see:

   ```
   John Doe • feat(contact): add contact form JSON • 2 minutes ago
   ```
3. Open **GitLens > File History** from the sidebar:

   * View line-by-line blame.
   * Explore commits visually.
   * Compare revisions directly.

---

## Step 11 — Comparing GUIs (Optional Exploration)

| Tool                      | Key Strength                                  | Ideal Use Case           |
| ------------------------- | --------------------------------------------- | ------------------------ |
| **VS Code Git + GitLens** | Integrated with editor, highly visual         | Everyday development     |
| **GitKraken**             | Visual branching, drag-and-drop merges        | Design-heavy workflows   |
| **Sourcetree**            | Classic UI for staging, merging, and rebasing | Windows/Mac teams        |
| **GitHub Desktop**        | Simplified push/pull and MR flow              | Beginners or light users |
| **Tower**                 | Premium, clean history visualization          | Professional teams       |

Try cloning the same repository in each and note:

* Branch visualization differences.
* Commit history views.
* Merge conflict UIs.

---

## Step 12 — Simulate a Conflict in VS Code

1. In `feature/add-contact-form`, change a line in `contact.json`:

   ```json
   { "form": "contact", "fields": ["name", "email", "message", "phone"] }
   ```

2. Commit and push:

   ```
   git add contact.json
   git commit -m "feat(contact): add phone field"
   git push
   ```

3. In `main`, modify the same file differently:

   ```json
   { "form": "contact", "fields": ["name", "email", "subject", "message"] }
   ```

4. Commit and merge into `feature/add-contact-form`:

   * VS Code will detect a **merge conflict** automatically.
   * You’ll see inline options:

     * Accept Current Change
     * Accept Incoming Change
     * Accept Both Changes
   * Choose **Accept Both Changes**, then clean the file manually.

5. Stage, commit, and push the resolved conflict.

---

## Step 13 — Sync and Merge with GUI

In the VS Code **Source Control** panel:

* Click **Pull (↓)** to sync the latest remote changes.
* Click **Push (↑)** after resolving local updates.
* Observe merge completion message in status bar.

---

## Step 14 — Tag a Release from VS Code

1. Open Command Palette → `Git: Create Tag`
2. Name the tag:

   ```
   v1.0.0
   ```
3. Push tags:

   ```
   git push origin --tags
   ```
4. Verify in GitLab → **Repository → Tags**.

---

## Step 15 — Recap: CLI vs GUI

| Action        | CLI Command              | VS Code GUI Action              |
| ------------- | ------------------------ | ------------------------------- |
| Clone repo    | `git clone URL`          | Git: Clone                      |
| Create branch | `git checkout -b <name>` | Branch icon → Create new branch |
| Stage files   | `git add <file>`         | Click “+” beside file           |
| Commit        | `git commit -m "msg"`    | Commit box (Ctrl + Enter)       |
| Push          | `git push`               | Sync Changes                    |
| Pull          | `git pull`               | Pull Changes                    |
| Merge         | `git merge <branch>`     | Merge via Source Control panel  |
| Tag           | `git tag v1.0.0`         | Git: Create Tag                 |

---

## Step 16 — Summary and Reflection

You have now:

* Used VS Code’s Source Control and GitLab extensions for collaboration.
* Managed branches, commits, MRs, and conflicts graphically.
* Explored visual tools like GitLens and Git Graph.
* Learned to rely less on the CLI while maintaining the same control.

**Questions for reflection:**

1. When would you prefer GUI over CLI?
2. Which Git visualization helped you understand branching best?
3. How does GitLens improve your collaboration with teammates?

---

## Visual References

| Concept                          | Image                                       |
| -------------------------------- | ------------------------------------------- |
| GitLens blame annotation view    | `images/gitlens_annotation_view.png`        |
| VS Code Git source control panel | `images/vscode_git_panel.png`               |
| Git Graph visualization          | `images/git_graph_view.png`                 |
| Conflict resolution in VS Code   | `images/vscode_git_conflict_resolve.png`    |
| GitKraken branch flow            | `images/gitkraken_branch_visualization.png` |
