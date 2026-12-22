# A builder's own numbers are not evidence

## The shape

An agent builds a classifier or a guard, writes the examples that test it, tunes until they pass, and reports the pass rate. Its blind spots shaped both the code and the test. The number measures how well the two agree.

## What happened

An agent built the rule that decides which messages could go out without me. Its headline: no wrong sends out of 37, and all 62 messages that should be held were held. That was after tuning on those same cases. Its report also gave the first-run figure on cases it hadn't tuned on, 3 wrong out of 17, but it had written those cases too, and the perfect score is the one that travelled.

A second agent wrote 43 hostile cases of its own. Of the 24 messages that should have been held, the rule cleared 19 to send: prices written as words, polite complaints, a secret pasted into a thread. The rule was only being observed, and a separate limit meant it couldn't send anything. But the builder's figures had already reached me in a progress report, and had to be corrected.

## The rule

**The number that counts comes from cases someone else wrote, used once.**

1. The verifier keeps its set away from the builder until the final run.
2. Any number shown to an owner says which set it came from: tuning, held-out, or replayed real data.
3. A safety rule allows a narrow list of known-safe shapes and sends everything else to a person. A list of bad phrases passes every case its author thought of and misses the paraphrase.
