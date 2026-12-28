---
type: concept
tags: [ai-agents, testing, coding-agents]
sources: [turning-slop-into-gold, ai-native-sdlc-playbook, cognition-40x-merged-prs]
created: 2026-12-28
updated: 2026-12-28
---

# Runtime verification (for coding agents)

**In one line:** let the agent run the code it wrote and check the result itself, using the same
debugging tools a human would, then hand back proof (video, screenshots) instead of just a diff.

## How it works
```
 agent writes code ─► builds + launches app ─► drives it (DevTools / CLI) ─► records evidence
                                                        ▲                          │
                                              feature map: names every      video, screenshots,
                                              feature from the user's view  diagrams ─► reviewer
```
- **Real debugging tools:** e.g. the Chrome DevTools Protocol (the interface Chrome's developer tools use to inspect and control a page) (src: [[turning-slop-into-gold]]).
- **Feature map:** a site map of every feature from the user's point of view. It gives humans and agents shared vocabulary, so "the thingy in the left sidebar" is unambiguous (src: [[turning-slop-into-gold]]).
- **Custom CLIs inside skills:** a reusable driver script instead of the agent improvising each time. It uses fewer tokens, and the driver itself can be tested (src: [[turning-slop-into-gold]]).
- **Review artifacts:** code review shrinks to looking at videos, screenshots, diagrams and proofs (src: [[turning-slop-into-gold]]).

## Why it matters / when to use it
An agent that can't run its code is guessing. The AI-native SDLC playbook has the agent verify its
own work with tests, builds and screenshots before review (src: [[ai-native-sdlc-playbook]]).
Cognition runs every service locally in hourly-rebuilt VMs so agents can test end to end
(src: [[cognition-40x-merged-prs]]); see [[ephemeral-environment]]. Verification is also where most
of the tokens go: the speaker and a peer report spending most of their tokens on it (src: [[turning-slop-into-gold]]).

## Trade-offs
| Pro | Con |
|---|---|
| Catches bugs that static checks miss (actual behaviour) (src: [[turning-slop-into-gold]]) | Costs tokens and compute; often most of an agent's budget (src: [[turning-slop-into-gold]]) |
| Review becomes fast: watch a video instead of reading every line (src: [[turning-slop-into-gold]]) | Needs a runnable environment with every service (src: [[cognition-40x-merged-prs]]) |
| Reusable CLIs make it cheaper and testable (src: [[turning-slop-into-gold]]) | Only checks the paths the agent tried, so it's not a proof (note: general knowledge, not from a source) |

## Real-world examples
- A desktop agent app: runtime-verification skills with a feature map and the Chrome DevTools Protocol. On each release, an automated project fuzzes the whole app like a real user, opens a fix PR per bug and auto-merges it (src: [[turning-slop-into-gold]]).
- Cognition: hourly-rebuilt VMs with every service running locally (src: [[cognition-40x-merged-prs]]).
- Playwright or Puppeteer scripts that screenshot a page after each change are a common DIY version (note: general knowledge, not from a source).

## Related
[[deterministic-guardrail]] — layer 2 of the trust pyramid; runtime verification is layer 3
[[property-based-testing]] — generate many inputs automatically instead of hand-picked paths
[[formal-verification]] — the strongest form of verification
[[ephemeral-environment]] — the place where agents can run everything
[[agent-observability]] — the production cousin: traces of what actually happened

## Sources
- [[turning-slop-into-gold]]
- [[ai-native-sdlc-playbook]]
- [[cognition-40x-merged-prs]]
