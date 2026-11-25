# A classifier is not a security boundary

## The shape

An agent needs access to a large catalogue of third-party tools, far too many for a person to review one by one. So you build a classifier: read each tool's name, description, tags and argument schema, decide whether it only reads, and open the read-only ones to the agent automatically.

The classifier passes its tests. The tests were written by the same person who wrote its rules, from the tools they had in mind. The catalogue was written by someone else.

## What happened

Before letting the classifier grant anything, I had it attacked. Two independent red-team rounds looked for tools it would call "read" whose own metadata showed a write, an admin action or a credential.

The first round found 24 distinct ways through. The rules were rewritten as allowlists, and the second round still found 12. The bypasses were the same kind every time: verbs glued to other words or inflected so they no longer matched, ordinary write verbs that weren't on any list, near-variants of the hint strings, and fields the classifier never read at all. The structural holes closed. The free-text gaps didn't, and more rules won't close them, because the input is open vocabulary written by a third party.

The classifier's own author, an agent, reached the same verdict in its hand-back: not safe enough to grant access automatically.

Two smaller lessons came out of the review:

- **Agreeing signals from one author are one piece of evidence.** The description, the tags and the "read-only" hint were all written by the catalogue, and the catalogue's documentation says its hints are best-effort guesses from the description. Three fields saying the same thing were one opinion, repeated.
- **The strongest control was outside the classifier entirely.** A separate connection with read-only credentials, so the upstream service itself refuses writes, needs no judgement about any tool.

## The rule

**A classifier can propose and it can refuse. It must never be the thing that grants.**

1. **Let it draft the list a person approves.** It saves the reviewer time and catches the obviously dangerous. The approval is the boundary, not the verdict.
2. **Enforce the argument shape at the layer every call passes through.** Bulk approval is only safe where the broker making each call can check the arguments itself: ids must be ones the account already returned, cursors are passed back unchanged, no undeclared or free-form arguments (no full URLs in place of ids), and nothing can select another party's data. A tool that doesn't fit that shape is approved by a person, one at a time.
3. **Count evidence by independent source, not by field.** Official API documentation, published schemas, granted credential scopes and a controlled behavioural test are separate sources. Three fields from one catalogue are not.
4. **Red-team before it grants, not after.** A guard tested only by its author has been tested against the author's imagination.

**The test:** if this classifier is wrong once, what does the agent get? If the answer is "a write it was never approved for", the classifier is standing where a boundary should be.

This is the same lesson as the [first section of the main README](../README.md#1-a-rule-in-a-prompt-is-weaker-than-a-missing-tool), one layer down: enforce with capability, not with a judgement about intent, even when the judgement is made by code.
