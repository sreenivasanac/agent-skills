# This Mac

Part of my agent instructions (`~/.agents/AGENTS.md`). Read this before: the Obsidian vault, or a path macOS blocks.

- macOS blocks agents from `~/Library/Containers`, the Trash and root-owned paths. Don't retry: give me `open -R <path>` for Finder, or the exact `sudo` command.
- The Obsidian vault is `<path to your vault>`; add it to the agent as a working folder so reads and edits there need no prompt. Try a direct read first. If macOS answers "operation not permitted" (the agent's app lacks Full Disk Access, or was not restarted after the grant), use the `obsidian` CLI, which goes through the running Obsidian app, and tell me once.
- The route to Obsidian is the `obsidian` CLI, with `vault=<vault name>` as the first parameter when more than one vault exists. Rename, move and delete notes with it (`obsidian rename`, `move`, `delete`), never `mv` or `rm`, so links are updated and deletes go to Obsidian's trash. Use it too for backlinks, tags, tasks, properties and Bases. Read, search and edit note text as files when direct access works. Syntax: `obsidian help <command>`.
