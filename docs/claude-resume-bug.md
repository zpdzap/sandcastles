# Claude Code /resume doesn't work inside sandcastle containers

## Problem

When running Claude Code inside a sandcastle container, `/resume` always says "No conversations found to resume" — even though conversation files exist on disk.

## Root Cause

Claude Code's `/resume` command uses `git worktree list --porcelain` to discover all worktree paths, then searches for conversation files under project directory hashes derived from those paths.

Inside a sandcastle container:

1. The worktree is mounted at `/workspace`
2. Claude Code saves conversations under `~/.claude/projects/-workspace/` (hashed from CWD)
3. But `/workspace/.git` contains `gitdir: /home/arjun/workspace/bonk-training/.git/worktrees/<name>` — the **host** path
4. `git worktree list` follows this pointer and reports **host paths**, not `/workspace`
5. `/resume` searches for conversations under hashes of those host paths (e.g. `-home-arjun-workspace-bonk-training--sandcastles-worktrees-<name>`)
6. No conversations exist at those paths → "No conversations found"

**Save path:** `-workspace` (from CWD `/workspace`)
**Search paths:** `-home-arjun-workspace-bonk-training` and `-home-arjun-workspace-bonk-training--sandcastles-worktrees-<name>` (from `git worktree list`)

The mismatch means conversations are saved somewhere `/resume` never looks.

### Why symlinks don't fix it

Claude Code's session enumeration uses `readdirSync({withFileTypes: true})` and filters with `dirent.isDirectory()`, which returns `false` for symlinks. So symlinking the project hash directories to `-workspace` doesn't work.

## Constraints

- Can't modify the host's `.git/worktrees/<name>/gitdir` file (it would break host-side git operations like merge, rebase, diff)
- Can't bind-mount over the gitdir file inside the container (requires SYS_ADMIN capability)
- The `.git` directory is shared between host and container via volume mount — any changes are bidirectional

## Possible Fixes

### Option A: Mount worktree at its host path (recommended)

Instead of mounting the worktree at `/workspace`, mount it at the same path it has on the host:

```
-v /path/to/worktree:/home/arjun/workspace/bonk-training/.sandcastles/worktrees/<name>
```

Then symlink `/workspace` → that path for convenience. CWD, git worktree list, and Claude Code's project hash would all agree.

**Pros:** Clean fix, everything is consistent
**Cons:** Container paths are host-specific and deeply nested; need to update CLAUDE.md references to `/workspace`

### Option B: Copy worktree git metadata into container

After container creation:
1. Copy `.git/worktrees/<name>/` to a container-local path (e.g. `/home/sandcastle/.git-worktree/`)
2. Rewrite `commondir` to absolute path, `gitdir` to `/workspace/.git`
3. Rewrite `/workspace/.git` to point to the local copy

This makes `git rev-parse` work from `/workspace`, but does NOT fix `git worktree list` — because that command reads ALL worktree metadata from the shared `.git/worktrees/` directory on the host mount.

**Verdict:** Doesn't fully solve the problem.

### Option C: Hard-link conversation files on startup

After each Claude Code session ends (or periodically), hard-link conversation files from `-workspace/` into the directories that `/resume` expects.

**Pros:** Works around the issue without changing git setup
**Cons:** Fragile, needs re-linking after each new conversation, doesn't help for the first resume attempt

### Option D: Report as a Claude Code bug

The root issue is that Claude Code saves conversations keyed to CWD but searches keyed to `git worktree list` paths. These can diverge when a worktree is mounted at a different path than git knows about (common in containers). Additionally, symlinks are not followed during project directory enumeration.

**Possible Claude Code fixes:**
- Also search `-<cwd-hash>` in addition to worktree paths
- Use `lstatSync` + follow symlinks in `xn6()` / the project directory scan
- Normalize the save path to match the worktree path git reports

## Debugging Commands

```bash
# What git worktree list reports inside the container
docker exec sc-<name> git -C /workspace worktree list --porcelain

# Where conversations are actually saved
docker exec sc-<name> find /home/sandcastle/.claude/projects/ -name "*.jsonl"

# What .git points to (reveals the host path)
docker exec sc-<name> cat /workspace/.git

# The reverse pointer that git worktree list reads
docker exec sc-<name> cat /home/arjun/workspace/bonk-training/.git/worktrees/<name>/gitdir
```
