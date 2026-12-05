# Guide 04: Real-World Troubleshooting Examples for Beginners

Even with clear prompts, beginners occasionally run into terminal errors, misplaced files, or overly broad edits. Below are practical fixes for the most common issues when working with CLI AI agents.

## 1. "Command Not Found" or Wrong Directory Errors

**What happened:** You typed a command or launched an agent, and the terminal responded with `command not found` or could not locate your files.

**How to fix it:**
1. Check your current folder path with `pwd` (Windows PowerShell, Mac, or Linux).
2. List the files in your current directory with `ls` to verify your target files are actually there.
3. Move into the right project directory first:
   ```bash
   cd path/to/your-project
   ```
4. If a CLI tool is newly installed, close and reopen your terminal window so your system refreshes its command paths (`PATH`).

## 2. The Agent Edited the Wrong Section or Over-Modified a File

**What happened:** You asked the agent to update a paragraph or format notes, and it accidentally rewrote or deleted other parts of the file.

**How to fix it:**
- **If you use Git:** Check what changed with `git diff`, then restore the original file cleanly:
  ```bash
  git checkout -- filename.md
  ```
- **If you do not use Git:** Use your editor's Undo shortcut (`Ctrl + Z` on Windows/Linux, `Cmd + Z` on Mac) or restore from the backup copy you made before starting.
- **How to prevent it next time:** Reference exact section headings or line ranges in your prompt, and ask the agent to write output to a *new* file (`draft-output.md`) first.

## 3. Large Tasks Stall, Time Out, or Lose Track of Details

**What happened:** You asked the agent to summarize, rename, or clean 50 files at once, and the output became incomplete or inconsistent.

**How to fix it:**
Split the job into three smaller passes:
1. **Inventory pass:** *"List all `.txt` files in `./notes/` and count how many lines each file has."*
2. **Pilot pass:** *"Process only the first 3 files into `./cleaned/` using our formatting rules so I can review the result."*
3. **Batch pass:** Once the pilot files look right, run the exact same prompt on the remaining files in small groups of 5–10.

## 4. Accidental Sensitive File Exposure

**What happened:** You realized a folder contains `.env` files, API keys, or private documents after launching a CLI session.

**How to fix it:**
1. Exit the CLI agent session immediately (`Ctrl + C` or `/exit`).
2. Move private files or `.env` credentials into a separate directory outside your working folder.
3. If an API key was printed or pasted into an external session, rotate (regenerate) that key in your provider's dashboard as a precaution.

## Return to Overview

- **[Back to Project README](../README.md)**
