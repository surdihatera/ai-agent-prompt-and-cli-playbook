# Guide 03: Pre-Flight Safety Checklist

Use this quick checklist before running any terminal AI agent on a folder that contains real work, scripts, or personal documents.

## 1. Before Launching the Agent

- [ ] **Check your working directory:** Run `pwd` (or check the terminal prompt path) to confirm you are inside a dedicated project folder—not your user root or Desktop.
- [ ] **Back up or commit first:** If the folder uses Git, verify `git status` shows a clean state or copy the folder to a backup location.
- [ ] **Remove sensitive files:** Ensure API keys, `.env` files, passwords, and private financial or personal records are not stored inside the directory you give the agent access to.

## 2. During the Session

- [ ] **Start with a read-only inspection:** Ask the agent to summarize files and propose a plan before granting write permissions.
- [ ] **Limit scope to named files:** Reference specific files (for example, `notes.txt` or `./drafts/`) instead of saying "fix everything in this folder."
- [ ] **Review every diff:** Inspect proposed additions (`+`) and deletions (`-`) before approving file edits or shell commands.

## 3. After the Agent Finishes

- [ ] **Verify outputs manually:** Open newly created or edited files to confirm formatting, accuracy, and that no important content was accidentally removed.
- [ ] **Check for leftover temporary files:** Run `ls` to make sure no unwanted scratch files remain in your project directory.
- [ ] **Record clean changes:** If using Git, review `git diff` and commit your verified updates with a clear description.

## Return to Overview

- **[Back to Project README](../README.md)**
