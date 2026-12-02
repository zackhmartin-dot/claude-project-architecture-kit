# Claude Project Architecture Kit

Templates for turning a Claude Project from a folder of chats into a working system.

Most teams paste a long prompt into Project instructions, upload a pile of files, and wonder why results are inconsistent. This kit separates the three things that need to live in different places: **instructions**, **knowledge**, and **skills**.

## The problem it solves

- Instructions get bloated and contradict themselves.
- Facts that change (numbers, pricing, history) are buried inside prose.
- The same procedure gets re-explained in every chat.
- Nobody can tell which claims are verified and which are guesses.

## What's inside

| Path | What it is |
|---|---|
| `templates/project-instructions-template.md` | Fill-in skeleton for Project instructions: role, rules, voice, output formats |
| `templates/knowledge-file-map.md` | What belongs in instructions vs. knowledge files vs. skills, with naming and update cadence |
| `templates/evidence-ledger-template.md` | A claims table with a status for every fact (verified, approximate, inferred, unverified) |
| `templates/voice-and-style-guide-template.md` | A short style guide the Project can follow and check against |
| `examples/fictional-consultant/` | A complete worked example for a made-up analytics consultancy |
| `docs/design-principles.md` | The reasoning behind the structure |

## How to use it

1. Copy `project-instructions-template.md` and fill in role, audience, and rules. Keep it under about 1,500 words.
2. Move anything that changes (metrics, rates, history, product facts) into knowledge files using the file map.
3. Build the evidence ledger before you let the Project write anything that makes claims.
4. When you repeat a procedure three times, turn it into a skill instead of adding more instructions.
5. Test with five real prompts (see `docs/design-principles.md`) and fix the file that caused the miss, not the prompt.

## Who it's for

Consultants, founders, and marketing or operations leads who use Claude daily and want consistent output without re-explaining context every chat.

## Notes

Everything here is generic. The example company, people, and numbers are fictional. Use, adapt, and share under the MIT license.

Built by Zack Martin.
