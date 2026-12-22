# Ask when it last produced something, not whether it ran

## The shape

Every automated job has a check, and every check is green. The checks ask whether the job ran. Nobody asks whether anything came out.

## What happened

In December I audited the whole system with one question: when did each job last produce something a person would notice?

- The coding lane had delivered nothing for ten weeks. One job in it had been retried 2,999 times, and 57 others were stuck behind it.
- Pull-request review ran every 20 minutes against repositories nobody used any more.
- Session summaries had stopped reaching the server a month earlier. A command didn't exist on one machine, and the line ended in `|| true`.
- 97 notes to me were marked as shown, on a screen that never read them.

We had spent that same day building new features. Several of them were meant to solve problems these faults were causing.

## The rule

**For each job, write down the outcome a person would see and the longest normal gap between them. Check for that.**

1. Overdue means one plain line to a person.
2. Check whether work was waiting. Nothing produced and nothing to do is fine.
3. Look hardest at `|| true`, `2>/dev/null`, anything that fails open, and queues with an old item at the head.
4. Before reviving something dead, find out what would fire: old queues, stale jobs, held messages.
5. Audit what exists before building anything new.
