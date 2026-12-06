# Lessons

Every rule in Watchkeeper exists because something went wrong without it. This
page lists those failures, generalised, with the rule each one produced. Where
a rule is enforced by `wk` and covered by the tests, it says so.

The incidents come from the two designs described in
[the full variant](v2-full-variant.md). The details have been made generic, but
the shape of each failure is real.

## The log and its language

**A lock check that looked at some lanes, not all of them.** It read only
some of the status files and declared the environment free. *Rule: the lock
check reads every registered lane, and a lane it can't read counts as busy.*
(`wk status set`, tested.)

**A malformed status line in someone else's file.** A guard refused to proceed
because another lane's header had drifted into a slightly different format.
The temptation was to "fix" the other lane's file. *Rule: shared file formats
are interfaces. Validate them, treat unreadable as busy, and never edit
another lane's file.* (Tested.)

**A word in a heading read as an instruction.** "Stop" in a heading was taken
as a halt by a lane it wasn't addressed to. A control word placed mid-heading
was missed by a lane looking for it at the start. *Rule: a controlled
vocabulary, fixed positions, and banned words.* (`wk lint`, tested.)

**Typed times.** Agents wrote timestamps from what they believed the time to
be, and were several minutes out. Other agents compared those times
and made wrong calls. *Rule: every time comes from the clock.* (`wk post`
stamps it, and `wk lint` rejects future or out-of-order times. Tested.)

**A quietly edited heading.** A heading another lane had pinned was corrected
in place, and the pin broke. *Rule: the foot is append-only. Correct by
posting again.*

**A post body run as a command.** Backticks in a body written through an
unquoted shell heredoc were executed. *Rule: bodies are data. Write them from a
file or a quoted heredoc.*

**A secret in a post.** A connection string in URL form slipped past a check
that only looked for `password=`. *Rule: refuse anything shaped like a secret,
in every form, and parse rather than mask.* (`wk post` and `wk lint`, tested.)

## Reading and waking

**A watcher that printed headings only.** A `HOLD` sat unread for far too
long because the body, which said what was wrong, was never shown. *Rule:
deliver every body since the last acknowledgement.* (Tested.)

**A cursor that moved when it printed.** The reader advanced its bookmark as
soon as it showed new posts. When the coordinator was interrupted before
acting, those posts were never seen again. *Rule: the cursor moves only on
acknowledgement.* (`wk read --ack`, tested.)

**Reading "since my last post".** A coordinator set its bookmark after writing
its own post, and skipped a lane's question that arrived in between. It
happened more than once. *Rule: read from a cursor. Posting never moves it.*

**A post delivered twice.** After a restart, the same instruction was
delivered again. *Rule: redelivered posts are marked as such, and a retried
post is not written twice.* (Tested.)

**A post cut short.** A writer died mid-append. *Rule: every post has an end
marker. An unfinished post is not delivered, and a torn one is flagged until
its author re-posts it.* (Tested.)

**Admission mistaken for a wake-up.** A lane admitted in advance sat idle
because nothing told it that its turn had come. *Rule: entry needs
an explicit `ENTRY OPEN`, and a parked lane needs a separate resume through the agent tool or the owner.*

**Parked lanes.** Lanes that had parked themselves couldn't be woken by any
post. The environment sat idle while the lane holding the slot slept. *Rule:
the coordinator resumes parked lanes where the agent tool supports it. Otherwise, resume requests go at the top of the owner update. Slots go to lanes that are awake.* (See [liveness](liveness.md).)

**Watchers that multiplied.** Duplicate and orphaned readers from old sessions
raced or woke nobody. *Rule: exactly one reader, started by the coordinator's
own harness.*

**A reader detached by hand.** A reader was detached with `&` or `disown`, outside the harness. A process count also included the wrapping shell and overstated the number of readers. *Rule: start the reader through the harness's background
facility, and count the reader process itself.*

**Waiting for a person to wake a lane the coordinator could wake.** Parked
lanes waited for the owner, although the agent tool could resume a session
with a message from the command line. *Rule: if the tool allows it, the
coordinator resumes the lane itself, says what changed, and checks the lane
really started. Otherwise it asks the owner.* (See [liveness](liveness.md).)

**A finished lane flagged as stalled.** The idle check counted minutes since
activity and couldn't tell a lane that had finished from one that was stuck.
*Rule: record each lane's state on its board card, including done after verification. Before treating a silence report as a stall, check that state and skip finished lanes. The readers report posting silence; they do not track completion.*

## Deciding

**Workers stalled on questions.** Before there was a coordinator, agents with
only a lock waited hours for a human. *Rule: give one agent written authority,
with an explicit list of what it may not decide.* (See
[decision rights](decision-rights.md).)

**Ruling before classifying.** On one busy day, most failures were checks
looking in the wrong place, not product faults: a check that measured the
wrong thing, a test that depended on markup the page didn't have, a
screenshot taken before the page had settled. *Rule: classify before you rule. Is it the product, the test, or the
infrastructure?*

**Conditions that couldn't be met.** The coordinator asked a lane to prove
that some tests had run in a pipeline that, by design, never ran them. *Rule:
withdraw your own condition when it proves impossible, and say what evidence
you will accept instead.*

**Asking permission for routine retries.** Lanes queued for a ruling on every
fix to their own test tooling. *Rule: a standing allowance of a few local
retries that touch only the lane's own tooling. Product changes still need a
ruling.*

**Blind retries after an infrastructure error.** A deploy request timed out
and nothing appeared. Retrying at once risks running it twice. *Rule: settle
first. Check whether it started, allow exactly one retry after a short pause,
and treat a second failure as a `HOLD`.*

**A dependency slipped.** The plan said one lane would land first and another
would build on it. When the first failed, the order had to flip. *Rule:
re-plan in one post to every affected lane, and ask each to acknowledge it.*

**A small finding that would have cost an approval.** A reviewer approved an
exact commit and noted one minor wording problem. Fixing it before merging
would have meant a new commit, and so a new review. *Rule: approvals are for an
exact commit, and merges check that commit. Record non-blocking findings as follow-up work if merging the approved commit. If you fix one first, obtain approval for the new commit.*

**A missed job that wasn't missed.** A colleague's scheduled job was checked a
few minutes after its start time, judged missing, and redone by the
coordinator. The job had simply started late, and posted its result a minute
later. *Rule: check the job's run state and completion signal, and allow a grace period after expected completion. Before redoing its work, establish that the original job cannot still write to the same destination. If
you got it wrong, correct it at once in the same place, and check that the two
of you didn't overwrite each other.*

**Rigour out of proportion.** Verification tooling became the critical path,
and releases waited on flaky checks rather than real faults. *Rule:
proportionate rigour. Never weaken an assertion about the product, never let
test tooling block a release on its own, and simplify after repeated tooling
failures.*

## Evidence

**A success code hiding a failure.** A request returned success while the
work it should have triggered never happened. *Rule: prove the durable
outcome, not the response code.*

**Approval without inspection.** A result was accepted on a lane's word.
*Rule: the coordinator checks for itself, read-only, before
`ACCEPTED+RELEASED`, and records what it looked at.*

**A check that couldn't fail.** A verification passed because the list it
checked was empty. *Rule: every negative check has a positive control, and
every "all of these" check first proves there is at least one.*

**Facts from memory.** Identities, addresses, dates, and expiry times were
recalled instead of looked up, and were wrong. *Rule: query the system that
knows.*

**A note that outlived its ruling.** An access expiry was recorded in an early note. A later ruling changed it, but the old note was
repeated to the owner as fact. *Rule: before restating a fact from your notes,
check it against the live system. When a ruling changes a fact, mark the old
note as replaced.*

**A wrong premise in the coordinator's own brief.** The coordinator gave a
reviewer its own summary of how some code behaved, and the summary was wrong.
The reviewer read the code and caught it. *Rule: give reviewers the sources,
the owner's exact question, and a numbered list of claims to check from
scratch, not your conclusions. Check facts and wording in separate passes.*

**A practice run on the real system.** Someone rehearsed a procedure against
the live system. *Rule: identify the first step with a durable effect before rehearsing, and stop before it. Use a test environment if that boundary is uncertain. Compare the relevant state before and after, and report the result.*

## The outside world

**A paraphrased answer.** A colleague's reply was summarised, and the summary
said something they hadn't. *Rule: relay rulings word for word.*

**A future-dated sweep.** A chat sweep used a lower bound in the future and
missed a message. *Rule: compute sweep bounds from the clock.*

**A bound advanced by hand.** The coordinator added a fixed step to the
previous sweep's bound instead of reading the clock. The bound crept ahead of
real time, and every sweep for a whole night searched the future and found
nothing. *Rule: compute the bound from the clock on every sweep. Treat a long
run of empty sweeps as a reason to check the bound.*

**An assistant in the wrong workspace.** A colleague asked their assistant for
a routine operation in a session that hadn't loaded the procedure. It
improvised one, invented prices and a product, and offered to connect an
unrelated payment service. *Rule: make the right workspace unmistakable in the
guide, recognise invented specifics, and never connect a new service on an
assistant's suggestion.*

**A console that allowed more than the policy.** A guide told people what not
to do in an administrator console, but not what the console could do, so its
limits were unclear in both directions. *Rule: describe what the tool can do
and what people are asked to do as separate things, and let the owner set the
policy.*

**A reply in the wrong thread.** *Rule: reply in the thread of the person's own
latest message.*

**A guessed address.** *Rule: use only confirmed addresses.*

**Anything outward-facing.** *Rule: draft by default; send only colleague chat replies an active owner mandate covers.*

## The machine itself

**Full disks.** Each lane's working copy and dependencies took gigabytes.
*Rule: check free space on every pass.*

**Evidence in a temporary folder.** It was cleaned away. *Rule: keep evidence
somewhere durable.*

**Sleep and power.** A laptop going to sleep stops every agent on it. *Rule:
power and sleep are part of liveness.*

**Shared working copies.** Agents sharing one checkout switched each other's
branches. *Rule: one branch and one working copy per lane. Never add every
file in bulk, and never restore a stash you didn't make.*
