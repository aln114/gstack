# gstack for beginners: setup guide

Version for Claude Code · December 30, 2026

gstack is a free set of ready-made commands for Claude Code. You type a command such as `/review`, and Claude follows a written checklist instead of improvising.

## What gstack is

**Claude Code** is an AI assistant that runs in your terminal, reads your project and writes code. **gstack** adds commands, called skills, on top of it. gstack is not an app or a website, and it does nothing without Claude Code or a similar coding agent.

Three commands are enough to begin:

| Command | Use it when | What it does |
| --- | --- | --- |
| `/office-hours` | You have an idea | Asks questions one at a time, then writes a design document. It writes no code. |
| `/review` | You have changed some code | Looks for bugs, fixes the ones it can prove and asks you about the rest. |
| `/gstack-ship` | The work is ready | Runs your tests, checks for leaked passwords or keys, uploads the code and opens a pull request. |

gstack is made by Garry Tan and is open source under the MIT license: [github.com/garrytan/gstack](https://github.com/garrytan/gstack). Its own README says no skill has yet shown a clear benefit over plain Claude Opus 5.6. Treat it as a helpful routine for a beginner, not a guarantee of better code.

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

Three words you will meet:

- **Terminal:** a window where you type commands. On Windows this guide uses two: **PowerShell** and **Git Bash**.
- **Repository (repo):** a project folder whose history Git tracks.
- **Branch:** a separate copy of the project’s history where you can make changes safely.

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

If Windows asks for permission, choose **Yes**.

### Step 2: Install Claude Code

In the same PowerShell window, run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

It shows no progress while it downloads, so give it a few minutes.

### Step 3: Check that everything is there

Close PowerShell and open a **new** window, because old windows cannot see new programs. Run each line:

```powershell
git --version
bun --version
node --version
claude --version
```

Each should print a version number. If one says “not recognized”, see Troubleshooting below.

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

This small practice project takes you from an idea to reviewed code. On Windows, use PowerShell.

### 1. Create a practice project

If you have never used Git, tell it who you are first. Use your own name and email:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Then create the project, save a first version and start a branch called `first-feature`:

```powershell
mkdir my-first-app
cd my-first-app
git init -b main
git commit --allow-empty -m "First commit"
git switch -c first-feature
claude
```

The last line opens Claude Code inside the project. If it asks whether you trust this folder, say yes, because you just made it.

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
Run the app and test it like a user would. Tell me how to open it, and fix any bugs you see.
```

### 6. Put it on GitHub (optional)

In a new PowerShell window, install the GitHub tool:

```powershell
winget install --id GitHub.cli -e
```

Open another new window, sign in with `gh auth login`, go back to the project folder and create a private copy of `main` on GitHub:

```powershell
cd my-first-app
gh repo create my-first-app --private --source . --remote origin
git push -u origin main
```

Then type this in Claude Code:

```text
/gstack-ship
```

It tests the work, uploads your branch and opens a pull request, which is a page showing your changes for approval. Typed on its own, it stops there and does not publish the app.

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
| “not recognized” or “command not found” | Close every terminal window and open a new one. If it continues, install that program again. For `claude`, see [Claude Code’s fix page](https://code.claude.com/docs/en/troubleshoot-install). |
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
- [Claude Code setup](https://code.claude.com/docs/en/setup)
