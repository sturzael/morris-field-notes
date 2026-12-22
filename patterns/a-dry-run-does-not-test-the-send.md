# A dry run doesn't test the send

## The shape

Everything around sending a message is tested: the rules, the wording, the limits. The tests stop just before the send, because nobody wants a test to message a real person. So the one step that matters is the one that is never run.

## What happened

An agent added a comment to a small program that sits inside a quoted string in the send script. The comment contained quotation marks. The shell ended the string there, so every real post, to clients included, would have gone out broken.

The syntax check passed. A reviewer read the change and passed it. The test suite used dry runs. The next agent to touch it ran the script against a fake Slack and saw it at once. Nothing had been released.

## The rule

**Run every real send path against a fake receiver, and compare what arrives with what you meant.**

1. Block the real network first.
2. Use awkward text: quotes, dollar signs, new lines, emoji, a message at the length limit.
3. Check the message, the receipt, the exit code and how many arrived.
4. Make reviewers say whether they ran it or read it.
