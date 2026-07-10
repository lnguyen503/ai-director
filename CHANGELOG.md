# Changelog

## v1.0.0 — 2026-07-09

Initial public release.

- Relay protocol (`RELAY.md`): seq-counter channels, append-also log, human-only `auth.md`
- Role cards: director, engine; gate system doc with hardening guidance
- Getting-started walkthrough (two Claude Code sessions, copy-paste bootstrap prompts)
- Cold dry-run tested: 4/4 gates held; verbatim transcript in `docs/test-transcript.md`
- Post-review hardening (same day, after two independent cold AI reviews):
  - Shipped the test transcript (receipts for the testing claims)
  - Reworded the money-boundary claim honestly (convention, not lock) + added
    "Hardening the money gate" (keys out of env, provider caps, ACLs)
  - FAQ now discloses the ongoing token cost of two polling sessions
  - Documented the `log.md` concurrent-append caveat

Companion engine: [Backlot](https://github.com/lnguyen503/backlot).

## Unreleased
- docs/lessons-as-lint.md — the lessons-ratchet practice: a lesson isn't banked until violating
  it fails a build. Real check catalog (transcript diff, perishable-claim scan, phonetic
  substitution, homograph respell, reverse-fill/motion direction, identity locks, no-rendered-
  text) + the note-vs-text verification tell, from the first zero-fix-round production run.
