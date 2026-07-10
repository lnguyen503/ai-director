# Lessons as lint — how the system stops repeating mistakes

The single highest-leverage practice in this workflow, learned the embarrassing way: the human
had to give the same two notes twice, and said so ("we talked about this"). Both notes had been
discussed, agreed with — and never written anywhere a machine could enforce them. Verbal lessons
decay. Written-prose lessons decay slower, but they still depend on somebody re-reading them at
the right moment under deadline pressure.

**The rule: a lesson is not banked until violating it fails a build.**

```
human catch ──▶ written lesson (same session) ──▶ enforced check (same day)
                     learnings.md                    lint / assert / gate step
```

Every catch ratchets. Nothing regresses. The catalog below is real — each check exists because
its failure shipped, or nearly shipped, exactly once.

## The catalog (abstract the specifics; steal the classes)

| Check | The one-time failure that created it |
|---|---|
| **Transcript-vs-script diff** (local ASR over the final master) | Narration said a line the script didn't contain; nobody re-listens to every word at final QC. Seconds of CPU per episode. |
| **Perishable-claim scan** (ordinals, counts, dates in VO) | "That was my fourth story" — true when written, false by publish, because release order changed. Never let narration state a fact that time can rot. |
| **Phonetic-substitution flag** | ASR transcribed a different, phonetically-adjacent word than the script (same odd substitution in two independent takes). That is not transcription noise — it's the TTS mispronouncing. Treat repeat substitutions as pronunciation defects. |
| **Homograph respell map** (TTS input differs from display text) | "read" rendered past-tense where present-tense was meant. ASR *cannot* catch this (both transcribe identically); formant analysis or a human ear can. Cheaper: respell the TTS input ("reed") and keep the map phrase-level so genuine past-tense lines still work. |
| **No-reverse-fill assert + motion-direction strips** | A too-short clip was padded by mirroring it — a person walked down stairs, then rewound back up. Humans moving backward reads as a glitch instantly. Also: generative video models sometimes bake the ping-pong into the source clip itself, so check every clip's motion direction, not just assembly-time fills. |
| **Identity/wardrobe locks** (character sheet asserted per shot) | The same character appeared in a different shirt in the closing scene and read as a stranger. |
| **No-rendered-text rule** | Any AI-rendered lettering (signs, caps, hulls) eventually garbles. Typeset overlays programmatically; keep story text out of the diffusion path. |

## The verification tell that catches everything else

**When a status report and its artifact disagree, the artifact is the truth.** The read gate's
best catch was an engine note claiming an edit ("dropped the unverifiable figure") that the
script text still contained. Reports describe intent; files describe reality. Verify claims
against files — both directions, on every delivery.

## Why this produced a zero-fix-round episode

The first episode produced with the full catalog active from conception needed **zero fix rounds
at the human gate** — not because nothing went wrong, but because every defect died upstream:
premise problems at selection, plan problems at the read gate, render problems at QC, and every
*previously-seen* problem at a lint that made it structurally unable to recur. The pipeline is
copyable. The lesson file and the lint that enforces it are the part that compounds.

## Failure mode to watch

Regression to prose. Under deadline, "I'll write the check later" re-creates the original
problem with extra steps. If a catch matters enough to mention, it matters enough to encode
before the next render round starts.
