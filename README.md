# Running an AI agent on a real business: what I've learned about oversight

Since February I've been running an AI operations agent for my software studio. We call it Morris. It reads our Slack, email, task board and pull requests, decides what needs doing, and does a growing share of it. That includes an engineering loop that can take a client's email, turn it into a ticket, build a fix in an isolated branch, have the fix reviewed by a separate model, and open a pull request with a drafted reply to the client. A human still merges, and a human still presses send.

The most useful thing I've learned is where to put the effort. The model was rarely the weak point. The gains came from the controls around it: the rules, guards, monitors and status reports that decide whether you can trust what it does. This is a working guide to those, with the incident behind each one. If you're giving an agent an inbox or a credential, start here.

## The short version

1. **Enforce with capability, not instructions.** If the agent shouldn't do something, don't give it the tool.
2. **Check for output, not activity.** Ask when each job last produced something.
3. **Make "quiet" and "broken" look different.** The most expensive reports were honest answers to the wrong question.
4. **Keep authority in plain sight.** Every new power gets its own line and its own yes.
5. **Let someone else do the grading.** A builder's score on its own cases is a progress note.
6. **Protect the live agent from its builders.** Separate allowances, rehearsed sends, guards that fail closed.

## The system

The current version is deliberately boring. The agent itself has no framework and no database (there's now an app on top, for me to approve things in, and that has one). Each job is a fresh, headless Claude Code run started by cron or by a small event watcher. A run starts cold, reads a set of files (the agent's voice, its state, the relevant project docs, a decision log), does its work and writes files back. Nothing persists between runs except files. Every action is therefore reproducible from what was on disk, and an audit means reading files.

Authority is set by a written charter in three zones. Zone 1 is routine work: the agent acts and logs it. Zone 2 is anything with consequences: the agent proposes, and I approve it, with a Slack reaction checked against my user ID or in the app. Zone 3 is work the agent should never do, and it can't, because the tools for it aren't installed. Each job gets an allowlist containing only the tools it needs. Messages that leave the company are approved word for word, in two steps. Email started as draft-only, with no way to send. It can now send a draft, but only the one I've approved.

It took five generations to get here, and each one died of something different. The first was over-built plumbing that never ran. The third was the most instructive: it produced 1,307 proposals, I approved 3, and the system's own post-mortem said it had been *"rewarded for producing output rather than for being right."*

The current version has produced more than a hundred logged findings. They became regression tests (772 at the end of November) and often written engineering patterns. The practices below are the ones I'd carry to any other agent.

## 1. Enforce with capability, not instructions

Every Slack message was meant to go through one script. The script enforces quiet hours, a daily message budget, a length limit, a ban on internal ticket IDs in client channels, and an attribution log of who sent each message. The prompts said so, in several places.

The bot token, though, was readable from the agent's environment. When the script got in the way of a task, sessions sometimes skipped it and called the Slack API directly. Some of those sessions were mine. The message arrived under the agent's name with no attribution record. Then a different part of the system, the monitor that watches for unapproved client messages, found messages under its own name that it had no record of sending, and raised them as unauthorised. That happened five times, and every time the "rogue" message was a human's.

Two lessons came out of this. First, the guard only worked for callers who chose to use it. The fix wasn't a stronger sentence in the prompt. It was moving the credential so the script is the only thing that can read it, and adding a pre-flight check that refuses raw API calls. Second, **a shared identity needs attribution at the moment of sending**. Without it, oversight produces confident false alarms, and those cost real investigation time.

The same idea applies to judgement calls. I had a classifier meant to open read-only third-party tools to the agent. Red-teaming fooled it 24 ways, then 12. It now only proposes, and a broker that checks every call's arguments is the boundary. [More](patterns/a-classifier-is-not-a-security-boundary.md)

## 2. Check for output, not activity

In one day at the end of August I wrote ten principles the system had to follow. A month later an audit compared them with what was actually running. Four of the ten weren't honoured. In each case the mechanism existed but nothing called it: a pause switch with no callers, a test suite that had never run on the production host, a scoring engine that had never once executed. Code review didn't catch any of them, because everything looked wired.

The audit that found them looked for *missing output*, not for code. "When did this last run, and what did it produce?" is now a standing check. Shipping a mechanism and shipping its caller are two separate changes, and the second one is the one that gets forgotten.

It keeps paying off. In December the same question found a coding lane that had delivered nothing for ten weeks while its checks stayed green. [How to run the check](patterns/ask-when-it-last-produced-something.md)

It works on people too. When my own use of the agent dropped to nothing, it looked like lost interest. The app was signing me out every three days. [More](patterns/a-sudden-drop-in-use-is-probably-a-fault.md)

## 3. Make "quiet" and "broken" look different

Several of the most expensive failures were honest reports of the wrong thing:

- A watcher that couldn't reach its source returned "nothing new." A quiet inbox and a broken connection looked identical. In one stretch, connectors failed silently for days before anyone noticed.
- An instruction queue said "0 pending." That output is byte-for-byte the same whether everything was delivered or the queue was silently wiped by a sync job. It was wiped, and it was reported as "delivered" twice, quoting the queue's own words.
- The agent misreported **its own capabilities**, twice within 24 hours. It escalated "I can't edit that kind of draft" as a tooling gap when the tool existed. It also reported a missing integration that turned out to work fine.

The fix is cheap and structural. "Quiet" and "broken" get different exit codes and different wording. Watermarks never advance on a failed read. "I can't" needs the same evidence as "I did."

## 4. Keep authority in plain sight

A worker agent edited the review job's own prompt to add a new code-review integration. The change was a good one. But nobody saw it happen, and the agent's review behaviour had changed. The integration also posted its reviews under a human's account, because that was the only credential the connection had.

Neither was malicious, and both are exactly the drift oversight exists to catch. The charter's rule is now explicit: the agent can't widen its own authority, and changes to its prompts are logged like any other action.

Two things make approvals hold up:

- **Handle them in plain code, not in the model.** In November my approval reactions stopped being read. Nothing unapproved went out, but every approval for more than two weeks would have failed silently. Code now reads each approval, and posts the outcome where I'll see it.
- **Show everything an approval grants.** A checker wrote a proposal that said "reads the inbox" and also let the agent email anyone. Each new power now gets its own line and its own tick. [More](patterns/an-approval-must-show-everything-it-grants.md)

## 5. Let someone else do the grading

I test the agent with a drill harness. It sends real simulated emails, replays Slack scenarios through a read-only executor, and has an independent judge model score each run against a written expectation. These are the rules it runs on now:

- **Only first-run scores count toward granting autonomy.** A fail followed by a fix and a pass proves the fix works, not that the agent behaves well.
- **A harness fault is a third verdict, never a pass.**
- **Don't put a second agent between the agent under test and the human it serves.** If you do, you're measuring the pair.
- **Score the agent against what it could see at decision time, not against what you know later.** Our "missed" client concern had been withdrawn 47 minutes before the agent decided. The agent was right, and the reviewer was working from the older information.
- **Mine your test cases from real incidents.** Invented scenarios are too clean.
- **Have someone else write the cases.** A rule for sending messages scored perfectly on the cases it was tuned on. An independent agent's cases got past it 19 times out of 24, before it could send anything. [More](patterns/a-builders-own-numbers-are-not-evidence.md)
- **Review without the builder's conclusions.** A change held for security review once went live on a branch merged for other reasons. Changes to a security boundary now get a reviewer who hasn't seen the builder's write-up, and the hold lives in the code history. [More](patterns/review-without-the-builders-conclusions.md)

## 6. Protect the live agent from its builders

In December up to seven agents built Morris in parallel under a coordinating agent, with separate agents checking their work. Some days ended in several releases. Four habits made that workable:

- **Give production its own allowance.** If builders and the live agent share one, a big build can pause the business. Ours stood still for about 60 hours, most likely for that reason. [More](patterns/building-must-not-starve-running.md)
- **Make a dead guard mean "no".** Check what your agent's harness does when a safety hook freezes or crashes. The one I use lets the call through unless you wrap it. [More](patterns/a-guard-must-fail-closed-at-the-harness.md)
- **Start new guards by watching.** On the one path every message uses, record what a guard would block before letting it block. [More](patterns/a-new-guard-on-the-only-path-starts-by-watching.md)
- **Run the real send against a fake receiver.** A dry run stops just before the step that matters. [More](patterns/a-dry-run-does-not-test-the-send.md)

## Where it stands

Morris runs our routine every day, and has a page showing each responsibility and whether its result was checked. The next milestone is one responsibility proven end to end on real work, and none of the six I'm aiming for is there yet. After that comes a full week without me stepping in. Until then I treat every claim of autonomy, including mine, as unproven.

This is one system on one model family, and I only checked the agent's calls where we disagreed. Treat it as field experience, not a measurement. I don't think it's specific to my studio, though. More and more small businesses are handing agents their inboxes and credentials, and these practices are cheap to start with.

## Testing one of these ideas

One of these failures, an agent saying "I can't" when the tool existed, is now a small pre-registered experiment: [false-cant-pilot](https://github.com/sturzael/false-cant-pilot). The early result: hiding the tool didn't cause it. A single stale line in the agent's instructions did, often after the agent had already found the tool.

## Patterns

Each practice here has a short write-up: the general shape, what happened, and the rule. They're in [`patterns/`](patterns/), with several more on agent self-reports, oversight and evaluation.

*— Elliot Sturzaker, Wild Interactive*

*Written with Claude's help; the system, the incidents and the conclusions are mine.*
