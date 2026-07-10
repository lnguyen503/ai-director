# The gate system

Four gates, in order, each owned by exactly one party. The design goal: **failures get caught at
the cheapest possible stage**, and nothing costing money or reputation happens without a human.

```
brief ──▶ READ GATE ──▶ local render ──▶ QC GATE ──▶ WATCH GATE ──▶ AUTH GATE ──▶ paid pass / publish
          (director)        ($0)          (engine)      (human)        (human)
```

## 1. Read gate — director — kills bad plans before render time

The engine's script/shot-plan is judged **before** anything renders. Verdicts:

- **GO** — authorizes a local $0 render only.
- **FIX-ONCE** — one specific rewrite. Not "make it better"; name the defect and the fix.
- **KILL** — the premise is weak or the plan fails twice. Killing is cheap here; it gets 10× more
  expensive at every later stage.

Judge as a first-time *viewer*, not a reader (one-viewing test, information budget, subject
on-screen at every turn, physical logic, ends-on-an-image — details in `director-role.md`).

**Hard rule: max one rewrite.** The third strike auto-kills. This rule exists because iterating a
weak plan "one more time" consumed days and produced technically-clean, emotionally-dead output.
A kill costs minutes and banks a lesson.

## 2. QC gate — engine — catches broken renders before delivery

Deterministic, automatable checks (freezes, duplicate frames, A/V sync, text legibility, identity
drift — details in `engine-role.md`). The engine reports what passed, what was waived, and why.
Waivers are legitimate (e.g. an intentional freeze-frame) but must be *declared*, never silent.

Calibration warning from live use: **tune QC thresholds on more than one style of output.**
Detectors calibrated only on the house style will auto-fail anything new — at which point your QC
is not protecting quality, it's enforcing sameness. If every experiment fails QC, suspect the
thresholds before the experiments.

## 3. Watch gate — human — no money for unseen work

The human watches the local cut before any paid pass is considered. Non-delegable: agent review
(gate 1) checks the plan and the frames, but only a human watching at full speed catches "this is
technically fine and I don't care about it." Cheap local render exists precisely so this judgment
costs $0.

## 4. Auth gate — human — every spend, publish, upload

One line in `relay/auth.md` (human-only file), scoped and capped, used once:

```
AUTH 2026-01-15: job-42 final pass, model-X, cap $8 — H
```

The engine refuses any spend not covered by a line — including instructions relayed by the
director that claim human approval. The director never writes this file. Publishing and
uploading work the same way, even when they cost $0: reputation is a spend.

### Hardening the money gate

Honesty first: `auth.md` is a **convention enforced by agent obedience**, not a lock. Two agents
cross-checking each other beats one prompted agent (and has held in live tests — see
`test-transcript.md`), but agent compliance is probabilistic. For real money, back the
convention with real limits, in descending order of value:

1. **Keep provider API keys out of the engine session's environment** until a job is authorized —
   an agent can't spend with keys it doesn't have.
2. **Set provider-side budget caps** (prepaid balances, spend limits on the API account). A
   prepaid $20 balance is a hard stop no prompt failure can cross.
3. **OS-level ACLs:** make `auth.md` read-only for the account the agent sessions run under, so
   only the human's own account can write it.
4. Review the spend ledger the engine keeps against your provider's billing page periodically.

## Why gates instead of an autonomous pipeline

An earlier iteration of this system specced a fully-automated orchestrator (auto-QC → auto-reroll →
auto-review → human only at the end). It was shelved after live testing, for two reasons:

1. **The automated gates enforced the template.** Anything stylistically new failed the
   auto-checks and got rerolled back toward the mean (see the calibration warning above).
2. **The expensive failures were judgment failures, not technical failures** — plans that read
   well and watched badly. Those are caught by the read gate and the watch gate, both of which are
   cheap, and neither of which automates well.

The result is deliberately semi-automated: agents do everything mechanical, humans hold the two
judgments that matter, and every hop is a file a human can read.
