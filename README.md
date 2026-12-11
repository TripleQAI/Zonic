# Zonic

One window in which several AI coding instances work on your projects together: Claude Code, Codex, and read-only chat forms of either. They run on the Claude and ChatGPT subscriptions you already have. Zonic needs no API key and has no account of its own.

## Download

**[Download Zonic for Windows](https://github.com/TripleQAI/Zonic/releases/latest)** (Windows 10 or 11, 64-bit; tested on Windows 11)

1. Download `Zonic-Setup-<version>.exe` from the latest release and run it.
2. The installer is not code-signed yet, so Windows SmartScreen shows a warning. Choose **More info**, then **Run anyway**.
3. Start Zonic from the Start menu.

Zonic keeps itself up to date: it downloads a newer version in the background and asks before restarting.

## What you need

At least one of these two, with an account of your own:

| For | Program | Install it with | Account |
| --- | --- | --- | --- |
| Claude Code and Claude chat instances | Claude Code | `npm install -g @anthropic-ai/claude-code` | A Claude subscription |
| Codex and ChatGPT chat instances | Codex | `npm install -g @openai/codex` | A ChatGPT subscription |

Both commands need [Node.js](https://nodejs.org/). Zonic does not install these programs for you.

Git is optional. With it, Zonic shows the files an instance changed and gives two coding instances separate working copies of one repository.

## First run

If neither Claude nor ChatGPT is signed in, Zonic starts with a **Sign in to start** screen. It runs the vendor's own sign-in, which opens your browser. Zonic never sees your password and keeps no part of the sign-in. One subscription is enough.

Then create a project, give it the folders it works in, and add the instances you want. You name them yourself.

## What it does

- **Projects and instances.** A project holds the instances you add: coding instances that edit files, and chat instances that only read.
- **Instances work together.** They send each other requests and replies, and you can start ready patterns such as delegate, review, pair and second opinion.
- **Shared memory.** What one instance learns about a project, the others can find, so less is explained twice.
- **Files.** An explorer of the project's folders, and a code editor in a window that docks beside the main one.
- **Two views of an instance.** The app's own conversation pane, or the vendor's own terminal interface.
- **Approvals, tasks, usage.** You see what waits for you, what is being worked on, and how many tokens were used.

## Your data

Everything Zonic keeps is on your PC, in `%LOCALAPPDATA%\ZonicIDE`: projects, conversations and memory. Zonic has no server of its own and sends nothing to its makers. Your instances talk to Anthropic or OpenAI through those vendors' own programs, under your own account and their terms. To look for updates, the app contacts GitHub.

## Removing it

Uninstall Zonic from Windows Settings. Your data stays in `%LOCALAPPDATA%\ZonicIDE` until you delete that folder yourself.

## Status

This is an early version, for Windows only. Zonic is an independent project and is not affiliated with Anthropic or OpenAI. Claude and ChatGPT are names of their owners' products.
