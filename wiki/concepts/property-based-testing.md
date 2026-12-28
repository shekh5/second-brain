---
type: concept
tags: [testing, software-engineering]
sources: [turning-slop-into-gold]
created: 2026-12-28
updated: 2026-12-28
---

# Property-based testing

**In one line:** instead of writing individual test cases, state a *property* that must always
hold, and let a tool generate hundreds of random inputs to try to break it.

## How it works
```
 example test:   sort([3,1,2]) == [1,2,3]          ← one case you thought of
 property test:  for ANY list xs:                  ← tool generates many xs
                   sort(xs) is ordered
                   sort(xs) has the same items as xs
 failure found ─► tool "shrinks" it to the smallest failing input
```
(note: general knowledge, not from a source)

For UIs, the "input" is a random sequence of user actions (clicks, typing, navigation), and the
properties are things like "no crash" or "the list never shows duplicates" (note: general knowledge,
not from a source). The talk's team uses a library called **Bombadil** for property-based UI
testing, and it has already caught UI bugs (src: [[turning-slop-into-gold]]).

## Why it matters / when to use it
Example tests only cover cases someone thought of, and agents write *a lot* of code. Property tests
explore cases nobody imagined (note: general knowledge, not from a source). These techniques used
to be too costly to write and maintain, but agents cut that cost, so this is "a golden age of
software testing and verification" (src: [[turning-slop-into-gold]]).

## Trade-offs
| Pro | Con |
|---|---|
| Finds edge cases humans don't think of (note: general knowledge, not from a source) | Hard part is naming good properties (note: general knowledge, not from a source) |
| Shrinking gives a minimal failing example (note: general knowledge, not from a source) | Random, so it's not a proof (unlike [[formal-verification]]) (note: general knowledge, not from a source) |
| Agents make the tests cheap to write (src: [[turning-slop-into-gold]]) | Slower than unit tests; flaky if the system isn't deterministic (note: general knowledge, not from a source) |

## Real-world examples
- Bombadil for UI property testing on a desktop agent app (src: [[turning-slop-into-gold]]).
- Hypothesis (Python), fast-check (JavaScript) and QuickCheck (Haskell, the original) are popular libraries (note: general knowledge, not from a source).

## Related
[[differential-testing]] — also random inputs, but checks that two implementations agree
[[formal-verification]] — proves the property for *all* inputs instead of sampling
[[runtime-verification]] — the agent running the app itself; property tests can drive it

## Sources
- [[turning-slop-into-gold]]
