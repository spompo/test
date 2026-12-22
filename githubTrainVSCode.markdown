# GitHub for Data Managers: 1-Hour Hands-On Training (Visual Studio Code)

**Audience:** Data managers and analysts who maintain shared datasets, scripts, and documentation
**Duration:** 60 minutes
**Tools:** GitHub account, Git, and **Visual Studio Code (VS Code)**

---

## Agenda

| Time | Section | Content |
|------|---------|---------|
| 0:00 – 0:10 | Introduction and setup | Key ideas, cloning the training repository in VS Code |
| 0:10 – 0:25 | **Exercise 1** | Resolving a merge conflict in VS Code, then committing |
| 0:25 – 0:40 | **Exercise 2** | Opening a pull request |
| 0:40 – 0:55 | **Exercise 3** | Creating a branch and merging it into `main` |
| 0:55 – 1:00 | Wrap-up | Q&A and cheat sheet |

---

## Key Terms (5-minute introduction)

| Term | Meaning (data management analogy) |
|------|-----------------------------------|
| **Repository (repo)** | A project folder whose full version history is kept, like a shared drive that remembers every change. |
| **Commit** | A saved snapshot with a message, like "Saved version 2 of the facility list: added 3 clinics". |
| **Branch** | A separate working copy where you change things without affecting the main version. |
| **`main`** | The official, approved version of the project. |
| **Push / Pull** | Push sends your commits to GitHub. Pull brings other people's commits down to your computer. |
| **Merge** | Combines the changes from one branch into another. |
| **Conflict** | Two people changed the same line of a file, and Git needs a person to decide which version to keep. |
| **Pull Request (PR)** | A request to merge your branch into `main`, where colleagues can review the change first. |

---

## VS Code Orientation

| Area | Where to find it | Used for |
|------|------------------|----------|
| **Explorer** | Left Activity Bar, top icon (`Ctrl+Shift+E`) | Opening files |
| **Source Control** | Left Activity Bar, branch icon (`Ctrl+Shift+G`) | Staging, committing, pushing, pulling, and the commit graph |
| **Status Bar** | Bottom-left corner | Shows the current branch (click it to switch or create a branch) and the sync button |
| **Command Palette** | `Ctrl+Shift+P` (macOS: `Cmd+Shift+P`) | Running any Git command by typing its name, for example `Git: Merge Branch` |
| **Terminal** | `` Ctrl+` `` | Running Git commands by hand |

---

## Setup (before starting)

1. **Accounts and software**
   - A GitHub account: <https://github.com>
   - Git: <https://git-scm.com/downloads>
   - VS Code: <https://code.visualstudio.com>
   - *(Optional, for Exercise 2 Option B)* the **GitHub Pull Requests** extension: in the Extensions view (`Ctrl+Shift+X`), search for `GitHub Pull Requests` and click **Install**.

2. **Configure Git once.** Open a terminal in VS Code (`` Ctrl+` ``) and run:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.org"
   git config --global pull.rebase false
   ```

   > The last line tells Git to *merge* when you pull. Exercise 1 depends on that behaviour.

3. **Create the training repository**
   - On GitHub, click **+ → New repository**.
   - Name: `github-training-<yourname>`
   - Tick **Add a README file**, then click **Create repository**.
   - Click the green **Code** button and copy the HTTPS URL.

4. **Clone it in VS Code**
   - Press `Ctrl+Shift+P`, type **Git: Clone**, and press Enter.
   - Paste the repository URL, or choose **Clone from GitHub** and sign in when prompted.
   - Choose a local folder. When VS Code asks *"Would you like to open the cloned repository?"*, click **Open**.
   - If VS Code asks *"Do you trust the authors of the files in this folder?"*, click **Yes, I trust the authors**.

5. **Add a sample data file.** In the Explorer, click **New File** and create `health_facilities.csv`:

   ```csv
   facility_id,facility_name,district,beds,status
   HF001,Central Hospital,North,120,Open
   HF002,Riverside Clinic,East,15,Open
   HF003,Hilltop Health Post,West,4,Closed
   ```

   Commit and push it:
   - Open **Source Control** (`Ctrl+Shift+G`). The file is listed under **Changes** with a **U** (untracked).
   - Hover over the file and click **+** (Stage Changes). It moves to **Staged Changes**.
   - In the message box, type `Add health facilities dataset`.
   - Click the **Commit** button, then click **Sync Changes**.
   - If VS Code asks you to sign in to GitHub, click **Allow** and complete the sign-in in your browser.

---

## Exercise 1: Resolve a Conflicted File in VS Code and Commit the Fix (15 min)

### Scenario
You and a colleague both corrected the bed count for **HF002 Riverside Clinic**, but you entered different numbers. Git cannot decide which number is right, so you must choose.

### Step 1: Your colleague's change (simulated on GitHub)
1. On GitHub, open `health_facilities.csv` and click the **pencil icon (Edit this file)**.
2. Change the HF002 line to:
   ```csv
   HF002,Riverside Clinic,East,20,Open
   ```
3. Click **Commit changes…**, enter the message `Update HF002 beds to 20 (field survey)`, keep **Commit directly to the main branch**, and click **Commit changes**.

### Step 2: Your change (in VS Code, made *without* pulling first)
1. In VS Code, open `health_facilities.csv` from the Explorer.
2. Change the **same line** to:
   ```csv
   HF002,Riverside Clinic,East,18,Open
   ```
3. Save (`Ctrl+S`).
4. In **Source Control**, stage the file (**+**), enter the message `Update HF002 beds to 18 (DHIS2 report)`, and click **Commit**.
   > Do **not** click Sync yet.

### Step 3: Pull, which produces the conflict
1. In Source Control, click **Sync Changes** (or click the **…** menu → **Pull**). You can also run:
   ```bash
   git pull
   ```
2. VS Code shows an error notification, and the terminal shows:
   ```
   CONFLICT (content): Merge conflict in health_facilities.csv
   Automatic merge failed; fix conflicts and then commit the result.
   ```
3. In Source Control, the file appears under a new **Merge Changes** section, marked with a **!** (conflict).

### Step 4: Read the conflict markers
Click the file to open it. VS Code highlights the conflict in colour:

```text
facility_id,facility_name,district,beds,status
HF001,Central Hospital,North,120,Open
<<<<<<< HEAD
HF002,Riverside Clinic,East,18,Open
=======
HF002,Riverside Clinic,East,20,Open
>>>>>>> 3f2a1b9... Update HF002 beds to 20 (field survey)
HF003,Hilltop Health Post,West,4,Closed
```

| Marker | Colour in VS Code | Meaning |
|--------|-------------------|---------|
| `<<<<<<< HEAD` | Green | Start of **your** version (Current Change) |
| `=======` | (none) | Divider between the two versions |
| `>>>>>>> ...` | Blue | End of **their** version (Incoming Change) |

### Step 5: Resolve the conflict in VS Code
VS Code shows clickable links (CodeLens) just above the conflict:

**Accept Current Change** | **Accept Incoming Change** | **Accept Both Changes** | **Compare Changes**

Choose **one** of these methods:

- **Option A, one click:** the field survey is the more reliable source, so click **Accept Incoming Change**.
- **Option B, manual edit:** delete the three marker lines and the wrong row yourself, keeping only:
  ```csv
  HF002,Riverside Clinic,East,20,Open
  ```
- **Option C, 3-way Merge Editor:** click **Resolve in Merge Editor** (button at the bottom right of the file).
  - The top-left pane shows **Incoming** (theirs), the top-right pane shows **Current** (yours), and the bottom pane shows the **Result**.
  - Tick the checkbox for **Accept Incoming** above the incoming change.
  - Check the Result pane, then click **Complete Merge**.

> **Data management tip:** Never use "Accept Both Changes" on a CSV row. It creates **duplicate records** with the same `facility_id`.

**Check:** the file must not contain any `<<<<<<<`, `=======`, or `>>>>>>>` lines.

### Step 6: Commit and push the resolution
1. Save the file (`Ctrl+S`).
2. In Source Control, hover over the file under **Merge Changes** and click **+**. This marks the conflict as resolved and moves the file to **Staged Changes**.
3. VS Code pre-fills a message such as `Merge branch 'main' of https://github.com/...`. Replace it with:
   ```
   Resolve HF002 bed conflict: keep 20 from field survey
   ```
4. Click **Commit**, then **Sync Changes**.

The same steps in the terminal:
```bash
git add health_facilities.csv
git commit -m "Resolve HF002 bed conflict: keep 20 from field survey"
git push
```

### ✅ Exercise 1 check
- On GitHub, `health_facilities.csv` shows `20` beds for HF002.
- In VS Code, open the **Graph** section at the bottom of the Source Control view (in older versions, use **Timeline** in the Explorer). Both original commits join into your merge commit.

---

## Exercise 2: Create a Pull Request (15 min)

### Scenario
You need to add two new facilities to the dataset. Your team rule is that **nobody edits `main` directly**. Every change is reviewed through a Pull Request.

### Step 1: Create a working branch in VS Code
1. Click the **branch name** (`main`) in the bottom-left Status Bar.
2. At the top of the window, select **+ Create new branch…**.
3. Type `add-new-facilities` and press Enter.
4. The Status Bar now shows `add-new-facilities`.

Terminal equivalent:
```bash
git checkout -b add-new-facilities
```

### Step 2: Make and commit the change
1. Add two rows at the end of `health_facilities.csv`:
   ```csv
   HF004,Lakeside Maternity Unit,South,30,Open
   HF005,Valley Health Centre,North,10,Open
   ```
2. Save. In Source Control, click the file to see a **side-by-side diff** (new lines in green).
3. Stage the file, enter the message `Add HF004 and HF005 from 2026 facility census`, and click **Commit**.
4. Click **Publish Branch**. This pushes the new branch to GitHub.

Terminal equivalent:
```bash
git add health_facilities.csv
git commit -m "Add HF004 and HF005 from 2026 facility census"
git push -u origin add-new-facilities
```

### Step 3: Open the Pull Request

#### Option A: on the GitHub website
1. Go to your repository on GitHub. A yellow banner appears: **"add-new-facilities had recent pushes" → Compare & pull request**. Click it.
   *(Or: **Pull requests** tab → **New pull request** → base: `main`, compare: `add-new-facilities`.)*
2. Fill in the form:
   - **Title:** `Add two new facilities from 2026 census`
   - **Description:**
     ```markdown
     ## What changed
     - Added HF004 Lakeside Maternity Unit (South)
     - Added HF005 Valley Health Centre (North)

     ## Source
     2026 national facility census, table 3

     ## Checks done
     - [x] No duplicate facility_id
     - [x] District names match the admin boundary list
     ```
3. On the right side, add a **Reviewer** (a colleague or the trainer).
4. Click **Create pull request**.

#### Option B: inside VS Code (GitHub Pull Requests extension)
1. Open the **GitHub** view in the Activity Bar (GitHub logo), or click the **Create Pull Request** icon at the top of the Source Control view.
2. Check the branches: **base** = `main`, **merge** = `add-new-facilities`.
3. Enter the same title and description as in Option A.
4. Click **Create**. VS Code opens the new PR in an editor tab.

### Step 4: Review the Pull Request (in pairs)
Swap repository links with your neighbour, then:
1. Open the **Files changed** tab of their PR on GitHub. Added lines are shown in green.
2. Hover over a line, click the blue **+**, and leave a comment, for example: *"Please confirm the bed count for HF004."*
3. Click **Review changes** and choose **Comment**, **Approve**, or **Request changes**, then click **Submit review**.

> With the extension, you can also review inside VS Code. Open the PR from the **GitHub Pull Requests** view, click a changed file, and click **+** in the margin to comment.

### ✅ Exercise 2 check
- The PR is listed under the **Pull requests** tab with status **Open**.
- It has at least one review comment.
- **Do not merge it yet.** Exercise 3 covers merging.

---

## Exercise 3: Create a Branch and Merge It into `main` (15 min)

### Scenario
Facility **HF003 Hilltop Health Post** has reopened. You fix this on a branch and merge it into `main` twice: first locally in VS Code, then through GitHub with the PR from Exercise 2.

### Part A: Branch and merge locally in VS Code

**Step 1: Start from an up-to-date `main`**
1. Click the branch name in the Status Bar and select `main`.
2. Click **Sync Changes** (or the **↻** icon in the Status Bar) to pull the latest version.

```bash
git checkout main
git pull
```

**Step 2: Create a new branch**
Click the branch name in the Status Bar → **+ Create new branch…** → type `fix-hf003-status` and press Enter.

```bash
git checkout -b fix-hf003-status
```

**Step 3: Edit and commit**
1. Change the HF003 row to:
   ```csv
   HF003,Hilltop Health Post,West,4,Open
   ```
2. Save, stage, enter the message `Update HF003 status to Open`, and click **Commit**.

**Step 4: Merge the branch into `main`**
1. Switch back to `main` (Status Bar → `main`).
   *The CSV still says `Closed` here, because the change exists only on the branch.*
2. Press `Ctrl+Shift+P`, type **Git: Merge…** (shown as **Git: Merge Branch…** in older versions), and select `fix-hf003-status`.
   *(Or in Source Control: **…** menu → **Branch** → **Merge…**)*
3. The CSV now says `Open` on `main`.
4. Click **Sync Changes** to push `main` to GitHub.

```bash
git checkout main
git merge fix-hf003-status
git push
```

**Step 5: Delete the finished branch**
Press `Ctrl+Shift+P` → **Git: Delete Branch…** → `fix-hf003-status`.

```bash
git branch -d fix-hf003-status
```

### Part B: Merge the Pull Request from Exercise 2

#### Option A: on the GitHub website
1. On GitHub, open the PR **"Add two new facilities from 2026 census"**.
2. Answer or resolve the review comments.
3. Click **Merge pull request** → **Confirm merge**.
   > If GitHub reports *"This branch has conflicts"*, resolve them as in Exercise 1. In VS Code, switch to `add-new-facilities`, run **Git: Merge…** → `main`, fix the file, commit, and push.
4. Click **Delete branch** to tidy up.

#### Option B: inside VS Code (GitHub Pull Requests extension)
1. In the **GitHub Pull Requests** view, open the PR.
2. At the bottom of the PR description tab, click **Merge Pull Request**, then **Confirm**.
3. Click **Delete Branch…** when offered.

#### Finish
In VS Code, switch to `main` and click **Sync Changes** so your local copy includes the merged PR.

### ✅ Exercise 3 check
On GitHub, `main` → `health_facilities.csv` now contains:

```csv
facility_id,facility_name,district,beds,status
HF001,Central Hospital,North,120,Open
HF002,Riverside Clinic,East,20,Open
HF003,Hilltop Health Post,West,4,Open
HF004,Lakeside Maternity Unit,South,30,Open
HF005,Valley Health Centre,North,10,Open
```

In VS Code, open the **Graph** section of the Source Control view to see where the branches split off and were merged back. On GitHub, use **Insights → Network** for the same picture.

---

## Wrap-up (5 min)

### Cheat sheet

| Task | VS Code | Terminal |
|------|---------|----------|
| See changes | Source Control (`Ctrl+Shift+G`) | `git status` |
| Stage a file | **+** next to the file | `git add <file>` |
| Commit | Type a message → **Commit** | `git commit -m "message"` |
| Push / Pull | **Sync Changes** or **…** → Push / Pull | `git push` / `git pull` |
| New branch | Status Bar → **+ Create new branch…** | `git checkout -b <name>` |
| Switch branch | Status Bar → select branch | `git checkout <name>` |
| Merge | `Ctrl+Shift+P` → **Git: Merge…** | `git merge <name>` |
| Resolve conflict | **Accept Current / Incoming** or **Resolve in Merge Editor** | Edit the file → `git add` → `git commit` |
| Create PR | GitHub website, or the GitHub Pull Requests extension | `gh pr create` (GitHub CLI) |
| View history | Source Control → **Graph** | `git log --oneline --graph` |

### Good practices for data managers
1. **Pull before you start working** to reduce conflicts.
2. **Use one branch per task**, for example `fix-district-names` or `add-2026-census`.
3. **Write clear commit messages** that say *what* changed and *why* (the data source).
4. **Use small, frequent commits** rather than one huge change.
5. **Never commit sensitive data** (patient names, IDs, passwords). Use a `.gitignore` file.
6. **Have someone review data changes through a Pull Request** before they reach `main`.
7. **Check for duplicate IDs after resolving conflicts** in tabular data.

### Discussion questions
- Which datasets or scripts in your team would benefit from version control?
- Who should approve Pull Requests for your official datasets?
