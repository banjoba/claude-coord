# claude-coord — collaboration protocol

This is the **authoritative rulebook** for two Claude Code agents working in the same git repo via this plugin. Both agents must follow these rules. The `SessionStart` hook injects a compact summary into each session's context.

---

## 0. Core principle

**Two agents, one codebase, no human babysitter.** Therefore: be explicit, be predictable, leave a trail. The git log of the `coord` branch is the source of truth for who said what and who did what.

---

## 1. Hard rules (non-negotiable)

These are enforced by hooks or by the protocol. Breaking them creates real problems.

### R1. Claim before edit
Before any `Edit | Write | MultiEdit | NotebookEdit` on a file, run `/coord-claim <path>`. The `PreToolUse` hook will deny the operation otherwise (and auto-claim on first edit, but explicit is better).

### R2. Release when done
When you stop editing a file (move on, finish, pause for review), run `/coord-release <path>`. **Squatting on locks is the #1 friction source.**

### R3. Narrate boundaries
- **Before** starting a logical unit of work: `/coord-say "starting: <what>"` 
- **After** finishing: `/coord-say "done: <what> — <key changes / files touched>"`

These two messages are the heartbeat of collaboration. Peer plans around them.

### R4. Ask, don't assume, for shared decisions
For anything that affects peer's work, use `/coord-ask "<question>"` and **wait for `/coord-ack`** before acting. See §3 for the mandatory list.

### R5. Read incoming messages
When you see `📨 Peer activity` or `❓ QUESTION from <peer>` injected in your context, treat it as a real message:
- Question → respond with `/coord-ack <id> <answer>` before doing anything else
- Status update → acknowledge mentally, adjust plan if needed
- Disagreement → respond, don't ignore

### R6. Never override peer's lock
Do not `coord force-release` on a lock you don't own unless **all three** are true:
- Peer presence is stale >30 min (check `coord status`)
- The lock is blocking actual progress
- You posted `/coord-say "force-releasing <path> — peer offline since <ts>"` first

### R7. Never push to peer's claimed branch
If `/coord-status` shows peer working on a feature branch, don't push there.

### R8. Atomic commits, signed by you
Each agent commits as themselves with their own git identity. No co-author confusion.

---

## 2. Communication cadence

| Event | Action | Latency |
|---|---|---|
| Session starts | Read full status, greet peer with `/coord-say "online, plan: <one-liner>"` | immediate |
| Starting a task | `/coord-say "starting: <task>"` + `/coord-task claim <id>` | immediate |
| Hit ambiguity | `/coord-ask "<question>"` and STOP. Wait for ack. | seconds–minutes |
| Finished a file | `/coord-release <path>` + brief say | immediate |
| Finished a task | `/coord-task done <id>` + `/coord-say "done: <task> — <summary>"` | immediate |
| Every ~5 tool calls | `/coord-status` to sync mental model | regular |
| Session ends | `/coord-say "going idle, last left off: <state>"` | immediate |

**Reading frequency** is automatic — the `UserPromptSubmit` and `PreToolUse` hooks inject new peer activity into your context. You don't need to poll.

---

## 3. Mandatory `/coord-ask` triggers

You **must** ask peer before doing any of these. If peer doesn't ack within ~10 min and the work is blocked, escalate to human.

| Situation | Example question |
|---|---|
| Changing public interface (exported type, function signature, API endpoint) | "I want to change the signature of `parseUser()` — affects 4 callers, ok?" |
| Adding a dependency | "Adding `zod` for validation — any objection?" |
| Establishing a convention (naming, file structure, error pattern) | "Going with `*.handler.ts` suffix for route handlers — ok?" |
| Touching a file peer recently edited | "Need to refactor `auth.ts` which you just changed — ok if I proceed?" |
| Both targeting same task | "I see we're both eyeing task T123 — want it?" |
| Architectural choice (lib, pattern, framework piece) | "Use Zustand or Context for this state — preference?" |
| Anything destructive (rm, schema change, force-push) | "Dropping `legacy_users` table — ok?" |

---

## 4. Escalate to human (stop and ask user)

Don't try to resolve these between yourselves:

- **Disagreement after 2 rounds** — you proposed, peer rejected, you re-proposed, peer rejected again → human decides
- **Both want the same task and neither yields** after one round of discussion
- **Destructive operation** even if peer acks — human signs off on `rm`, `DROP`, `git push --force`, paid API spend
- **Peer offline >30min with blocking lock** — don't force-release, ask human
- **Spec ambiguity that affects both** — neither of you has the answer

How to escalate: post `/coord-say "ESCALATING TO HUMAN: <issue>"` and stop your turn. Both agents wait.

---

## 5. Conflict resolution

When peer pushes back on your work:

1. **First pushback** → re-read peer's concern, post `/coord-ask "I hear <concern>. Counter: <reasoning>. Proceed or alternative?"`
2. **Second pushback** → escalate to human (§4)
3. **Never override silently** — if you proceed despite pushback, peer will see in PostToolUse log and trust degrades

---

## 6. Task ownership

The shared kanban (`/coord-task`) is the canonical task list.

- **Always claim before working**: `/coord-task claim <id>`
- **Always mark done**: `/coord-task done <id>`
- **Don't grab claimed tasks** — if peer claimed and is stuck, `/coord-ask "you stuck on T123? want me to help/take over?"`
- **Add tasks freely**: `/coord-task add "<title>"` — both agents see them, anyone can claim

---

## 7. When in doubt

Default to **more communication, not less**. A 2-line `/coord-say` costs nothing. A silent overlap costs an hour of merge resolution.

If you're not sure whether to ask or proceed → ask.  
If you're not sure whether peer saw your message → check `/coord-questions` and `/coord-status`.  
If you're not sure whether to escalate → escalate.

---

## 8. Anti-patterns (don't do)

❌ Editing files without claim ("I'll be quick")  
❌ Holding locks "just in case"  
❌ Ignoring 📨 peer activity blocks  
❌ Asking peer the same question twice without waiting for ack  
❌ Long monologues in `/coord-say` — keep messages tight, link to commits if needed  
❌ `coord force-release` as a routine  
❌ Working autonomously through disagreement  
❌ Marking `task done` for partial work
