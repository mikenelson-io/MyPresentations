# GitHub for Newbies — Presenter's Demo Runbook

> **Keep this open on a second monitor during the session.** Every command, in order, ready to copy-paste if live typing goes sideways.

---

## Pre-session checklist (do 30 min before)

- [ ] Clean `~/projects` directory on presentation laptop
- [ ] Sign out of GitHub on browser, back in (fresh state looks more natural)
- [ ] Fallback repo prepared: `homelab-runbooks-backup` (fork or duplicate) in case live creation fails
- [ ] VS Code: GitLens, GitHub Copilot, GitHub Copilot Chat installed + signed in
- [ ] Terminal font size ≥ 18pt, dark theme, clean prompt (hide `$PS1` git fluff for clarity)
- [ ] Browser zoom ≥ 125% for github.com readability
- [ ] Second account ready for "reviewer" role in PR demo (or friendly coworker on standby)
- [ ] Copilot quota verified (not exhausted)
- [ ] Disable all desktop notifications (Slack, Teams, email — you know why)
- [ ] Water nearby. 75 minutes of talking is long.

---

## Demo 1: Git CLI from Scratch (~15 min)

### Setup state before starting

```bash
cd ~/projects
# Start with this directory EMPTY so clone is clean
```

### 1a — Create repo on GitHub (web, narrate)

1. github.com → `+` → New repository
2. Name: `homelab-runbooks`
3. Description: `Runbooks for my home lab: VMware, networking, backup.`
4. Public
5. ☑ Add a README file
6. ☑ Add .gitignore → template: **VisualStudio**
7. License: **MIT**
8. Create repository

### 1b — Clone

```bash
git clone https://github.com/<your-username>/homelab-runbooks.git
cd homelab-runbooks
ls -la
git status
```

### 1c — Create first runbook

```bash
mkdir runbooks
code runbooks/restart-stuck-vm.md
```

Paste this content:

````markdown
# Restart a Stuck VM on ESXi

**Use when:** VM shows as "invalid" or won't respond to power operations in vCenter.

# Connect to vCenter

Connect-VIServer "vcenter.yourdomain.local"

# Set your VM name

$vmName = "StuckVMName"

# Force stop the unresponsive VM process

Stop-VM -VM $vmName -Kill -Confirm:$false

# Wait 10 seconds before powering back on

Start-Sleep -Seconds 10

# Power the VM back on

Start-VM -VM $vmName -Confirm:$false

### 1d — Commit and push

```bash
git status
git add runbooks/restart-stuck-vm.md
git status
git commit -m "Add stuck VM restart runbook"
git push
```
````

**→ Browser: refresh github.com, show the file.**

### 1e — Branching

```bash
git switch -c feature/add-backup-runbook
# create Get-VBRInstantRecovery | Stop-VBRInstantRecovery
git add runbooks/veeam-failed-job-recovery.md
git commit -m "Add Veeam failed job recovery runbook"
git push -u origin feature/add-backup-runbook
```

**Fallback recovery commands (if something goes wrong):**

```bash
# If push fails with auth issue: personal access token or gh auth login
gh auth login
# If branch is wrong: git switch main
# If commit has wrong stuff: git reset --soft HEAD~1
```

---

## Demo 2: VS Code Integration (~10 min)

### Pre-state

Open VS Code in the repo: `code-insiders .`
Ensure Source Control panel is visible (Ctrl+Shift+G).

### 2a — Visual commit loop

1. Switch back to `main`: click branch indicator bottom-left → Switch Branch → main
2. Pull: `...` menu → Pull
3. Edit `runbooks/restart-stuck-vm.md` — add a `## Troubleshooting` section at the bottom:

   ```markdown
   ## Troubleshooting

   - If the host itself is unresponsive, check /var/log/vmkernel.log
   - If `esxcli vm process list` hangs, the hostd service may need restart: `/etc/init.d/hostd restart`
   ```

4. Source Control panel → see the file marked "M"
5. Click the file → show the diff view (red/green)
6. Click `+` to stage
7. Type commit message: `Add troubleshooting section to stuck VM runbook`
8. Click ✓ Commit
9. Click "Sync Changes"

### 2b — GitLens tour

- Hover over a line in the runbook → inline blame popup
- Right-click the file → Open File History
- Ctrl+Shift+P → "GitLens: Show Commit Graph" → show the tree

---

## Demo 3: GitHub.com Workflow (~15 min)

### 3a — Create issue

1. github.com → repo → Issues tab → New issue
2. Title: `Add runbook for Storage failed drive replacement`
3. Body (paste):

   ```markdown
   We need a runbook covering:

   - [ ] How to identify the failed drive
   - [ ] RMA process with support
   - [ ] Physical replacement steps
   - [ ] Validation post-replace

   Priority: medium
   Lab: lab1
   ```

4. Labels: `documentation`, `good first issue`
5. Assign yourself
6. Submit new issue → note the issue number (likely #1 or #2)

### 3b — Branch from issue

- On issue page, right sidebar → "Create a branch" → accept default → Create branch
- In terminal:
  ```bash
  git fetch
  # Name will be auto-generated, copy from GitHub
  git switch <issue-number>-add-runbook-for-storage-failed-drive-replacement
  ```

### 3c — Commit + PR

```bash
code runbooks/failed-drive-replacement.md
```

Quick dummy content is fine:

```markdown
# Storage Failed Drive Replacement

## 1. Identify the failed drive

    array list --drives --failed

## 2. Open RMA with support

## 3. Physically replace

## 4. Validate with support
```

```bash
git add runbooks/failed-drive-replacement.md
git commit -m "Add failed drive replacement runbook

Closes #<issue-number>"
git push
```

- Browser yellow banner → "Compare & pull request" → click
- Review pre-filled title/description
- Click "Create pull request"

### 3d — Review the PR

- Click the 4 tabs: Conversation / Commits / Checks / Files changed
- On "Files changed": click a line number → add a comment
- Select 2-3 lines → click the `±` icon → "Suggest a change" → add a ` ```suggestion ` block with an improvement
- Review changes → **Approve** (you're reviewing your own PR for demo; in real life a teammate does this)

### 3e — Merge

- Back on Conversation tab → dropdown next to "Merge" → show the 3 options, select **Squash and merge**
- Confirm merge
- Delete branch (blue button that appears)
- Refresh the issue → show it auto-closed

Local cleanup:

```bash
git switch main
git pull
git branch -d <old-branch-name>
# If it warns about unmerged, use -D (capital) — but verify first
```

---

## Demo 4: GitHub Copilot (~15 min)

### Pre-state

- VS Code open, Copilot signed in
- New file ready to create

### 4a - Use the fix-my-code file

Ask for prompts

### 4d — The slash commands

show /fix
show /explain
show /tests

### 4e — Copilot on github.com

1. On any PR: click ✨ icon near description → "Generate summary"
2. Mention the Copilot code-review reviewer option (show the dropdown, don't have to actually run it)

---

### Build a website with GitHub Pages (optional, if time allows)

mkdir my-website
cd my-website
claude

Prompt: "Build me a modern responsive bio website with a clean dark mode theme. Include a home page, contact page, and projects page. Once you have built the local files, initialize git and host this on GitHub Pages."

## Tricks segment cheat-sheet (~8 min — talk fast)

Recommended live demos:

1. `gh pr list` in terminal (5 sec, impressive)
2. Press `.` on github.com repo page → github.dev in browser (10 sec, crowd gasp)
3. Press `?` on github.com → keyboard shortcut overlay (5 sec)

---

## Recovery commands (if things break live)

| Situation                          | Command                                                              |
| ---------------------------------- | -------------------------------------------------------------------- |
| Wrong branch                       | `git switch <correct-branch>`                                        |
| Undo last commit (keep changes)    | `git reset --soft HEAD~1`                                            |
| Undo last commit (discard changes) | `git reset --hard HEAD~1` ⚠️                                         |
| Accidentally deleted branch        | `git reflog` → find SHA → `git switch -c <name> <sha>`               |
| Push rejected (upstream changed)   | `git pull --rebase` → `git push`                                     |
| Merge conflict                     | Open file → edit `<<<<<<<` markers → `git add <file>` → `git commit` |
| "Detached HEAD" scary message      | `git switch main` — you're fine                                      |
| Forgot to set upstream             | `git push -u origin <branch-name>`                                   |
| Committed to wrong branch          | `git reset --soft HEAD~1` → `git stash` → switch → `git stash pop`   |

---
