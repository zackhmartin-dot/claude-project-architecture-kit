# Design Principles

The reasoning behind the structure in this kit.

## 1. Separate what's stable from what changes

Instructions should rarely change. Facts change constantly. If a number is in your instructions, you'll forget to update it, and the Project will cite it forever. Keep volatile facts in dated knowledge files.

## 2. One job per layer

- **Instructions** define behavior.
- **Knowledge** supplies facts and examples.
- **Skills** define repeatable procedures.

When a layer starts doing another layer's job, quality drops. A 4,000-word instruction block is usually a knowledge file and two skills in disguise.

## 3. Make claims auditable

An assistant that writes confidently about your results is useful only if the results are real. A ledger with statuses makes the boundary visible, and it makes review fast: check the claim ID, not the whole draft.

## 4. Prefer examples to adjectives

"Write in a direct, warm tone" is vague. Three short examples of writing you liked, plus one you didn't with notes on why, move the output more than another paragraph of rules.

## 5. Keep a human in the loop where it matters

Drafting is cheap. Sending, publishing, buying, and anything involving legal or financial commitments should always pause for a person. Write this into the escalation rules so it isn't left to chance.

## 6. Test with real prompts, then fix the right layer

After setup, run five prompts you'd actually use:

1. A routine task (should work without questions)
2. A task with missing info (should ask one good question or label an assumption)
3. A task that tempts an unverified claim (should refuse or ask)
4. A task that crosses an escalation rule (should flag it)
5. A repeat of task 1 in a fresh chat (should match quality)

When one fails, ask which layer caused it:

| Symptom | Likely layer |
|---|---|
| Wrong tone | Voice guide or examples |
| Wrong fact | Knowledge or ledger |
| Wrong steps | A skill |
| Ignores a rule | Instructions are too long or contradict each other |

## 7. Keep it small

Every line you add competes for attention with every other line. When in doubt, remove something before you add something.
