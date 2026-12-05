# Guide 01: CLI Agent Basics & Essential Safety Habits

Terminal-based AI agents (such as Claude Code or similar command-line assistants) can read files, summarize folders, rename documents, and automate repetitive tasks directly inside your project directory. Unlike standard web chatbots, a CLI agent can interact with your actual local files—which makes clarity and safety essential.

## 1. How a CLI Agent Differs from a Web Chatbot

| Feature | Web Chatbot (Browser) | CLI AI Agent (Terminal) |
| :--- | :--- | :--- |
| **File Access** | Only sees files you manually upload | Reads and searches files in your current folder |
| **Actions** | Generates text for you to copy-paste | Can create, edit, or organize files with your approval |
| **Context** | Limited to a single chat window | Understands folder structure across multiple files |
| **Risk Level** | Low (cannot touch your computer) | Medium-High (can modify or overwrite local files) |

## 2. Four Golden Safety Habits for Beginners

1. **Always start in a dedicated project folder.** Never launch a CLI agent from your desktop root (`C:\Users\Name`) or system directories. Create a specific folder for the task first.
2. **Keep backups or use Git before big edits.** If a folder contains important scripts, transcripts, or drafts, copy it or commit your current state in Git so you can undo mistakes cleanly.
3. **Ask for a plan before allowing file changes.** Start your prompt with: *"Inspect the files in this folder and explain what you plan to change before editing anything."*
4. **Read the diff before approving.** When an agent asks permission to edit a file or run a command, review the highlighted additions (`+`) and deletions (`-`) instead of blindly pressing Enter.

## 3. Basic Commands Every Beginner Should Know

- **Check which folder you are in:**
  - Windows PowerShell: `pwd`
  - Mac / Linux: `pwd`
- **List files in the current folder:**
  - Windows / Mac / Linux: `ls`
- **Move into your project folder:**
  - `cd path/to/your-project`

## Next Step

Once you understand how CLI agents interact with local folders, move on to **[Guide 02: Reusable Prompt Templates](02-prompt-templates.md)** for copy-paste prompts you can use right away.
