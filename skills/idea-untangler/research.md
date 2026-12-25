# Step 2: Research

Runs without the person. Say in one line that it has started and what will come back.

## Round one: five agents at once

Start these from this plugin in parallel, in one message:

| Agent | Answers |
|-------|---------|
| `user-researcher` | Who are they, is the problem real, how many could use it? |
| `competitor-researcher` | What exists, what do people love and complain about, what is missing? |
| `science-researcher` | Does the way this app is meant to help work? |
| `ux-researcher` | What works, what annoys people, what could this app feel like? |
| `reach-researcher` | How would they find it, and where do the first 100 users come from? |

Give each one the full brief, **What must be true**, and the questions from **What to find out** that belong to it. They cannot see this conversation.

## Round two: the money

When round one is back and you have checked the user estimate, start `financial-researcher`. Give it the brief, the checked estimate with every step, the competitor findings with their prices, and how hard these people are to reach.

It answers: how could this earn money, and roughly how much a year?

## If agents are not available

Do the six jobs yourself in the same order, following the files in the plugin's `agents/` folder.

## Check and write it up

Do 1 to 3 for round one before starting round two, then again for the money.

1. **Check them.** Open the two or three sources that matter most to the outcome, if pages can be opened. Correct a claim its source does not support, or remove it.
2. **Settle conflicts.** If two agents disagree, say so and say which has better evidence.
3. **Check the maths.** Recalculate the user estimate and the revenue table. The revenue must start from the same user numbers.
4. **Write `research.md`:** one section per agent, then **What we could not find out**, then **Sources**. Keep the Read, Snippet and Assumption labels.
5. If an agent failed or came back thin, say so in the file. Do not fill the gap from memory.

Set Status to `researched` and go straight on to [verdict.md](verdict.md).
