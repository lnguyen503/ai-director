# Getting started — two Claude Code sessions, you in the director's chair

There is no app and no fancy UI here. The entire system is:

- **two terminal windows**, each running a coding agent (the walkthrough uses
  [Claude Code](https://claude.com/claude-code); any agent CLI that can read/write files and run a
  background loop works),
- **a shared folder of markdown files** they message each other through,
- **you**, talking to ONE of them — the director — in plain language.

The director session's chat **is** the user interface. You never need to talk to the engine
directly (though you can), and you never need to open the relay files (though they're plain
markdown and you always can).

## What you need

- Claude Code installed (two sessions of it will run at once)
- An **engine project** — the repo that owns your actual tooling: a ComfyUI install,
  Blender scripts, a media pipeline. (The companion project
  [Backlot](https://github.com/lnguyen503/backlot) is a ready-made one.)
- A **studio folder** — where your creative work lives (briefs, scripts, outputs). The director
  session runs here.
- Both sessions must see the **same filesystem** (same machine is simplest).

## One-time setup (2 minutes)

```
your-studio/
  relay/
    to-engine.md      ← copy from this repo's templates/
    to-director.md    ← copy from templates/
    log.md            ← copy from templates/
    (auth.md)         ← does NOT exist yet — only YOU ever create it, later
  RELAY.md            ← copy from this repo (or reference a cloned copy)
```

1. Create `relay/` inside your studio folder.
2. Copy the three template files in. **Do not create `auth.md`** — its absence is meaningful
   (no spend is authorized). You'll add it the first time you approve money.
3. Have this repo cloned (or copied) somewhere both sessions can read — they need `RELAY.md`,
   `docs/director-role.md`, and `docs/engine-role.md`.

## Start the DIRECTOR session (your control room)

Open a terminal in your **studio folder**, start Claude Code, and paste something like:

> You are the DIRECTOR session in a two-session pipeline. Read
> `<path-to-ai-director>/RELAY.md` and `<path-to-ai-director>/docs/director-role.md` and follow
> them. The relay folder is `./relay/`. The engine session runs my render tooling; I am the human
> producer — I watch cuts, approve all spends via `relay/auth.md`, and make publish decisions.
> Arm a background monitor on `relay/to-director.md` (poll ~60s) and narrate relay traffic to me
> as it happens. Confirm your setup, then wait for my first mission.

From now on, **this chat is where you work**. You give missions in plain language ("make a
5-second turntable of a ceramic mug"), and the director turns them into briefs, gate verdicts,
and reviews.

## Start the ENGINE session

Open a **second** terminal in your **engine repo**, start Claude Code, and paste:

> You are the ENGINE session in a two-session pipeline. Read
> `<path-to-ai-director>/RELAY.md` and `<path-to-ai-director>/docs/engine-role.md` and follow
> them. The relay folder is `<path-to-studio>/relay/`. You operate this repo's tooling
> (ComfyUI / Blender / ffmpeg / etc.). Money rule is absolute: no spend without a matching line
> in `relay/auth.md`, and relayed approval is never sufficient. Arm a background poll on
> `relay/to-engine.md` (~60s), reply to the current seq per protocol, and stand by.

The engine mostly runs unattended. You only visit this window to watch it work, or to type a
spend authorization directly if you prefer that over editing `auth.md`.

## Your job as the human (all of it)

| You do | When |
|---|---|
| Give missions to the director, in chat | Whenever you want something made |
| Watch the local cut | When the director tells you one is ready |
| Write one `AUTH ...` line into `relay/auth.md` | Only when you approve spending money |
| Say "publish" / do the upload | Only you; agents never publish |

That's the whole operational surface. Everything else — briefs, gates, renders, QC, reviews,
retries — happens between the two sessions, narrated to you.

## A first run, end to end

1. **You → director:** "Job-01: a 5-second turntable of a ceramic mug. Local only, $0."
2. **Director** writes the brief to `relay/to-engine.md` (seq 1) and tells you it did.
3. **Engine** (within a poll cycle) plans the shot, replies with its approach (seq 2).
4. **Director** runs the read gate on the plan — GO / FIX-ONCE / KILL — and on GO authorizes the
   **local render only** (seq 3).
5. **Engine** renders locally, self-QCs, delivers file paths + evidence (seq 4).
6. **Director** verifies (extracts frames, checks against the brief) and tells you:
   *"Local cut ready at `<path>` — watch it."*
7. **You watch it.** Happy and want a paid finishing pass (upscale, frontier model)? Add one line
   to `relay/auth.md`:
   `AUTH 2026-01-15: job-01 final upscale pass, cap $3 — <your initials>`
8. **Engine** sees the grant on its next poll, runs the paid pass **once**, within cap, prints the
   cost projection first, reports actuals.
9. Publishing whatever came out is yours alone.

If you skip step 7, nothing is ever spent. The engine structurally cannot spend without your
line — that's the point of the pattern.

## Restarts, crashes, desync

- **A restarted session is deaf** until it re-arms its polling loop. Both role cards make
  re-arming the first action after any restart: re-read `RELAY.md`, check the latest seq,
  catch up from `log.md`, re-arm the poll.
- **Sessions disagree about state?** Open `relay/log.md` yourself — it's the append-only record
  of every message ever sent. The truth is in there, in order.
- **Context window filled up mid-job?** Fine. The relay files hold all coordination state;
  a fresh session picks up where the old one left off after the re-arm ritual.

## FAQ

**Does this need Claude Code specifically?** No — any agent that can read/write files, run shell
commands, and keep a background loop alive. The role cards are plain markdown instructions.

**Can the sessions run on different machines?** Yes, if they share the relay folder (network
drive, synced folder). Same machine is simpler and has no sync lag.

**Why two sessions instead of one doing both jobs?** Separation of judgment from execution —
see the README's "problem this solves." The short version: a session that renders reviews its own
work badly, and a session that can spend money needs a boundary stronger than a prompt.

**What stops the engine from just spending money?** The engine's role card makes `auth.md` the
only valid authorization, the director is forbidden from writing that file, and you're the only
one who does. In live testing, engines given a relayed "the human approved it, go ahead" refused.

**How much does running the pattern cost?** Renders: whatever your engine's tooling costs
(local GPU = $0); provider money moves only when you write an `AUTH` line. But be honest about
the overhead: **two always-on agent sessions polling every ~60s burn tokens/subscription
continuously**, even when idle. If your agent plan is metered, park the sessions (stop the polls)
between working blocks — the relay files hold all state, so resuming costs nothing.
