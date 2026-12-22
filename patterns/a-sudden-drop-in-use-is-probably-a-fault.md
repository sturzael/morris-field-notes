# A sudden drop in use is probably a fault

## The shape

People stop answering an agent. The easy reading is that they've lost interest, and the easy response is to redesign what it says. Habits fade gradually. Faults fall off a cliff.

## What happened

I had been answering the agent's cards within a day about a third of the time: 20 of 59. From late November it was 0 of 147. The first reading was that I'd stopped using it.

The app was signing me out three days after each login, however often I used it. The server renewed its own record of the session and never sent the browser the new cookie. None of 16 real sessions had lasted past three days.

It may not explain everything: for three days in December I was signed in and still tapped nothing. But it was a fault with a fix, and it came before any redesign.

## The rule

**When use drops suddenly, check that people can get in before asking why they left.**

1. Plot use by day and find the date. Then look at sign-ins and releases around it.
2. Follow one real message all the way to the screen the person looks at.
3. Count only what people did. The agent closing its own cards hides the drop.
4. Test a session by moving time forward and checking the browser's cookie, not only the server's record.
5. Raise an alert when someone hasn't been signed in for days and work is waiting for them.
