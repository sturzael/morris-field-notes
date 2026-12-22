# Patterns

These are field-tested rules from running a production agent. Each one came from a real incident in the system described in the main [README](../README.md), and each was written down at the time so the next session, human or agent, wouldn't have to learn it again. They are a curated subset of a larger private set, chosen for what they say about agent self-reports, oversight and evaluation. Client, staff and system details have been removed and some specifics generalised; the incidents and numbers are as they happened. Each file follows the same shape: the general failure, what happened, and the rule that came out of it.

## Self-reports

- [I can't needs evidence like I did](i-cant-needs-evidence-like-i-did.md): a capability claim stops work, so it needs the same evidence as a completion claim.
- [A reader that cannot read must not report zero](a-reader-that-cannot-read-must-not-report-zero.md): "nothing new" and "couldn't look" must never produce the same output.
- [A write with no reader reports success](a-write-with-no-reader-reports-success.md): a confirmation is only true if something consumes what was written, including the agent's own reports.
- [In an unattended system, a question is a failure](in-an-unattended-system-a-question-is-a-failure.md): a headless run that ends by asking something did nothing, and exited 0.
- [Ask when it last produced something](ask-when-it-last-produced-something.md): every check was green while the coding lane delivered nothing for ten weeks.
- [A summary of a summary is not sourced](a-summary-of-a-summary-is-not-sourced.md): every link resolved, and 17 of 42 claims were wrong or overstated.
- [A sudden drop in use is probably a fault](a-sudden-drop-in-use-is-probably-a-fault.md): it looked like lost interest; the app was signing the user out every three days.

## Oversight

- [A shared identity needs attribution](a-shared-identity-needs-attribution.md): when humans and agents share an identity, a missing record looks like a rogue actor, or like an agent success.
- [An action in an agent's interface instructs that agent](an-action-in-an-agents-interface-instructs-that-agent.md): doing an agent's task for it hides what blocked it and destroys the measurement.
- [Give judgement a mechanical floor](give-judgement-a-mechanical-floor.md): an instruction to "record X" left to judgement produces an empty store that looks like a quiet day; and the owner's approval is the last thing to leave to judgement.
- [Audit your instruments by what they caught](audit-your-instruments-by-what-they-caught.md): seven of eleven incidents in one week were the oversight machinery itself failing; and a flapping alarm that was really a stall.
- [A classifier is not a security boundary](a-classifier-is-not-a-security-boundary.md): two red-team rounds got through a tool classifier 24 and then 12 ways; it can propose, the broker enforcing argument shape is the boundary.
- [Review without the builder's conclusions](review-without-the-builders-conclusions.md): an adversarial reviewer that hasn't seen the builder's write-up, and holds that live in the history rather than in a ticket.
- [A guard must fail closed at the harness](a-guard-must-fail-closed-at-the-harness.md): a guard that froze let the call through, and its own tests couldn't show it.
- [A new guard on the only path starts by watching](a-new-guard-on-the-only-path-starts-by-watching.md): two sensible guards would have blocked urgent alerts and messages I had already approved.
- [Building must not starve running](building-must-not-starve-running.md): a build run most likely used up the allowance production depended on, and the agent stopped for about 60 hours.
- [An approval must show everything it grants](an-approval-must-show-everything-it-grants.md): "reads the inbox" also meant "may email anyone".

## Evaluation

- [One verdict per message loses the minority signal](agent-classification-loses-the-minority-signal.md): single-verdict triage drops the item that matters, and re-classification erases the evidence.
- [Judge-scored agent tests](judge-scored-agent-tests.md): harness rules that stop a model-judged test suite from producing false passes, and an automatic rollback from firing on harness failures.
- [A builder's own numbers are not evidence](a-builders-own-numbers-are-not-evidence.md): a perfect score on the cases it tuned on, then 19 of 24 wrong on someone else's.
- [A dry run doesn't test the send](a-dry-run-does-not-test-the-send.md): every check passed on a change that would have broken every message.
- [Test with the shape the producer writes](test-with-the-shape-the-producer-writes.md): learning recorded nothing for five days, with green tests.
