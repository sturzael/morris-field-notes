# Review without the builder's conclusions, and hold what you hold in the history

## The shape

Changes to the system's security boundary (what the agent can call, which credentials it can reach, what it can delete) needed a second human to review them. In a small company there is one second human, and they have other work. Holding every change for that one person was safe on paper. In practice changes queued behind them, and some got past the hold anyway.

## What happened

**The hold leaked twice.**

- A fix to the credential broker was held for review. It lived on the same branch as some unrelated test work. That branch was merged into a release batch for the tests, the batch passed, and it was deployed. The held change went live unreviewed. Nobody decided to ship it. The hold existed only in a ticket.
- A deploy refused to run with an uncommitted change in the working tree. Committing that change on its own let the deploy through, but the change had never been through the full test run, and it shipped internal names into a release meant for other people. The next full run caught it.

**The review was replaced, not skipped.** Security-boundary changes now get an independent adversarial review before the owner decides. The reviewer is an agent that did not build the change, is **not shown the builder's write-up or conclusions**, and is asked to break the change. It reads the code and returns approve, approve with conditions, or block for each item, with concrete findings. Conditions are built and tested before the change merges.

The first pass covered five items. All five came back "approve with conditions", each with conditions to build and test first. It also found that one of the changes under review wasn't live at all: it had been held out of an earlier release.

The same idea worked on something unrelated to security. A public page had been through several internal reviews by people, and agents, who already knew what the system was. A fresh agent given only the address and a plausible reader's role, and banned from reading anything else, reported that nothing on the first screen said what the thing actually was. Every earlier reviewer had filled that in from what they already knew.

## The rule

1. **Give the reviewer the artefact, not your reading of it.** A reviewer handed the builder's conclusions tends to confirm them. Withhold the summary, the hypothesis and what you're worried about. Ask it to break the thing.
2. **Ask for a verdict per item, with findings.** "Looks good" is not a review. "Approve with conditions: X, tested by Y" is something the owner can decide on.
3. **The human still decides.** An adversarial review replaces the queue, not the judgement. And attack material for hostile-input tests is still better written by a person: the same system writing both the attacks and the defences is a weaker test.
4. **A hold has to live in the history, not in a ticket.** Before merging a branch, list its commits against the batch and check each one against the open holds. Keep a held change on its own branch, or revert it in the batch with a note.
5. **A change committed to clear a deploy guard goes through the same gate as everything else,** or it moves out of the tree being deployed. The guard that refused it was doing its job.
6. **Never reuse a reviewer.** Once it has seen the artefact, it has the builder's problem. Rerun with a fresh one.

**The tell:** a review queue that waits on one person, or a review that agrees with the builder on every point.
