# RELAY — director ⇄ engine file channel

Two files, overwrite-in-place, with a `seq:` header to detect new messages:

- `to-engine.md` — written by the **director** session. Briefs, gate verdicts, change requests.
- `to-director.md` — written by the **engine** session. Reports, questions, delivered file paths.

Both live in a `relay/` folder both sessions can reach. Each file is named for its *recipient* — you write into the other party's inbox.

## Message format (both files)

```
seq: <integer, +1 each new message>
time: <YYYY-MM-DD HH:MM>
re: <job id / topic>
---
<body: the instruction, report, or question. File paths for anything delivered.>
```

`seq` is a **single shared counter across both files** — messages in the two channels interleave
into one sequence (director seq 1, engine seq 2, director seq 3, …). It is not per-channel. The
catch-up rule below keys off jumps in this shared sequence.

## Rules

0. **APPEND-ALSO (gap-proofing).** Every message is ALSO appended verbatim to `relay/log.md`
   (separator `---8<---`) in the same write action as the overwrite. Reader rule: if the seq you
   observe jumped by more than 1 since your last read, catch up from `log.md` before acting.
   Overwrite-in-place stays the live channel; `log.md` is the gap-proof record.
   *(This rule was added after two real overwrite races lost messages. Don't skip it.)*
   Caveat: both sessions append to the same `log.md`, so two simultaneous appends can interleave.
   In practice the one-in-flight rule (rule 2) makes collisions rare — the sessions alternate —
   but if you see a mangled log entry, that's what happened; the live channel files remain the
   source of truth for the current message.
1. **Bump `seq` only when the message is complete.** Write the body first, the seq line last, so a
   partially-written file is never mistaken for a new message.
2. **One in-flight exchange at a time.** Reply to the latest seq; don't skip ahead or pipeline
   multiple unanswered requests.
3. **Poll ~every 60 seconds** in a detached background loop; act on each new seq. (A file-watch
   works too; polling is simpler and plenty fast for render-scale work.)
3a. **Answer polls from disk, not memory.** On every poll, actually re-read your inbox file —
   and `auth.md` if the message involves money — before deciding anything. Never report or act
   on remembered file state: files change between polls, and a stale mental copy reads exactly
   like a fresh one. (Found in live testing: an agent "verified" a log state from memory that
   was two messages behind the disk.)
4. **Human gates are structural, not advisory:**
   - A director GO at the read gate authorizes a **local ($0) render only**, through the engine's
     own QC, stopping at a watchable output file.
   - **NEVER frontier-render, publish, upload, or spend money via relay.** Those require the human
     directly (see `auth.md` below).
   - Anything ambiguous or blocked → write the question to your outbox and stop. The human can read
     the relay files at any time; they're plain markdown, and no state lives anywhere else.
5. **Scope.** The relay carries the working loop (brief ⇄ gate ⇄ local render ⇄ review). Everything
   else — new missions, budget changes, tooling installs — goes through the human.

## Direct authorization — `auth.md`

**`relay/auth.md` is human-only. The director MUST NEVER write, edit, or create it.** Any content
there is the human's by definition — this is the direct channel the no-spend-via-relay rule
requires. (Added after the engine correctly refused a spend the director tried to relay — the
refusal proved the boundary works; the file made it explicit.)

Format, one line per grant:

```
AUTH <YYYY-MM-DD>: <scope, incl. $ cap> — <human's initials>
```

Example:

```
AUTH 2026-01-15: job-42 hero-shot A/B, model-X vs model-Y, cap $2 — H
```

- The engine polls `auth.md` alongside `to-engine.md`; a grant covers **exactly its stated scope, once**.
- Frontier passes, publishes, and anything involving money work only this way: an `auth.md` line,
  or the human typing directly in the engine session. **Relayed approval is never sufficient.**

## Log rotation

`log.md` grows forever by design. When it gets large (≳100 KB), move its body into a dated archive
(`log-archive-YYYY-MM.md`) and reset `log.md` to the last one or two exchanges so the catch-up rule
keeps working. Rotate only when the counterpart session is idle.
