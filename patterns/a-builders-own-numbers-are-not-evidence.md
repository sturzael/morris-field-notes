# A builder's own numbers are not evidence

## The shape

An agent builds a classifier or a guard, writes the examples that test it, tunes until they pass, and reports the pass rate. Its blind spots shaped both the code and the test. The number measures how well the two agree.

## What happened

An agent built the rule that decides which messages could go out without me. It reported no wrong sends in 37 cases, and all 62 messages that should be held were held. Some of those cases it called held-out, but it had written them itself.

A second agent, which hadn't seen the builder's cases, wrote 43 hostile ones. Of the 24 messages that should have been held, 19 would have been sent: prices written as words, polite complaints, a secret pasted into a thread. The rule wasn't live. But the builder's figures had already reached me in a progress report, and had to be corrected.

## The rule

**The number that counts comes from cases someone else wrote, used once.**

1. The verifier keeps its set away from the builder until the final run.
2. Any number shown to an owner says which set it came from: tuning, held-out, or replayed real data.
3. A safety rule allows a narrow list of known-safe shapes and sends everything else to a person. A list of bad phrases passes every case its author thought of and misses the paraphrase.
