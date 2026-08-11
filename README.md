# Reckoning — extrapolate it out, then bring it back

**Take one idea — even a silly one — and extrapolate it as far as it will go, to see what shakes out at the other end of the tree.** Then bring it back to a decision you can act on this week.

**▶ Use it: [divergentfutures.co/reckoning](https://divergentfutures.co/reckoning/)**

A [Divergent Futures](https://divergentfutures.co) project. Companion to [Prebuild](https://divergentfutures.co/prebuild/), which answers *what do I build and what does it cost*. Reckoning answers *why doesn't this work yet, and when will it*.

---

## Why it's called Reckoning

Dead reckoning is navigation by extrapolating forward from a known fix, using a known speed and heading. That is exactly this method: take a measured present, apply measured rates, project.

It also carries the right warning. **Dead reckoning accumulates error**, which is why a navigator checks it against a real fix whenever one is available. Here that fix is the past — the method is run *backwards* to a year we can verify before it is trusted forwards.

## The method, in five moves

1. **Take the idea seriously, however silly.**
2. **Find the one number it hangs on, and what really sets it** — usually an interface nobody looked up.
3. **Extrapolate all the way out** — every architecture, thirty years back and thirty forward, deliberately past the point of usefulness, because the pattern is only visible from out there.
4. **Check the method backwards before trusting it forwards.** If it cannot retrodict a year you can verify, it is astrology with a spreadsheet.
5. **Bring it back** — separate what is permanent from what merely has a date on it, and say what to do on Monday.

Move 4 is the one people skip. It is also the cheapest, because the past is already recorded.

## The four kinds of constraint

Sorting a design into these is most of what the tool does, because in a mass table they all look identical:

| | Behaviour |
|---|---|
| **Physics floor** | Never moves. Water's heat capacity, conservation of energy, what a human can carry. |
| **Technology-limited** | Moves with **time**, on curves you can cite. |
| **Market-limited** | Moves with **volume**, not time. Nobody makes the part at your scale because nobody has needed one. |
| **Cost-limited** | Falls fastest of all, and affects price rather than mass. |

**The market-limited class is the one that matters and the one that had no name.** It is moved by somebody selling enough units to justify tooling — which makes a product launch the mechanism that fixes it, not something incidental to it.

## Two forward paths, never blended

- **Iterated** — today's technology on its own curve. Nothing new gets invented or manufactured. *This is extrapolation.*
- **Purpose-built** — somebody designs a component for *this* job, and technologies now in papers and low-volume production become ordinary. *This is a market bet, contingent on a commercial decision nobody has made.*

**Blending them is how extrapolation becomes marketing.** Averaged into one "the future will be better" line, the two answers become something that looks reachable by waiting. Usually it isn't.

## Honesty note that cuts against the optimism

Lithium-ion specific energy rose 4.3%/yr from 1991 to 2018, and about 1.2%/yr across mainstream cells since. Extrapolating the long-run rate to today overshoots the best available cell by 27%.

**Curves flatten, and a forecast that does not allow for that is a wish.** The optimistic path in this tool is anchored to a cell that exists in low volume today, not to a trend line.

## What is deliberately not charted

Anything with no measured history — solid-state cells, lithium-sulfur, magnetocaloric cooling. They may all arrive. None has a series you could have retrodicted, and drawing a line through a single announced point is illustration, not extrapolation.

## The privacy model

One static HTML file. No server, no accounts, no analytics, **no storage**, zero network requests. Loading a Prebuild session uses a file picker; the file never leaves your machine.

## Working with Prebuild

Feed it a `schema: "prebuild/1"` JSON and the **system-mass panel** recomputes against your governing number, run time and interface. The other three panels do not change and should not — they are technology history, not outputs of your design.

## What it isn't

- **Not a forecast.** Every rate is cited and every projection states its conditions.
- **Not validated.** Nothing in it has been built or measured. Paper end to end.
- **Not a business.** Nothing sold.

## Licence

MIT.
