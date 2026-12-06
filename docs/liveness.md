# Liveness

Liveness is the question "what makes the next thing happen?" An agent waiting
on a file does nothing until something wakes it. A coordinator that nobody
wakes is no coordinator at all. This page explains the two wake sources
Watchkeeper uses, and the separate mechanism needed to resume parked lanes.

## Two independent wake sources

**1. A blocking reader in the coordinator's session.** The coordinator runs:

```sh
wk watch --as COORDINATOR --timeout 1500
```

This waits, for up to 25 minutes, until a lane posts. Then it prints the new
posts and exits, which hands control back to the coordinator. The coordinator
deals with them, acknowledges them (`wk read --as COORDINATOR --ack`), and
starts the reader again. Until they are acknowledged, the reader returns at
once with the same posts marked `REDELIVERED`, so forgetting to acknowledge
shows up straight away rather than hiding a post. On timeout, the reader lists any lane that has been
quiet for two hours or more. `bin/watch.sh` does the same in plain shell.

Keep **exactly one** reader running. Two readers race, and an orphaned reader
from an old session wakes nobody.

**2. The owner's watcher tick.** On a schedule, every 15 to 60 minutes
depending on how busy things are, the owner (or a scheduler acting for them)
sends the coordinator one fixed prompt. The prompt is in
[templates/watcher-tick.md](../templates/watcher-tick.md). It tells the
coordinator to:

1. read the log from its cursor;
2. sweep the chat channels and email it is responsible for;
3. draft any replies, sending only colleague chat replies an active mandate covers;
4. record anything that changed in the owner's notes;
5. make sure exactly one blocking reader is running;
6. never print a secret;
7. do nothing visible if nothing has changed.

That is the whole scheduler. It works because the two sources fail
differently. The reader wakes the coordinator when a lane posts, but not when
the world changes elsewhere. The tick wakes it when nothing has been posted,
and catches a reader that died.

## Resuming parked lanes

This is the lesson that surprised us most. Many agent harnesses let an agent
pursue a goal over many turns. If an agent is blocked for several turns in a
row on something outside its control, such as waiting for its slot, it parks
itself and stops. **A post can't wake a parked lane.** Posting `ADMITTED` or
`ENTRY OPEN` to a parked lane does nothing, because nobody is reading.

Something outside the log has to resume it. Often that is a person. But if the
lanes' agent tool can resume a session with a message from the command line,
the coordinator can do it directly: resume the lane with a short message that
says what has changed and what to do next, then check that the lane really
started working again. Ask the owner only when the tool offers no such
command, or the resume fails.

In practice this meant a shared environment sitting idle for hours while the
lane holding the slot was asleep, and several lanes parked behind one slow
upstream lane. The fixes are simple, and they are the coordinator's job:

- Resume parked lanes yourself where the agent tool allows it. Otherwise put
  every "please resume this lane" request at the **top** of the owner update,
  with exactly what to resume and how.
- Batch the requests, and ask again after about 20 minutes if nothing happens.
- Notify the owner when the environment is idle or a critical path is blocked.
- Never hold a slot open for a sleeping lane. Give it to an awake one and
  re-queue the sleeper.
- When an upstream lane lands, resume (or ask the owner to resume) exactly
  the parked lanes that depend on it, in order.
- Record every lane's state on its board card, including **done** after verification. Before acting on a `SILENT` report, check the card and skip finished lanes. Both readers report all registered lanes by posting silence; neither reads completion state. Don't introduce a `DONE` post type.

## Jobs you don't own

The coordinator often checks on scheduled work it doesn't run: a colleague's
nightly job, a backup, a sync. Such jobs can start late and take a while.

- Check the job's run state and its **own completion signal** (its post, its "last run" line, its run record). Allow a grace period after its expected completion time before calling it missed. Before redoing its work, establish that the original job is no longer running and cannot still write to the same destination. If that is uncertain, escalate instead of starting a second writer.
- If you act because a job looked missed, and it then turns out to have run,
  say so straight away in the same place you raised it, and check that the
  two of you didn't overwrite each other's results.

## Keeping the session healthy

- Long sessions get their context compacted or summarised. After that, the
  coordinator re-reads its prompt, the log from its cursor, and the status
  files. It never relies on its memory of earlier turns.
- Start the blocking reader through your harness's own background facility,
  so the harness knows it exists and tells you when it exits. A reader
  detached with `&` or `disown` escapes the harness and is easy to duplicate.
  When counting readers, count the reader process itself, not the shell that
  wraps it.
- Check free disk space on every pass. Each lane usually has its own working
  copy and dependencies, and they add up quickly.
- Don't compute expiry times for credentials or sign-ins. Ask the tool that
  issued them. A guessed expiry is how a release fails in the middle of the
  night.
- Write a handover before the session ends (see
  [templates/handover.md](../templates/handover.md)), so a fresh coordinator
  can resume from the files alone.

Next: [working with the outside world](working-with-the-outside-world.md).
