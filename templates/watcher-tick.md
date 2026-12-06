# Watcher tick

Send this prompt to the coordinator on a schedule: every 15 minutes while lanes
are busy, hourly when things are quiet. It is the same every time. Edit the
bracketed parts once, when you set it up.

```text
Watcher tick. Do these in order, then return to your loop.

1. Read the log from your cursor: wk read --as COORDINATOR. Deal with every
   post, then acknowledge.
2. Read the current UTC time from `date -u`. Sweep chat channels <CHANNELS>,
   direct messages, and the owner's inbox and sent mail for
   <PEOPLE OR CUSTOMERS>, from the recorded start of the last successful
   sweep minus <OVERLAP> through the current time. On the first sweep, use
   <INITIAL LOOKBACK>. Reject a future lower bound. Save this sweep's start
   time only after reading all results; keep the previous bound on failure.
   Deduplicate overlapping messages. Never advance a bound by a fixed step.
   If several sweeps find nothing, check the bounds before trusting silence.
3. For anything that needs a reply, write a draft in the thread of the
   person's own latest message, and name the thread, document, or commit it
   relies on. Draft by default. Only the coordinator may send colleague chat replies covered by an active owner mandate, following the acknowledge, investigate, answer protocol. Email, customer messages, and commitments of money or dates stay drafts.
4. Record each change of state in the owner's notes: one line each, with the
   time from the clock.
5. Make sure exactly one blocking reader is running. Start one if none is,
   and stop any extras.
6. Check free disk space, and whether the environment is idle while a lane
   waits. Resume parked lanes through the agent tool where supported and check that work restarts. Put failed or unsupported resumes at the top of the owner update.
7. Never print a secret.
8. If nothing has changed, do nothing visible and say nothing.
```
