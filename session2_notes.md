**Topic:** VS Code, Git, GitHub & First Commit
**Est. Time:** 30-45 minutes
**Goal:** Configure your laptop as a professional development
machine.
---
## Overview: Managing Code Versions (Version Control)
In this course, you will learn how to control and manage versions
of your code like a professional. Git lets you save checkpoints
() on your laptop, and GitHub stores them online so you can
submit work and collaborate. This also makes it safer to try AI
suggestionstime machineno news is good news.)*
---
## Part 4: Connect VS Code to GitHub
**Why?** We want VS Code to be able to talk to GitHub
automatically so you don't have to type your password every time
you save your work.
1. **Sign Up:** If you don't have an account, go to [github.com]
(https://github.com/) and create one.
2. **VS Code Sign-in:**
* In VS Code, look for the **Accounts** icon (a generic
person icon) in the bottom-left sidebar.
* Click it and select **Sign in with GitHub**.
* A browser window will open. Click **Authorize
VisualStudioCode**.
* "Open Visual Studio Code?" -> Click **Open**.
**Sanity Check:** Click the Accounts icon again. It should now
say "GITHUB (YourUsername)".
---
## Part 5: The "Hello World" Activity (Test Your Setup)
Let's verify everything works by creating a dummy project and
uploading it.
### Step A: Create a Project Folder
1. Create a folder on your desktop (or Documents) named
`misy350-test-drive`.
2. In VS Code, go to **File > Open Folder...** and select
`misy350-test-drive`.
### Step B: Initialize Git (Turn on the tracker)
1. Open your Terminal in VS Code (``Ctrl + ` ``).
2. Run:
```bash
git init
```
* *Result: You should see "Initialized empty Git repository
in..."*
* *Note: Your file explorer files might turn green or U
(Untracked).*
### Step C: Create a File
1. In the left sidebar (Explorer), click the "New File" icon.
2. Name it `test.txt`.
3. Type "Hello GitHub!" inside and save (`Ctrl+S` / `Cmd+S`).
### Step D: Stage and Commit (Save a checkpoint)
1. **Stage:** Tell Git *which* files to save.
```bash
git add .
```
*(The `.` means "everything in this folder".)*
2. **Commit:** Save the snapshot.
```bash
git commit -m "My first computer-to-cloud commit"
```
**Commit vs. Push (important):**
- **Commit** = saves a checkpoint *on your laptop* (local
history).
- **Push** = uploads your commits to *GitHub* (so
others/instructor can see them).
### Step E: Push (Upload to GitHub)
This is the "magic" step where we publish a local folder to the
internet.
1. Go to the **Source Control** tab (the icon with 3 dots
connected by lines) on the left sidebar.
2. You should see a button that says **Publish Branch** or
**Publish to GitHub**.
3. Click it.
4. VS Code will ask: *"Publish to GitHub private repository?"*
or *"public repository?"*
* Select **private repository** for this test.
5. Wait a moment. A notification will appear at the bottom
right: *"Successfully published to..."*
6. Click **Open on GitHub** to see your code online!
---
## Part 6: Creating a Repository on GitHub.com (Manual Method)
Use this when VS Code publish isnt).
1. **Copy the URL:** On the GitHub page, click the green
**Code** button -> Copy the **HTTPS** URL (ends in `.git`).
2. **Run the Command:**
* Open VS Code Terminal (``Ctrl + ` ``).
* Navigate to the folder where you want to download the repo
(example on macOS: `cd ~/Documents`).
* Run: `git clone PASTE_URL_HERE`
3. **Open Folder:** Go to **File > Open Folder...** and select
the new folder created by the clone command.
### Option B: Download ZIP (Manual/Simple)
**Definition:** Downloads just the files (snapshot). No Git
history is attached. Use this if `git clone` fails or if you just
want to look at the code.
1. **Download:**
* On the GitHub page, click the green **Code** button.
* Select **Download ZIP**.
2. **Extract (Crucial Step):**
* Find the ZIP file in your Downloads folder.
* **Windows:** Right-click -> **Extract All...** -> Extract.
* **macOS:** Double-click the file to unzip it.
3. **Open in VS Code:**
* In VS Code, go to **File > Open Folder...**.
* Select the **unzipped folder** (ensure you are not trying
to open the `.zip` file itself!).
**Note:** If you use Option B (ZIP) and want to save versions
later, you must run `git init` manually inside that folder (see
Part 5, Step B). Option A sets up Git history + the GitHub remote
automatically.
---
## Part 8: The Daily Git Workflow (Every Lab)
Run this cycle every time you work:
1) **Pull** the latest version (start of work)
```bash
git pull
```
2) **Check what changed**
```bash
git status
```
3) **Stage** your changes
```bash
git add .
```
4) **Commit** (save a checkpoint with a message)
```bash
git commit -m "Describe what you changed"
```
5) **Push** to GitHub (submit/backup)
```bash
git push
```
---
## Part 9: Project Files
These files help your project run on different computers and
avoid committing junk or secrets.
### 9.1 `.gitignore` (What it is, and why it matters)
**What it is:** A file that tells Git which files/folders to
*not* track.
**Use when:** your project generates files that shouldnt work on
Windows, try:
```powershell
py -m venv .venv
```
**Activate it (run each time you open a new terminal):**
- macOS/Linux (zsh/bash):
```bash
source .venv/bin/activate
```
- Windows (PowerShell):
```powershell
.venv\Scripts\Activate.ps1
```
### 9.3 `requirements.txt` (Dependencies List)
**What it is:** A list of Python packages needed to run your
project.
**Use when:** you move to a new computer, your instructor grades
your repo, or you deploy (ex: Streamlit Community Cloud).
**Install dependencies (fresh machine):**
```bash
pip install -r requirements.txt
```
**Update `requirements.txt` after you install something new:**
```bash
pip freeze > requirements.txt
```
**Example: Add Streamlit (a course dependency)**
```bash
# 1) Activate your virtual environment first (see 9.2 above)
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
# 2) Install a new package
pip install streamlit
# 3) Record dependencies for submission/deployment
pip freeze > requirements.txt
```
**Rules of thumb:**
- Commit `requirements.txt`
- Do **not** commit `.venv/`
**Streamlit note:** Streamlit Community Cloud reads
`requirements.txt` to install your packages during deployment.
### 9.4 `.env` + Environment Variables (Secrets + Configuration)
**What it is:** Environment variables are key/value settings
provided *outside* your code (ex: API keys).
**Use when:** you need secrets (OpenAI key, database password) or
settings that change by computer (dev vs. production).
**Golden rule:** never commit secrets.
- Dons Secrets settings (not in your repo). We will talk about
this later.
### 9.5 Commit vs. Dont installed (re-do Part 2).
- ****: Run the two `git config --global ...` commands (Part 3).
- **Authentication failed / password rejected**: Sign into GitHub
in VS Code again (Part 4).
- **Push rejected because the remote has changes**: Run `git
pull` then try `git push` again.
- **Permission denied when pushing**: You cloned a repo you
donask for the correct repo (GitHub Classroom) or push to your
own repo instead.
#### (example: `.env`)
1) Add it to `.gitignore` (so it wons exposed and
rotate/regenerate that key.
####
1) Make sure itversion controls the difference between **commit**
and **push**?
- What does **clone** mean, and when should I clone vs download a
ZIP?
- Why candaily Git workflow status commit t we commit it?
- What is `requirements.txt`, and how do I install/update
dependencies?
- How do I add a new dependency (example: install Streamlit and
update `requirements.txt`)?
- What are `.env` files / environment variables, and why are they
treated as secrets?
- Why should I avoid editing code directly on the GitHub website?
- What should I try if `git push` is rejected because the remote
has changes?
- How do I use Copilot Chat responsibly (and disable ghost text