# flote

**Quick notes for macOS, saved as Markdown.**

Press **⌥⌘N** to open a floating note from any app. When you want to browse or organise your notes, open the workspace from the menu bar. Notes live in a local folder you choose, including an Obsidian vault.

**flote is in active development. The current release is freeware for personal and professional use.**

**[Download flote for macOS](https://github.com/NurNichtWilly/flote-releases/releases/latest)** · [Release notes](RELEASE-NOTES.md)

flote 4.4 · macOS 14 or later · Apple Silicon and Intel

![The flote Paper workspace showing a coastal notebook and a Markdown note with checkboxes, nested lists and a quote](screenshots/workspace-paper.png)

## What you can do

- **Capture and edit.** Open a floating note with **⌥⌘N**. Write Markdown with live formatting, nested lists, checkboxes and images. Use the slash menu for templates and editing commands.
- **Find and organise notes.** Open Quick Search with **⌥⌘S**, or browse the workspace with full-text search, tag filters and favourites. Choose a Clear or Paper workspace style. Workspace search stays in place when you switch tools.
- **Use Obsidian or the terminal.** Open the same Markdown files in Obsidian or work with them using the bundled CLI. When you change collections, you can move your notes and images and preview supported link updates. [Obsidian and CLI guide](VAULT-AND-CLI.md)
- **Track tasks and time.** Work with Markdown tasks and optional Apple Reminders integration. Start a timer from a task or the menu bar, review daily and weekly totals, and export to CSV. Pomodoro and Sit / Stand run independently of task time.
- **See your calendar.** Connect Apple Calendar to see upcoming events from selected calendars in the workspace.
- **Dictate and transcribe.** Dictate into notes or use optional system-wide Fn dictation on supported Macs. Meeting capture is experimental and can record a local transcript with optional audio retention. [Dictation guide](DICTATION.md) · [Meeting setup](MEETINGS.md)
- **Add AI when you want it.** Keyword search works offline. Optional features include semantic search, chat with notes, tag suggestions and daily reports. The compact chat scrolls related notes with the conversation in short windows. Local model options and cloud providers depend on the feature and your settings. [AI setup](AI-GENERATION.md) · [Daily reports](DAILY-REPORTS.md)

## Screenshots

![A floating Markdown note with checkboxes and nested lists beside Quick Search results for “tide”](screenshots/capture-and-search.png)

[View the floating editor](screenshots/floating-markdown-note.jpg) · [View Quick Search](screenshots/quick-search.jpg)

<details>
<summary>Workspace in the Clear style with Dark appearance</summary>

![The flote workspace with the Clear style and Dark appearance](screenshots/workspace-clear-dark.png)

</details>

## Install and update

1. Download the DMG from the [latest release](https://github.com/NurNichtWilly/flote-releases/releases/latest).
2. Quit any running copy of flote and drag **flote.app** into **Applications**.
3. Open flote. The app is ad hoc signed without Apple notarization, so macOS may ask you to approve it in **System Settings → Privacy & Security**.

After installation, choose **Check for Updates…** from the menu bar or Settings. The update feed and downloads are signed. Automatic checks and installation are opt-in. If you have a version older than 3.7, install the current DMG manually to join the public update channel.

## Development and feedback

Feature suggestions are welcome. For a bug report, include the flote version, macOS version and steps to reproduce it. Use sample text for reports involving notes or transcripts. [Open an issue](https://github.com/NurNichtWilly/flote-releases/issues/new) · [Follow releases](https://github.com/NurNichtWilly/flote-releases/releases)

This repository hosts downloads and documentation. The app source is maintained privately. The license terms apply to the release you download. Third-party components retain their own licenses. [Freeware license](LICENSE.txt) · [Third-party notices](THIRD_PARTY_NOTICES.md)
