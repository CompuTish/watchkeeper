# Changelog

## 0.2.0 (6 December 2026)

Lessons from two more weeks of daily use, including running a project while
its owner prepared to be away.

- Liveness: the coordinator resumes parked lanes itself when the lanes' agent
  tool allows it; lanes have an explicit done state; jobs you don't own get a
  grace period before being called missed; readers start through the
  harness, never detached.
- Working with the outside world: sweep bounds come from the clock on every
  tick; delegated replies under a written mandate (acknowledge, investigate,
  answer from evidence); helping people who run operations by hand.
- Review prompt: a claim-check variant, with a separate wording pass and
  `[POLICY]` placeholders for the owner's choices.
- New template: an owner-away kit for colleagues covering while the owner is
  unreachable.
- Eleven new entries in the lessons catalogue.

## 0.1.0 (25 November 2026)

First public release: the protocol and a starter kit.

- Protocol documentation, in teaching order, and a catalogue of lessons from
  real use.
- Templates: coordinator and lane prompts, common rules, the watcher tick, an
  owner update, a handover, a review prompt, an example decision-rights
  policy, and the log head.
- `wk`, a small command with no dependencies beyond Python 3.10: `init`,
  `post`, `read`, `watch`, `lint`, and `status`.
- `bin/watch.sh`, a blocking reader in plain POSIX shell.
- A toy two-lane example that replays in about a second, and a guide to
  setting it up on your own project.
- Guidance on how the coordinator reaches chat, email, and documents through
  your agent tool, and a rule that every draft names its source.
- Tests for the lock, status lines, vocabulary, clock timestamps, secrets,
  delivery, cursors, duplicates, and torn posts, run on Linux and macOS.
