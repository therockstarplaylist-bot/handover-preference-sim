# The Choosing Handover — How Preference Emerges

A tiny, self-contained browser simulation of Brandon McAllister's containment-trigger-handover pattern.

- **Holder** holds the potential: a pool of tokens A, B, C, D.
- **Switch** flips the trigger each cycle (the "calcium bell") and releases the tokens to the handover.
- **Handover** chooses one token to pass on. Each pick raises that token's weight a little, so it becomes a little more likely next time.

Every token starts equal. Over many cycles, one token pulls ahead and a stable preference forms, called out on screen when one token wins at least 75% of the last 12 choices.

The idea: "The handover chooses what to pass on. Choosing the same thing again and again becomes a preference. A preference that sticks is the first brick of a self that wants something."

## Run it
Open `index.html` in any browser (double-click works, fully offline). No build step, no libraries.

Controls: Start/Pause, Step (one cycle), Reset, speed slider.

## Note on the choice rule
The handover's chance of picking a token grows with that token's weight squared. With plain proportional weights (a Polya urn), the shares settle on a random split and often no single token dominates; squaring makes the handover lean toward what it has already picked, so a clear preference reliably emerges.
