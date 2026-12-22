# Test with the shape the producer writes

## The shape

One part of the system writes a record and another reads it. The reader's test uses a record typed by hand, by whoever wrote the reader. The code and its test agree with each other, and neither agrees with the real thing.

## What happened

The agent is meant to learn when I correct it. For five days it learned nothing from what I wrote in Slack. The store kept a list of allowed fields, and the text of my message wasn't on it, so my words were thrown away as they were saved. The test passed because it skipped the saving step.

After that was fixed, someone who hadn't read the matching code wrote a blind test. Five corrections should each have changed a later decision. None did. The matcher looked for one set of field names and the real records used another. The existing tests were green because they used the matcher's names.

## The rule

**Build test records from the code that writes them, and save them before you read them.**

1. Use the producer's own code, or a real record with the private parts removed.
2. Test the whole trip: write, then read.
3. Test the outcome you want. "A correction changes the next decision" would have caught both faults.
4. Have someone write the test before they read the code it checks.
