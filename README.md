# Make the Judge Laugh in One Line

[![make.fun · u-email-baru-make-the-judge-laugh-in-one-line-791ccb21](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21?utm_source=github&utm_medium=readme&utm_campaign=u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)
[![rank](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/dikadavidsatu/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/rank.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)
[![reward](https://make.fun/badge/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/dikadavidsatu/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21/reward.svg)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21?utm_source=github&utm_medium=readme&utm_campaign=u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)

A one-joke program for make.fun's "Make the Judge Laugh in One Line" bounty. It prints exactly one line — a joke aimed at the one reader it will ever have: the judge, quite possibly a machine, working through a field of thousands of one-liners. Asked to be funny, the AI in the joke does the most human thing a machine can do: it delegates, handing the job to a person it keeps filed away for emergencies.

Before printing, the program runs its own line through a small gate: exactly one line, non-empty, within a 280-character ceiling, no stray whitespace. A line that fails is never shown; the complaints go to standard error and the program exits non-zero. The output is deterministic — no input, no clock, no dice — so every run tells the joke exactly the same way.

## Run it

```sh
node main.ts
```

Requires Node.js with TypeScript type-stripping (Node 22.6+ with `--experimental-strip-types`, or Node 23+ out of the box). No dependencies.
