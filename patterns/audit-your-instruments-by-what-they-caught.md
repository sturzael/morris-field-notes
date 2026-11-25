# Audit your instruments by what they have actually caught

## The shape

Each incident produces a mechanism to stop it recurring: a guard, a ledger, a detector. Each is justified by a real failure.

Nobody counts them. The code is small and the tests pass. What builds up is surface area that can fail silently, and attention drifts from the work to the machinery.

## What happened

Sixteen instruments were built around the agent in five days. Then I counted two things.

**Which instruments had ever fired?**

| Earning their keep | Never done anything |
|---|---|
| capability-gap log: 15 recorded | health engine: never run, no data source connected |
| run telemetry: 692 runs measured | event store: 195 events in, 0 processed, nothing reads it |
| receipts 20, requests 6, alerts 6 | corrections ledger: 0 uses, built for a problem that had happened three times |
| regression suite: 57 tests | instruction queue: nothing ever queued |

**Where did the week's incidents come from?** Of eleven findings, seven were the new oversight machinery malfunctioning: a guard that silently muted a scheduled job for four days, a verification gate that matched on category instead of identity, a health probe blanked by a bulk edit, a detector keyed on the wrong field, a monitor broken by a delimiter collision, a floor that opened rows for billing addresses, and a detector that inferred a fault from a symptom. Two were infrastructure. One was the agent's own judgement.

Six of the seven were things built to catch problems, which then either raised false alarms or went blind.

## The rule

**A mechanism that has never fired isn't protection. It is unvalidated surface area.** Periodically list every guard, ledger and detector, and next to each write how many times it has actually caught something. Then act on it:

- **Fired repeatedly:** keep it. It has earned trust.
- **Never fired, and couldn't have** (no data source, no reader, no trigger connected): finish it or delete it. It looks like protection on paper and does nothing.
- **Fires constantly:** find out why before you call it noise. Then fix the threshold, fix what it measures, or remove it.

When most incidents are your own instruments misfiring, the fix isn't another instrument. Fix or remove what exists first.

Two habits would have prevented most of it:

- **Don't ship a guard the same day you debug the fault.** Written while the incident is fresh, it encodes the instance rather than the class, and it hasn't been tested on cases where it should stay quiet.
- **Prefer removing a failure mode to detecting it.** Replacing an expiring token with one that doesn't expire ends a whole class of failure. A monitor that notices the expiry only shortens each outage.

## Later: the alarm that looked like noise was a stall

In late November a stall alarm for the agent's work queue opened and closed 28 times in one week. It looked like the kind of flapping you learn to ignore. It was a real stall: the same four items had sat in the queue for 30 hours.

Two faults combined. The jobs that handled those items finished cleanly but never removed them from the queue, so they still looked unowned. Every retry was then deduplicated onto the matching job, which had already succeeded, so each hand-off was absorbed (more than a hundred times per item) and nothing acted. The work was handled but never recorded as handled.

The alarm measured how long work had waited by the queue file's modification time. Another job rewrote that file every half hour to update some counts, without adding or removing anything. Each rewrite made the queue look fresh, the alarm cleared, and it reopened at the next check.

What changed:

- **Completion consumes the item** in the same step that marks the job done, and deduplication only attaches new work to a job that is still running. A finished job that absorbs new work is a sink nothing drains.
- **Age comes from the oldest item's own timestamp,** not from the container's. A file or table timestamp only says something wrote to it.
- **A flapping alarm gets read, not muted.** An alarm that clears itself on a schedule is often measuring something that changes on that schedule.

