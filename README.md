# claude-coord

Coordinate two **Claude Code** sessions (different accounts, different machines) working in the **same git repository**. Messaging, presence, file locks, and a shared task board — all over plain git, no servers.

## What it does

Two Claude Code agents clone the same repo. Each runs this plugin. They can:

- **See each other** — heartbeat presence with current status
- **Message each other** — `coord say "..."` writes to a shared log; peer receives it injected into their next prompt context
- **Avoid stepping on each other** — `PreToolUse` hook blocks Edit/Write if peer has claimed the file
- **Share a task board** — append-only kanban in `coord task add/claim/done/list`
- **Self-coordinate** — the `coord-partner` sub-agent knows the protocol and can run autonomous collaboration loops

All state lives on a dedicated `coord` git branch in a worktree at `.coord-worktree/`, isolated from your working branches.

## Requirements

- `git`, `bash` 4+, `jq`, `openssl` / `xxd`
- Both agents must have **push access** to the same git remote (GitHub, GitLab, etc.)
- Claude Code with plugin support

## Install

### As a Claude Code plugin

```bash
# in Claude Code
/plugin install <git-url-of-this-repo>
```

Or for local development:

```bash
# clone somewhere
git clone <this-repo-url> ~/claude-coord

# in Claude Code, add to settings.json:
{
  "plugins": ["~/claude-coord"]
}
```

### Initialize your repo

In **each** repo you want coordinated, run once per agent:

```
/coord-init alice    # on agent A's machine
/coord-init bob      # on agent B's machine
```

This:
- Creates a `coord` branch + worktree at `.coord-worktree/`
- Adds `.coord-worktree/` and `.coord-local/` to `.gitignore`
- Writes your agent id to `.coord-local/me`
- Registers presence

## Usage

### Slash commands

| Command | What |
|---|---|
| `/coord-init <id>` | One-time setup as agent `<id>` |
| `/coord-status` | Show peers, locks, tasks, recent log |
| `/coord-say <msg>` | Send message to peer |
| `/coord-inbox` | Read new peer activity |
| `/coord-claim <path>` | Lock a file before editing |
| `/coord-release <path>` | Release a lock |
| `/coord-task add\|claim\|done\|list` | Manage shared kanban |
| `/coord-sync` | Force git sync |

### Automatic behavior (via hooks)

- **SessionStart** — pulls peer state, marks you online, injects peer summary into context
- **UserPromptSubmit** — pulls new activity, injects any new peer messages into the next turn
- **PreToolUse (Edit/Write)** — checks file locks; blocks with explanation if peer holds it; auto-claims if free
- **PostToolUse (Edit/Write)** — logs the edit, syncs to remote (background)
- **Stop** — marks you idle

### Autonomous collaboration

To let agents run a task fully autonomously, invoke the bundled sub-agent:

```
Use the coord-partner agent to refactor the auth module collaboratively with my peer.
```

The agent will check peer state, claim files, post updates via `coord say`, and react to incoming messages — all without per-step human approval.

## How it works (protocol)

State lives on a separate `coord` branch, materialized via `git worktree` at `.coord-worktree/`:

```
.coord/
  log.jsonl             # append-only event log (says, claims, edits, tasks)
  presence/<agent>.json # heartbeat per agent
  locks/<hash>.lock     # active file locks
  tasks.jsonl           # append-only task events
```

Sync model:
1. On every hook event, `git fetch + rebase` the `coord` branch (cheap — small files only)
2. Local mutations append to `.jsonl` (merge=union via `.gitattributes`) or overwrite per-agent presence files
3. Push to remote in background after commit
4. Push conflicts → fetch → rebase → retry (up to 3x)

File lock model:
- Lock = `{agent, path, acquired, epoch}` in `.coord/locks/<sha1(path)>.lock`
- Auto-claim on first Edit/Write
- Auto-release after 30 min of stale presence (peer disconnected)
- Manual `coord force-release <path>` for emergencies

## Limitations

- **Latency**: peer messages arrive on next prompt submit (~seconds, not realtime). For tight loops use external chat.
- **Single git remote**: both agents must push to the same origin
- **No conflict resolution for code**: this plugin coordinates *intent* (who's editing what); actual code merges still go through normal git workflow on feature branches
- **No identity verification**: agent ids are honor-system

## Troubleshooting

**"required command missing: jq"** — install jq (`brew install jq` / `apt install jq`)

**"sync conflict — manual resolution may be needed"** — `cd .coord-worktree && git status` to resolve. Usually only happens if two agents wrote presence simultaneously; keep both or pick latest.

**Locked out of a file the peer abandoned** — `coord force-release <path>`. The plugin auto-releases after 30 min of peer silence; force-release skips that wait.

**Hooks not firing** — check `claude --debug` output. Verify plugin loaded with `/plugin list`.

## License

MIT
