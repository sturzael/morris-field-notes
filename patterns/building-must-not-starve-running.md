# Building must not starve running

## The shape

The production agent and the agents that build it draw on one usage allowance. A large build run is given a budget in its own terms, and stops cleanly when it reaches it. The allowance is now empty, and the next production job is refused.

## What happened

I told a build run to use the rest of the week's allowance. It stopped at its own limit that evening, and its handover looked healthy. At 02:18 the production agent's next job was refused, and everything it does with a model stopped for about 60 hours: no morning brief, no inbox, no follow-ups. The build run is the likely cause. I haven't confirmed it from the account's own usage records. It was also the second time that week: the same allowance had run out six days earlier, for about a day.

The recovery had its own lesson. A release that handled long pauses properly was ready, but a late test failure pushed it to an hour after the allowance came back. In that hour the old version ran, looked back one day instead of three, and marked itself up to date. 23 emails were never looked at by the agent, and I was given a list to go through instead.

## The rule

**Before a large build run, ask what production runs on.**

1. Give production its own allowance. If you can't, reserve several days of its normal use and cap the build below that.
2. End every build run with "is production still running?", asked after the run stops.
3. A refusal at a usage limit is a pause, not a failure. Say so once, and say when it ends.
4. Code that handles a one-off change of state has to be live before the change. Afterwards, the evidence it was written to read is gone.
