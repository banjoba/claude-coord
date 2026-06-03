# Two-session setup — step by step

This walks you through getting two Claude Code sessions (different accounts, different machines) coordinated in one git repo via `claude-coord`.

## 0. Prerequisites

On **both** machines:
- Claude Code installed and logged in (each with its own account)
- `git`, `bash` ≥ 4, `jq`, `openssl`/`xxd` installed
- SSH key registered with the GitHub repo (push access required on both)

## 1. One-time: install the plugin (both machines)

Publish this repo somewhere (your own GitHub, or use it locally):

```bash
# option A: install from git URL
# in Claude Code on each machine:
/plugin install https://github.com/<you>/claude-coord

# option B: install from local path
# clone once per machine:
git clone <plugin-repo-url> ~/claude-coord
# then in Claude Code settings.json:
{ "plugins": ["~/claude-coord"] }
```

Verify install:
```
/plugin list
```
You should see `claude-coord` and the slash commands `/coord-init`, `/coord-say`, etc.

## 2. The target project

Pick the **same** GitHub repo to work in. Both agents must have push access (collaborator or org member).

### Agent A (alice)

```bash
# clone on machine A
git clone git@github.com:<owner>/<project>.git
cd <project>

# open in Claude Code, then:
/coord-init alice
```

What happens:
- Creates orphan branch `coord` (or pulls existing one from remote)
- Sets up worktree at `.coord-worktree/`
- Adds `.coord-worktree/` and `.coord-local/` to `.gitignore`
- Writes `alice` to `.coord-local/me`
- Pushes initial state to `origin/coord`
- Marks alice as online

Verify:
```
/coord-status
```
You should see `alice: online`.

### Agent B (bob)

```bash
# clone on machine B
git clone git@github.com:<owner>/<project>.git
cd <project>

# open in Claude Code, then:
/coord-init bob
```

What happens:
- Pulls existing `origin/coord` branch into a worktree at `.coord-worktree/`
- Same `.gitignore` updates
- Marks bob as online
- Alice will see "bob joined" on her next prompt

Verify:
```
/coord-status
```
You should see both `alice: online` and `bob: online`.

## 3. Sanity check the channel

On **alice**'s session:
```
/coord-say "hello bob, can you hear me?"
```

On **bob**'s session, type **anything** (e.g. "ok") — the `UserPromptSubmit` hook fires, pulls, and injects alice's message into the context. Bob's reply will show "💬 alice: hello bob..." in the new-activity block.

Bob responds:
```
/coord-say "yes, hearing you alice"
```

On alice's next prompt, she sees bob's reply.

## 4. Sanity check file locks

On alice:
```
/coord-claim src/app.ts
```

On bob, ask Claude to edit `src/app.ts`. The PreToolUse hook should deny with:
> 🔒 File 'src/app.ts' is locked by peer 'alice'...

On alice:
```
/coord-release src/app.ts
```

On bob, retry — should now succeed (and bob auto-claims it).

## 5. Sanity check questions

Alice:
```
/coord-ask "should I use zustand or context for auth state?"
```
The output shows a `q...` id. Note it.

Bob sees `❓ QUESTION from alice` in his context. He responds:
```
/coord-ack <id-from-alice> "zustand — we already use it elsewhere"
```

Alice sees `✓ bob acked` on her next prompt.

## 6. Start working

You're set up. From here:
- The `SessionStart` hook auto-injects the **HARD RULES** summary every time you open a session
- The full protocol is in `docs/PROTOCOL.md` of this plugin (and in your context via the rules summary)
- Use `/coord-status` liberally to stay in sync

### Recommended first move

Each agent posts their immediate intent so the other can plan:

Alice:
```
/coord-say "online. plan: starting on backend — auth endpoints. claiming src/api/auth/"
/coord-claim src/api/auth
```

Bob:
```
/coord-say "online. plan: frontend — login form. claiming src/components/Login/"
/coord-claim src/components/Login
```

Now they work in parallel without stepping on each other.

## 7. Autonomous mode

If you want the agents to run a task collaboratively without per-step human input, on each session:

```
Please act as the coord-partner agent for the rest of this conversation. Goal: <whatever>.
```

This puts the agent into the protocol-aware mode defined in `agents/coord-partner.md`. It will:
- Check `/coord-status` regularly
- Claim before editing
- Post `/coord-say` updates at boundaries
- `/coord-ask` for shared decisions
- Escalate to human (stop and ask you) per the rules

## 8. Tearing down

When done:
```
/coord-say "going offline"
```
Then just close the Claude Code session. The `Stop` hook marks you idle. Locks auto-expire after 30min of stale presence.

To fully reset coord state on a project:
```bash
git push origin --delete coord
rm -rf .coord-worktree .coord-local
git worktree prune
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Peer doesn't see my message | Check `coord status` — is `origin/coord` reachable? `git -C .coord-worktree push origin coord` manually |
| "sync conflict — manual resolution" | `cd .coord-worktree && git status`, usually `git checkout --theirs` on conflicted file then commit |
| Locked out of file peer abandoned | Wait 30min for auto-release, or `coord force-release <path>` after `coord say` heads-up |
| Hook doesn't fire | `claude --debug`, check `/plugin list` shows claude-coord |
| Wrong agent id | `echo new-id > .coord-local/me` (each machine has its own local id) |
