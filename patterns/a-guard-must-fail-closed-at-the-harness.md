# A guard must fail closed at the harness, not only inside itself

## The shape

A safety guard runs before each tool call. Inside, it is careful: it refuses on any error and on any doubt. But the agent's harness decides what the guard's result means, and the harness has its own defaults.

## What happened

In the command-line agent I use, a pre-tool hook blocks a call by answering "deny" in time, or by exiting with one particular code. Any other failure lets the call through: a crash, an out-of-memory kill, or no answer before the time limit. My own jobs were protected against a crash but not a freeze. Jobs for other companies were protected against neither. None of the guard's own tests could show it. This was reproduced in tests; I don't know of a case in live work.

It surfaced as a red test on an overloaded machine. The test passed three times out of three when run alone, which usually earns the label "flaky". It was investigated instead. The red row itself turned out to be a correct refusal that the test had mislabelled. The hole was found on the way to working that out.

## The rule

**Make every way the guard can die produce the one result that blocks.**

1. Wrap the guard so that a timeout, a kill and a crash all become the blocking exit code, inside the harness's own time limit.
2. Test the real harness with a guard that hangs, dies, exits with the wrong code and prints nothing. The tool must not run in any of them.
3. Apply it to every class of job. The one without the wrapper is the hole.
4. Say what is left. A machine too starved to start the wrapper in time still gets a yes, and only the harness's maker can close that.
