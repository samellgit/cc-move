# cc-move

Move or rename a project directory **without breaking Claude Code**.

Claude Code keys a project's chat history, memory, and per-project config to
the project's *absolute path*. If you just `mv` the directory:

- `~/.claude/projects/<encoded-path>/` (history + the `memory/` dir) is orphaned
- the project's entry in `~/.claude.json` is orphaned
- `claude --resume` refuses your existing sessions — the transcript has the old
  working directory baked in: *"This conversation is from a different directory."*

`cc-move` does the move **and** fixes all three, so your chats keep working.

## Usage

```
cc-move <old-path> <new-path>
cc-move --dry-run <old-path> <new-path>
```

Example:

```
cc-move ~/projects/myapp ~/projects/work/myapp
```

## What it does

1. Moves the project directory.
2. Runs `git worktree repair` if it's a git repo (best-effort).
3. Renames `~/.claude/projects/<old-encoded>` → `<new-encoded>` — carries your
   chat history and memory.
4. Rewrites the working directory baked into every transcript `.jsonl` so
   `claude --resume` accepts them from the new path.
5. Rekeys the project's entry in `~/.claude.json` (backed up first).

Run with `--dry-run` first to see exactly what it will touch.

## Requirements

- Python 3.8+ (standard library only — nothing to install)
- Linux / macOS

## Install

```
chmod +x cc-move
# put it on your PATH, e.g.:
ln -s "$PWD/cc-move" ~/.local/bin/cc-move
```

## Notes & limitations

- Assumes Claude Code's standard storage-dir encoding (every `/` in the path
  becomes `-`).
- The `cwd` rewrite is boundary-aware (`/x/proj` won't clobber `/x/proj-other`).
- Complex multi-worktree git setups may still need a manual
  `git worktree repair`.
- `~/.claude.json` is backed up to `~/.claude.json.cc-move-bak-<timestamp>`
  before any change.

## License

MIT — see [LICENSE](LICENSE).
