# Guide 02: Reusable Prompt Templates for Everyday Tasks

Clear prompts prevent CLI agents from guessing or over-editing your files. Every strong CLI prompt includes four parts: **Goal**, **Target Files**, **Constraints**, and **Output Format**.

## 1. The Four-Part Prompt Formula

```text
Goal: [What you want accomplished]
Target: [Exact file names or folder path]
Constraints: [What the agent must NOT touch or change]
Output: [How you want the result presented or saved]
```

## 2. Copy-Paste Templates

### Template A: Inspect & Summarize a Folder (Read-Only)
Use this first when working in an unfamiliar directory so the agent makes zero changes.

```text
Inspect all files inside the current folder without modifying or deleting anything.
List each file name, explain its purpose in one sentence, and highlight any missing documentation or setup files.
```

### Template B: Clean & Format Raw Text or Transcripts
Useful for turning messy notes, meeting transcripts, or video scripts into clean Markdown.

```text
Read `raw-notes.txt` and create a new file named `cleaned-notes.md`.
Fix punctuation, remove filler words, and organize the content with clear Markdown headings.
Do not delete or overwrite `raw-notes.txt`. Keep all original facts and numbers intact.
```

### Template C: Batch-Rename Files Safely (Plan First)
Prevents accidental overwrites when organizing media, documents, or downloads.

```text
Look at all files in `./assets/`. Propose a consistent lowercase-with-hyphens naming scheme for them.
Show me a before-and-after table first and wait for my confirmation before renaming any files.
```

### Template D: Draft Documentation From Existing Files
Helps generate beginner guides or README sections grounded in actual project files.

```text
Read the scripts and configuration files in this directory.
Draft a beginner-friendly `SETUP.md` explaining prerequisites, folder structure, and step-by-step usage.
Do not invent features or flags that are not present in the existing files.
```

## 3. Common Mistakes to Avoid

- **Vague requests:** *"Clean up my project"* gives the agent permission to delete or restructure things unpredictably. Always specify exact target files.
- **Skipping the plan step:** For multi-file tasks, require the agent to list proposed changes before executing them.
- **Overwriting originals:** Ask the agent to write output to a *new* file (`output.md`) rather than replacing your source file in place.

## Next Step

Before letting an agent execute multi-file edits, review **[Guide 03: Pre-Flight Safety Checklist](03-safe-workflow-checklist.md)**.
