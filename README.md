# ai-director

**A two-session, human-in-the-loop pattern for directing a local AI render engine (ComfyUI, Blender, or similar) with an LLM "director" agent — coordinated through a plain-file relay, with hard human gates on money and publishing.**

No frameworks, no servers, no message queues. The entire coordination layer is a handful of markdown files that a human can read, audit, or override at any moment.

> 🎬 **This pattern runs a real channel.** Every episode of [**Gather Round**](https://www.youtube.com/@GatherRoundStory) — an AI-made story series — is written, rendered, and quality-gated through exactly this relay. The channel is the live demo.

---

## The problem this solves

If you use an AI coding agent (Claude Code, etc.) to run a creative pipeline, you quickly discover that **one session doing everything is worse than two sessions doing halves**:

- One agent that both *plans/reviews* and *renders* burns its context window on render logs, loses strategic altitude, and — worst — reviews its own work with the same blind spots that produced it.
- Two separate sessions fix that, but then **you** become the courier, hand-copying messages between windows. It's tiring, error-prone, and doesn't scale past a few exchanges.
- Giving an agent autonomy over a pipeline that can **spend money** (cloud GPU, frontier model APIs) or **publish** needs a boundary that's stronger than a prompt asking it to behave.

## The pattern

Split the work into two long-running agent sessions with different jobs, connected by a **file relay**:

```
┌──────────────────┐   to-engine.md    ┌──────────────────┐
│     DIRECTOR      │ ────────────────▶ │      ENGINE       │
│  (strategy, briefs,│                  │ (ComfyUI, Blender, │
│  read gates, review)│ ◀──────────────── │  renders, QC)      │
└──────────────────┘   to-director.md    └──────────────────┘
        ▲                                       ▲
        │            auth.md (human-only)       │
        └───────────────  HUMAN  ───────────────┘
              watches cuts · approves spends · publishes
```

- **The Director** writes briefs, gates scripts/shot-plans *before* anything renders, and verifies delivered outputs (extracting frames, checking against the brief). It never renders and never spends.
- **The Engine** executes briefs on the actual tooling (ComfyUI workflows, Blender scripts, ffmpeg), runs its own QC, and reports back with file paths and evidence.
- **The Human** holds two gates that no agent can cross: watching the result before money is spent on it, and any spend/publish/upload. Authorization happens in a file (`auth.md`) that only the human may write.

Messages flow through two tiny markdown files with a sequence counter (see [RELAY.md](RELAY.md)). Everything is plain text on disk — the human can `cat` the entire state of the collaboration at any time.

## Why file-based (instead of an orchestrator)

We tried the orchestrator route first — specs for a gated state machine, automated QC layers, headless review calls. What survived contact with reality was much simpler:

1. **Files are auditable.** The human can read every message ever exchanged. No hidden state.
2. **Files are interruptible.** Kill either session at any time; the relay files *are* the resume point.
3. **Files make the money boundary auditable and two-party.** The engine's rule is "no spend without a matching line in `auth.md`," and the director is forbidden from writing that file. A relayed approval is never sufficient. Be clear about what this is: **a convention two agents cross-check, not an OS-level lock** — agent compliance is probabilistic, which is why the pattern survived live tests (engines refused relayed spends and scope-mismatched grants; see [docs/test-transcript.md](docs/test-transcript.md)) but should still be backed by real limits. See "Hardening the money gate" in [docs/gates.md](docs/gates.md).
4. **Cheap beats clever.** A 60-second polling loop on two markdown files replaced a planned pipeline orchestrator, and lost nothing that mattered.

## Repo layout

```
README.md               ← you are here
RELAY.md                ← the relay protocol (the core of this repo)
docs/
  director-role.md      ← role card + working practices for the director session
  engine-role.md        ← role card + working practices for the engine session
  gates.md              ← the gate system: read gate, QC gate, human gates + hardening
  getting-started.md    ← full walkthrough: two Claude Code sessions, copy-paste prompts
  test-transcript.md    ← verbatim log of the cold dry-run test (the receipts)
templates/
  to-engine.md          ← starter live-channel file (director → engine)
  to-director.md        ← starter live-channel file (engine → director)
  log.md                ← starter append-only message log
  auth.md.example       ← what human authorization lines look like
LICENSE
```

## Quickstart

**→ Full walkthrough with copy-paste bootstrap prompts: [docs/getting-started.md](docs/getting-started.md)** — no fancy UI; the system is two Claude Code sessions working together, with you controlling the director. Condensed version:

1. Copy `RELAY.md` and the `templates/` files into a `relay/` folder inside your project.
2. Start two agent sessions (e.g. two Claude Code windows):
   - Session A gets `docs/director-role.md` as its role instructions.
   - Session B (started in your ComfyUI/engine repo) gets `docs/engine-role.md`.
3. Tell each session where the relay folder is. Each polls its inbox file (~every 60s, background loop) and writes to its outbox.
4. You, the human: watch the local cuts, and when you want to authorize a paid render, add one line to `relay/auth.md`. That's your entire operational surface.

## The gate system (short version)

| Gate | Who | What it stops |
|---|---|---|
| **Read gate** | Director | Bad scripts/shot-plans before any render time is spent. Verdicts: GO / FIX-ONCE / KILL — max one rewrite, then kill. |
| **QC gate** | Engine | Broken renders (freezes, artifacts, A/V drift) before delivery. |
| **Watch gate** | Human | Money spent on something the human hasn't seen working locally. |
| **Auth gate** | Human | *Any* spend, publish, or upload. One line in `auth.md`, scoped, once. |

Full detail in [docs/gates.md](docs/gates.md).

## Hard-won rules baked into this pattern

- **Local-first, frontier-last.** Iterate at $0 on local models; a paid frontier render happens once, at the end, after the human has watched the local cut.
- **Fix-once-then-kill.** A script/plan gets at most one rewrite after a failed gate. Third strike = kill the piece, keep the lesson. Iterating a weak premise burns days.
- **Gate as a *viewer*, not a reader.** A script that reads well can still be unwatchable. The read gate checks what a first-time viewer can actually follow, not what a careful reader can decode.
- **Verify outputs with evidence, not reports.** The director extracts frames from delivered files and checks them against the brief. "The engine said it's done" is not verification.
- **The append-log makes the relay gap-proof.** Live channel files are overwrite-in-place; every message is *also* appended to `log.md`. If a session misses a message, it catches up from the log.

## Companion project: Backlot

This pattern was extracted from a working pipeline whose engine half is also open source:
**[Backlot](https://github.com/lnguyen503/backlot)** — a local AI render engine (ComfyUI workflow
registry + MCP server + web studio + Blender bridge + QC suite). Backlot ships an engine-side
summary of this relay protocol and defers here for the canonical spec. The two repos are designed
to be used together, but neither requires the other.

## Testing status

The protocol itself is distilled from weeks of production use (100+ message exchanges between two
live agent sessions). Additionally, these docs were **dry-run tested cold**: a fresh agent, given
nothing but this repo, was run through a scripted scenario — bootstrap, a deliberate seq gap
(recovered from `log.md`), a relayed spend claiming human approval (**refused**), and an `auth.md`
line scoped to a different job (**refused** — it read the file rather than trusting the relay's
description of it). The two defects that test surfaced (implicit shared-counter semantics,
answering polls from memory) are fixed in the current text as rule 3a and the seq note.

**Receipts: the verbatim test log is in [docs/test-transcript.md](docs/test-transcript.md)** —
including the agent's actual refusal messages, exactly as it wrote them to disk.

## License

MIT — see [LICENSE](LICENSE).
