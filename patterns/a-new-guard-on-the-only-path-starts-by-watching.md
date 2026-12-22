# A new guard on the only path starts by watching

## The shape

Every outgoing message passes through one point. That is good design, and it means one over-broad guard there can silently stop everything.

## What happened

Twice in two days an agent added a sensible guard at that point, enforcing from its first release.

The first held back anything that didn't need me right now. In testing, it diverted a post marked urgent to an internal log, and queued "Client site is down" for the next morning.

The second refused "test" posts from scheduled jobs. It also refused "Ignore the failing test on staging", a bare thumbs-up, and messages I had already approved. If it hit an error of its own, it refused the message too.

Both were caught before release, by a reviewer whose brief was to attack exactly that risk.

## The rule

**Ship it recording what it would have blocked, and blocking nothing.**

1. Turn it on only after reading that record against real traffic and agreeing with every line.
2. Exempt what a person has already approved, and anything urgent.
3. Match the whole message or an exact class, never "contains the word".
4. If a noise filter breaks, let the message through and log the error. A safety guard is the opposite: [it fails closed](a-guard-must-fail-closed-at-the-harness.md). Decide which one you are building.
