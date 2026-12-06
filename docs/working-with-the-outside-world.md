# Working with the outside world

A coordinator that only watches the lanes misses half the picture. Customers
write in, colleagues ask questions in chat, and the answer to a lane's question
is often sitting in someone's inbox. This page covers how the coordinator deals
with all of that safely.

The short version: **it reads widely, drafts freely, and sends only what a written mandate allows.** Draft by default. Only the coordinator may send colleague chat replies covered by an active owner mandate, following the acknowledge, investigate, answer protocol. Email, customer messages, and commitments of money or dates stay drafts.

## Where the access comes from

Watchkeeper has no connections of its own to chat, email, documents, or
anything else. The coordinator reaches them through whatever your agent tool
provides: built-in integrations, connectors, or command-line tools you have
already signed in to. Watchkeeper supplies the rules for using that access
safely, which is the rest of this page.

In one setup in daily use, the coordinator can read the code, the team's chat,
the owner's email, the shared documents, and the sprint board. When a customer
query, a support ticket, or a colleague's question arrives, a draft reply is
usually waiting before the owner has opened the message.

Give the coordinator read access first, and only what it needs. Writes start with the owner. The coordinator may act only within an active mandate and may never override a forbidden action
(see [decision rights](decision-rights.md)).

## Sweeps

On each watcher tick, the coordinator sweeps the channels the owner has named:
specific chat channels, direct messages, and the owner's inbox and sent mail
for named correspondents. For each sweep:

- **Cover the interval since the last successful sweep.** Read the current UTC time from the clock as the upper bound. Use the recorded start time of the last successful sweep, minus a small overlap, as the lower bound. On the first sweep, use an agreed lookback from the current time. Reject a future lower bound. Save this sweep's start time only after all results have been read, and deduplicate overlapping messages. Never advance a bound by adding a fixed step: one bound advanced by hand drifted ahead of the clock and made a whole night of sweeps blind. A long run of empty sweeps is a reason to check the bounds.
- **Read the sent folder too.** Before telling the owner "you still need to
  reply to X", check that they haven't already.
- **Record what you saw** in the owner's notes: who, what, and what you
  drafted. One line each.

## Drafting is the default

The coordinator may write a draft reply in the owner's mail or chat client,
ready for them to review and send. Draft by default. Only the coordinator may send colleague chat replies covered by an active owner mandate, following the acknowledge, investigate, answer protocol. Email, customer messages, and commitments of money or dates stay drafts. This is the single most important safety property of the whole design: the owner stays in charge of everything that leaves the building.

Good drafts:

- **Reply in the thread of the person's own latest message**, not in an older
  thread of your own. People read the thread they last wrote in.
- **Reply to everyone on that message**, unless there is a reason not to.
- **Use plain language**, and check every factual claim against the live
  system before writing it down.
- **Name the source.** Each draft says which thread, document, or commit it
  relies on, so the owner can check it in seconds rather than take it on
  trust.
- **Respect the owner's tone.** If they have said "leave them to it", drop the
  follow-up questions.

## Delegated replies, under a mandate

Drafting is the default. Sometimes the owner will want more: while they are
travelling, say, or while a colleague is setting something up and shouldn't be
left waiting. They can grant a **mandate** (see
[decision rights](decision-rights.md)) to send chat replies to named colleagues on their behalf. Treat
it like any other mandate: written down, word for word, with what it covers,
which channels and recipients it covers, when it starts, and when it ends. Check that it covers the reply before sending even an acknowledgement.

Under such a mandate, work in three steps, every time:

1. **Acknowledge quickly.** A short reply that says you have seen it and are
   looking into it, tagged to the person. Nobody should wait in silence.
2. **Investigate properly.** Check every claim against the live system, the
   code, or the documents. If you are unsure, ask an independent reviewer to
   check your claims from scratch before you answer (see
   [templates/review-prompt.md](../templates/review-prompt.md)).
3. **Answer from evidence.** Say what is true, what you checked, and what the
   person should do next. If you got something wrong earlier, correct it in
   the same thread, straight away.

Some things stay drafts even under a mandate: every email, anything to a customer, anything
that commits money or a date, and anything the mandate doesn't name. A policy question not settled by a current owner ruling goes to the owner, with the facts attached. If a current ruling already answers it, quote that ruling.

Tools have quirks. A chat tool might allow only one saved draft per
conversation, or offer no way to edit a draft once saved. Tell the owner early,
so they know to send, edit, or delete it before you prepare the next one.

## Helping people who run things by hand

Sometimes the people the coordinator supports aren't engineers: co-founders,
operations staff, or a colleague covering for the owner. They will run real
operations with their own assistant and a written guide. A few things make
that work.

- **Separate looking from changing.** Give read access in its own tier (a
  read-only copy of the code, a read-only database login) and keep anything
  that changes the live system behind a separate, personal administrator
  login. Then "can my assistant break anything?" has a simple answer.
- **Shared operational accounts need house rules.** One person at a time
  (post "in use" and "free"), a one-line note of every change where the team
  will see it, and a password or key rotation as soon as the shared period
  ends.
- **Say what the tool can do, and what you are asking people to do,
  separately.** Administrator consoles usually allow far more than the agreed
  procedure. If the guide only says "don't", people find the button anyway;
  if it only describes the button, they use it without the context. The owner
  decides which of the console's powers people may use.
- **Make the right workspace unmistakable.** An assistant opened in the wrong
  workspace won't have the procedure, and may improvise a plausible but wrong
  one: inventing products, prices, or a third-party service to connect.
  Recognise invented specifics when you see them, tell the person not to
  connect or change anything, and send them back to the right workspace.
- **Check that a rehearsal is safe before starting.** Identify every step that saves, sends, or changes anything, and stop before the first such step. Use a test environment if that boundary is uncertain. Compare the relevant durable state before and after, and report what you actually found.
- **Let their assistant write the how-to.** Point it at the administrator
  guide and the console's code, and ask for short bullet points with the exact
  button names, saying which steps need a code, which email anyone, and which
  can't be done at all. The assistant explains; the person clicks.

## Never guess an address

Use an address that has been confirmed: from the person's own message, the
customer record, or the owner. Never construct one from a name and a domain.
A plausible guess is how a message reaches the wrong person.

## One source of truth per customer

If you track customers or accounts, pick one place per customer (a card, a
thread, or a record) and update it at once, tagging the person responsible. A
fact that lives in three places will be wrong in two of them.

## Changes to customer accounts

If the coordinator is permitted to change anything in a customer's account
(see [decision rights](decision-rights.md); the example policy doesn't permit
it), it works surgically:

1. Read the current state.
2. Change one thing, through the product's own supported route.
3. Read back and confirm the change.
4. Stop if the evidence contradicts the plan, and ask.

Next: [lessons](lessons.md).
