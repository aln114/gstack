# gstack for beginners: setup guide

Version for Claude Code · December 30, 2026

gstack is a free set of ready-made commands for Claude Code. You type a command such as `/review`, and Claude follows a written checklist instead of improvising.

This guide takes you from an empty computer to a small practice project. You need no coding experience. Work from top to bottom, and stop at any step that does not give the result described.

**Jump to:** [What you need](#what-you-need) · [Windows](#install-on-windows) · [Mac or Linux](#install-on-mac-or-linux) · [First project](#your-first-project-with-gstack) · [Troubleshooting](#troubleshooting)

> **What has been tested:** the gstack install, health check and safety setting were run on a clean Linux system on December 30, 2026. The Windows steps come from the official instructions and have not yet been tried on a brand-new Windows PC. If a step does not match what you see, check [Troubleshooting](#troubleshooting).

## What gstack is

**Claude Code** is an AI assistant that runs in your terminal, reads your project and writes code. **gstack** adds commands, called skills, on top of it. gstack is not an app or a website, and it does nothing without Claude Code or a similar coding agent.

Three commands are enough to begin:

| Command | Use it when | What it does |
| --- | --- | --- |
| `/office-hours` | You have an idea | Asks questions one at a time, then writes a design document. It writes no code. |
| `/review` | You have changed some code | Looks for bugs, fixes the ones it can prove and asks you about the rest. |
| `/gstack-ship` | The work is ready | Runs your tests, checks for leaked passwords or keys, uploads the code and opens a pull request. |

gstack is made by Garry Tan and is open source under the MIT license: [github.com/garrytan/gstack](https://github.com/garrytan/gstack). Its own README says no skill has yet shown a clear benefit over plain Claude Opus 5.6. Treat it as a helpful routine for a beginner, not a guarantee of better code.

This is how the commands fit together. The boxes marked “you ask” need no gstack command:

```mermaid
flowchart TD
    A["Your idea"] --> B["/office-hours<br/>Claude asks questions and writes a design"]
    B --> C["You ask Claude to build it"]
    C --> D["/review<br/>Claude looks for bugs"]
    D --> E["You ask Claude to test it, and you try it too"]
    E --> F["/gstack-ship<br/>Claude uploads it and opens a pull request"]
    F --> G["You read the changes and merge them"]
```

## What you need

You need one paid Claude account and four free programs. If you already have one of them, skip its install.

| What | Why | Cost |
| --- | --- | --- |
| Claude account | Claude Code works with Pro, Max, Ultra, Team, Enterprise or Console. The free Claude plan does not include it. | Paid |
| Claude Code | The assistant that gstack plugs into | Included with the account |
| Git for Windows | Downloads gstack, tracks your code and provides the Git Bash window | Free |
| Bun, 1.4.2 or newer | Runs gstack’s tools | Free |
| Node.js | gstack needs it on Windows only | Free |
| GitHub account and GitHub CLI | Needed later, when you use `/gstack-ship` with GitHub | Free |

On Windows, you need Windows 11 for gstack. Your computer also needs at least 4 GB of memory for Claude Code.

Words you will meet:

- **Terminal:** a window where you type commands. On Windows this guide uses two: **PowerShell** and **Git Bash**.
- **Repository (repo):** a project folder whose history Git tracks.
- **Commit:** a saved version of your project that you can return to.
- **Branch:** a separate line of work, so your changes do not touch the main version until you are ready.
- **Pull request:** a page on GitHub that shows your changes and asks to add them to the main version.
- **Merge:** accept a pull request, so its changes become part of the main version.

### Where do I type this?

This guide uses three places. Typing a command in the wrong one is an easy mistake to make, so check the label before each command.

| Place | How to open it | What goes there |
| --- | --- | --- |
| **PowerShell** | Start menu, type `PowerShell` | Installing programs, creating projects and starting Claude Code |
| **Git Bash** | Start menu, type `Git Bash` | Commands that start with `~/.claude` or `git clone` |
| **Claude Code** | Type `claude` in PowerShell | Plain requests, and commands that start with `/` |

On Mac and Linux, the Terminal app replaces both PowerShell and Git Bash.

## Install on Windows

Copy one command at a time, paste it, press Enter and wait for it to finish.

### Step 1: Install the programs

Open the Start menu, type `PowerShell` and open it. You do not need to run it as administrator. Run these three commands:

```powershell
winget install --id Git.Git -e
```

```powershell
winget install --id Oven-sh.Bun -e
```

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

If Windows asks for permission, choose **Yes**. If `winget` asks you to agree to its terms, type `Y` and press Enter.

If you see “winget is not recognized”, go to [Troubleshooting](#troubleshooting) before you continue.

### Step 2: Install Claude Code

In the same PowerShell window, run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

It shows no progress while it downloads, so give it a few minutes.

When it finishes, look for a message called **Setup notes** that says `.local\bin is not in your PATH`. PATH is the list of folders where Windows looks for programs. If you see that message, paste both of these lines into the same window and press Enter. If you do not see it, skip them.

```powershell
$currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
[Environment]::SetEnvironmentVariable('PATH', ("$currentPath;$env:USERPROFILE\.local\bin" -replace ';+', ';').TrimStart(';'), 'User')
```

They add Claude Code’s folder to your own list and keep everything already on it. They print nothing when they work.

### Step 3: Check that everything is there

Close PowerShell and open a **new** window, because old windows cannot see new programs. Run each line:

```powershell
git --version
bun --version
node --version
claude --version
```

Each should print a version number. Check that Bun’s is 1.4.2 or higher. If one says “not recognized”, see Troubleshooting below.

### Step 4: Sign in to Claude

```powershell
claude
```

Your browser opens. Sign in with your paid Claude account and return to the window. Then type `/exit` to close Claude Code.

### Step 5: Install gstack

Open the Start menu, type `Git Bash` and open it. Paste with a right-click or Shift+Insert, because Ctrl+V may not work there. Run this as one line:

```bash
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup
```

It downloads gstack into your Claude folder and sets it up. Setup may ask a few questions, and it is fine to accept the suggested answers. It is finished when you see `gstack ready (claude)`.

### Step 6: Check the install

Still in Git Bash, run:

```bash
~/.claude/skills/gstack/bin/gstack-doctor
```

Look at the first word of each row. `ok` is good, and `not configured` is an optional extra you can ignore. `fail` means something needs fixing, and the row tells you the command to run.

### Step 7: See the commands in Claude Code

Open a new PowerShell window, run `claude` and type `/office`. If `/office-hours` appears in the list, gstack is ready.

### Step 8: Turn on safety warnings (recommended)

By default, gstack blocks only the worst commands, such as wiping a disk. To make it also ask before risky ones, such as deleting a project folder, run this in Git Bash:

```bash
~/.claude/skills/gstack/bin/gstack-config set destructive_guard on
```

When a warning appears, read what will be deleted. If you are unsure, say no and ask Claude “What will this delete, and can I get it back?” It cannot catch everything, so keep backups.

## Install on Mac or Linux

Open the Terminal app. You need Git, but not Node.js. Install Claude Code, open a new terminal window and run `claude` once to sign in:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Then install gstack. The `--yes` at the end lets setup install Bun for you if it is missing:

```bash
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup --yes
```

Finish with steps 6 to 8 above, using the Terminal app for all of them.

## What setup changes on your computer

- **Commands:** it adds ten gstack commands and an updater to the `.claude/skills` folder in your user folder.
- **Safety check:** Claude Code will refuse commands that would wipe a disk, your home folder, or a system or personal folder. It can miss some, so keep backups.
- **Session log:** a small add-on closes gstack’s own log when a session stops.
- **Usage counts:** a new install may send anonymous counts of which commands run. Setup tells you first, and asks first in Europe. To turn them off, run this in Git Bash or Terminal:

```bash
~/.claude/skills/gstack/bin/gstack-config set telemetry off
```

## Your first project with gstack

This small practice project takes you from an idea to reviewed code. On Windows, use a new PowerShell window. On Mac or Linux, use Terminal.

### 1. Create a practice project

If you have never used Git, tell it who you are first. Use your own name and email:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Then run these lines one at a time:

```powershell
mkdir my-first-app
cd my-first-app
git init -b main
git commit --allow-empty -m "First commit"
git switch -c first-feature
claude
```

| Line | What it does |
| --- | --- |
| `mkdir my-first-app` | Creates a folder |
| `cd my-first-app` | Moves into that folder |
| `git init -b main` | Tells Git to track the folder and names the main version `main` |
| `git commit ...` | Saves a first, empty version |
| `git switch -c first-feature` | Starts a branch called `first-feature` for your work |
| `claude` | Opens Claude Code inside the project |

If Claude asks whether you trust this folder, say yes, because you just made it.

### 2. Shape the idea

Type this in Claude Code:

```text
/office-hours I want a simple to-do list web page that remembers my tasks
```

Answer each question in a sentence or two. “I don’t know, what do you suggest?” is a fine answer. You get a short design document at the end, and no code yet.

### 3. Build it

Now ask in plain words:

```text
Build the smallest version of this design. Explain each file in simple words.
```

Claude asks before it edits files or runs commands. Read each request, and ask “what does this do?” whenever you are unsure.

### 4. Review it

```text
/review
```

It lists the problems it found, says which it fixed and asks you about the others. The option marked “recommended” is a sensible default.

### 5. Try it yourself

```text
Run the app and test it like a user would. Tell me how to open it, and fix any bugs you see. Then add a few simple automatic tests.
```

Open the app yourself too. Add a task, close the page, open it again and check that the task is still there. The automatic tests matter for the next step, because `/gstack-ship` stops if it has no way to test your project.

### 6. Put it on GitHub (optional)

You need a free account from [github.com](https://github.com/signup). Leave Claude Code open. In a new PowerShell window, install the GitHub tool. On a Mac or Linux, follow [GitHub’s install page](https://github.com/cli/cli#installation) instead.

```powershell
winget install --id GitHub.cli -e
```

Close that window, open another new one, sign in with `gh auth login`, go back to the project folder and create a private copy of `main` on GitHub:

```powershell
cd my-first-app
gh repo create my-first-app --private --source . --remote origin
git push -u origin main
```

Go back to the Claude Code window, type `/exit`, close the window and open a new one, so that Claude can find the GitHub tool. Then run these two lines to reopen your last conversation:

```powershell
cd my-first-app
claude --continue
```

Then type this in Claude Code:

```text
/gstack-ship
```

It tests the work, uploads your branch and opens a pull request, which is a page showing your changes for approval. Typed on its own, it stops there and does not publish the app.

### 7. Accept your changes (optional)

Claude gives you a link to the pull request. Open it in your browser.

1. Click **Files changed** and look through what is new.
2. Go back to the **Conversation** tab.
3. Click **Merge pull request**, then **Confirm merge**.

Your work is now in the main version on GitHub. To bring your own computer up to date, run this in PowerShell inside the project folder:

```powershell
git switch main
git pull
```

### Coming back another day

Open PowerShell, go to your project and continue your last conversation:

```powershell
cd my-first-app
claude --continue
```

Start each new idea on its own branch. You can ask Claude: “Switch to main, get the latest version and start a new branch for this idea.”

## All the default commands

Start with the first three and ignore the rest until you need them.

| Command | In plain words |
| --- | --- |
| `/office-hours` | Think an idea through before building |
| `/review` | Check your changes for bugs |
| `/gstack-ship` | Test, upload and open a pull request |
| `/autoplan` | Turn a request into one plan for you to approve |
| `/plan-ceo-review` | Question whether the product idea is right |
| `/plan-eng-review` | Find what a technical plan forgot |
| `/careful` | Ask before risky commands, for this session |
| `/freeze` | Allow edits in one folder only |
| `/unfreeze` | Remove that limit |
| `/captain` | Run several agents at once (advanced) |
| `/gstack-upgrade` | Update gstack |

gstack also has optional packs for design, browsers, iOS and releases. The [install page](https://github.com/garrytan/gstack/blob/main/docs/install.md) lists them. On Windows, gstack only promises that installation and the core commands work.

gstack is free, but its commands use up your Claude plan’s limits.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| “winget is not recognized” | On a new PC, sign in to Windows and wait a few minutes for the Microsoft Store to finish. Then follow [Microsoft’s winget page](https://learn.microsoft.com/en-us/windows/package-manager/winget/). It has a one-line fix and a link to App Installer, the app that includes `winget`. |
| “claude is not recognized” | Run the two PATH lines in [step 2](#step-2-install-claude-code), then close PowerShell and open a new window. |
| Any other “not recognized” or “command not found” | Close every terminal window and open a new one. If it continues, install that program again. For `claude`, see [Claude Code’s fix page](https://code.claude.com/docs/en/troubleshoot-install). |
| `irm` is not recognized | You are in Command Prompt. Open PowerShell instead. |
| “destination path already exists” when installing gstack | gstack is probably already there. Run `cd ~/.claude/skills/gstack && ./setup` in Git Bash. |
| Setup says Bun is missing or too old | Install Bun again (step 1), open a new Git Bash window and run the line above. |
| `/office-hours` does not appear | Close Claude Code and open it again. If it is still missing, run the check in step 6. |
| “Permission denied” or “Windows blocked compiled gstack binaries” | Windows Smart App Control is blocking some optional browser and design tools. The three starter commands still work, so you can ignore it. |
| Anything else | Paste the message into Claude Code and ask what it means, or search [gstack’s troubleshooting page](https://github.com/garrytan/gstack/blob/main/docs/troubleshooting.md). |

## Update or remove gstack

To update, type `/gstack-upgrade` in Claude Code. To remove gstack, run this in Git Bash or Terminal. It shows what it will delete and asks you to confirm:

```bash
~/.claude/skills/gstack/bin/gstack-uninstall
```

This also deletes gstack’s saved settings and notes. Add `--keep-state` to the end of the command to keep them.

## Sources

- [gstack README](https://github.com/garrytan/gstack), version 1.116.2.0
- [gstack install details](https://github.com/garrytan/gstack/blob/main/docs/install.md), [first sprint tutorial](https://github.com/garrytan/gstack/blob/main/docs/tutorial-first-sprint.md), [privacy](https://github.com/garrytan/gstack/blob/main/docs/privacy.md) and [uninstall](https://github.com/garrytan/gstack/blob/main/docs/uninstall.md)
- [Claude Code setup](https://code.claude.com/docs/en/setup) and [install fixes](https://code.claude.com/docs/en/troubleshoot-install)
- [Microsoft’s winget page](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
