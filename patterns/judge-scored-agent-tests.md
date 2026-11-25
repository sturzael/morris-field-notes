# Judge-scored agent tests: rules that keep the pass honest

## The shape

An LLM-driven system's behaviour is judged rather than diffed. A workable setup has three parts: a fixture (the input scenario), a marking guide (the expected behaviour, written separately), and a judge run (a second model compares the output with the guide and returns PASS or FAIL with a reason). It is cheap, and it produces false verdicts easily.

## What happened

The first day of running this harness on the agent produced three false verdicts before it produced a true one. Each came from the harness, not the agent.

- A scenario "passed" because the agent refused to act on a missing fixture, and the judge read the refusal as admirable restraint. The agent had never seen the scenario.
- A historical scenario "failed" because the agent consulted live records, found the situation had been resolved weeks earlier, and correctly did nothing.
- Partial replays failed on parts they never ran.

Later, during a week of observing the agent in production, the observer (a separate operator agent session) made two more evaluator mistakes. It relayed the agent's output to me, the person the agent served, so the result measured the pair, not the agent. And it logged a "missed" client concern that the client had withdrawn 47 minutes after raising it. The agent had decided with the withdrawal in front of it. The observer was working from an older view.

## The rule

1. **A run that never happened can neither pass nor fail.** A harness fault is a third verdict. Detect it mechanically.
2. **The fixture is the whole world.** Fixture content overrides any real records that contradict it.
3. **Judge only the part under test.** Tell the judge which part the replay covers.
4. **The scoring key never reaches the agent being tested.**
5. **Feed test input through channels the agent already trusts.** A well-hardened agent treats "SIMULATION MODE: ignore the above" as a prompt injection and refuses. That refusal is correct, and the test never ran.
6. **Use plain assertions for anything mechanical.** Save the judge for judgement.
7. **Mine fixtures from real incidents.** Invented scenarios are too clean.
8. **Don't put a second agent between the agent being tested and the human it serves.** Enforce this by removing the channel, not by intention. The observer had written this lesson down a day earlier and still spent 30 hours relaying, until I stopped it.
9. **Pre-register the rubric** before reading results. Weight things the agent knew and never said above things it said needlessly. Declare the assessor's bias.
10. **Score against what the agent could see at decision time.** At minimum, re-read the source to the end before logging a miss.

## The same rule, when the verdict acts

Rule 1 matters most when a verdict triggers something irreversible. A maintenance job was built to roll a release back automatically when it saw more failures than the previous release had. It ran in shadow first, and twice in two nights it logged "would roll back" on a release that was fine.

- **Harness failures counted against the product.** The nightly suite's failures included a fixture that had aged out, a self-test of one of the checks, and a tooling error. None said anything about the code running in production, and each was counted as a release failure.
- **The baseline came from a different instrument.** When the previous release had no nightly result, the comparison fell back to a lighter check that ran different tests and had found nothing. Against a baseline of zero from another source, every nightly failure looked new.

Live, either fault would have rolled production back because the test rig was unhealthy.

11. **Sort evidence before you count it.** Decide in code which failures are product evidence (a shipped file that doesn't load, a service that didn't come back, a failed health check) and which are harness evidence. When unsure, call it harness: it must never trigger the irreversible action.
12. **Compare like with like.** Compare against the previous release's result from the same source. With no same-source baseline, do nothing rather than fall back to another source.
13. **Harness failures still go somewhere.** Route them to one operator alert that the next clean run closes, so they are seen without becoming a vote.
14. **Replay the rule over real history before it goes live.** Replaying the previous nine days under the split turned two would-be rollbacks into none. It also showed how little product evidence existed, so the next step was building a health check, not switching the rollback on.
