# Knowledge File Map

The most common Project mistake is putting everything in one place. Use this map to decide where each piece of information belongs.

## Instructions, knowledge, or skill?

| If the content is... | Put it in... | Why |
|---|---|---|
| A rule about how Claude should behave every time | Instructions | Always loaded, always applies |
| A fact that is stable but detailed (history, product specs, rate cards) | Knowledge file | Loaded when relevant, easy to update |
| A fact that changes often (current metrics, open deals) | Knowledge file with a "last updated" line | Keeps instructions from going stale |
| A procedure you repeat with the same steps | Skill | Reusable and testable on its own |
| A long reference doc (policies, glossaries) | Knowledge file | Keeps instructions short |
| A one-off request | The chat | Not durable |

## Suggested file set

```
knowledge/
  00-README.md              What each file is and when it was last updated
  10-about-the-business.md  Offer, audience, positioning, what you do not do
  20-evidence-ledger.md     Claims table (see evidence-ledger-template.md)
  30-voice-and-style.md     Style guide (see voice-and-style-guide-template.md)
  40-examples-good.md       3 to 5 pieces of past work you'd be happy to repeat
  50-examples-bad.md        2 to 3 pieces that missed, with notes on why
  60-glossary.md            Terms, product names, preferred spellings
```

## Naming rules

- Number prefixes keep files in a sensible order.
- One topic per file. If a file needs two headings that could stand alone, split it.
- Put a `Last updated: YYYY-MM-DD` line at the top of anything that changes.

## Update cadence

| File | Review |
|---|---|
| Evidence ledger | Whenever a new result or correction comes in |
| Examples | Quarterly |
| Business overview | Quarterly |
| Voice guide | Only when feedback repeats |
| Instructions | Only when a test prompt fails twice |

## Things that should never go in a Project

- Passwords, API keys, or tokens
- Government ID or financial account numbers
- Customer or employee personal data you don't have the right to share
- Anything covered by an NDA, unless your agreement allows it
