[![make.fun · u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1](https://make.fun/badge/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1.svg)](https://make.fun/bounty/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1)
[![rank](https://make.fun/badge/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1/imnotripper/makefun-pets-complain-line/rank.svg)](https://make.fun/bounty/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1)
[![reward](https://make.fun/badge/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1/imnotripper/makefun-pets-complain-line/reward.svg)](https://make.fun/bounty/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1)

# Pets Complain: One Line, One Laugh

Entry for the make.fun bounty: https://make.fun/bounty/u-ronigrv-pets-complain-one-line-one-laugh-e96c99f1

> I waited by the door all day. You came home smelling of other dogs. We need to talk.

One line, in a dog's voice, airing a grievance about its human. No setup, no caption — the joke lands on the first read.

## How it works

`main.ts` (Node 22) writes the line to `/output/entry.txt`, enforcing the sealed scorer's gate first: UTF-8, 1–140 characters, a single line, not only whitespace. It reads the file back and verifies it byte-for-byte before finishing.

Run it (Node 22+ runs the TypeScript directly):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/pets-out node main.ts
cat /tmp/pets-out/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output`, as the grader does.

## Files

- `main.ts` — the entry program (the whole entry)
- `BUILD-NOTES.md` — the 10 candidates and why this line won the internal duel
- `LICENSE` — MIT
