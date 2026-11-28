# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Francis-G-Liu/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Francis-G-Liu/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer for 1280×720 RGBA screenshots. One program,
`main.ts` (Node 22, standard library only), reads a set of 8 instances
from `/input/<id>/image.png` and writes the smallest lossless PNG it can
for each to `/output/<id>/image.png`, in about 14 seconds for the whole set
— well inside the 60-second wall budget, on 1 CPU and 512 MB.

- **Own PNG decoder** — reads every filter and every accepted colour type,
  and verifies every pixel channel (including the colour of fully
  transparent pixels) before it writes anything.
- **Colour-type reduction** — opaque images drop alpha; ≤256 colours become
  a palette (by count and by luminance); grey and grey+alpha forms are
  tried too, plus a tRNS key when exactly one colour is fully transparent.
- **Filter search** — for each candidate form it tries fixed filters
  (None, Sub, Up, Average, Paeth), a per-row minimum-sum choice, a
  paired-row choice, and a full brute-force per-row choice (each filtered
  row compressed against the previous 32 KiB to pick the winner), then
  screens every candidate at zlib level 6.
- **Final deflate** — the winning form is deflated at zlib level 9,
  trying memory levels 8 and 9 with the default and filtered strategies,
  and the smallest stream wins. Fully deterministic: no clock, no
  randomness, no environment-dependent choices, so two runs produce
  byte-identical outputs.

Practice-set score (kit scorer): **705,452** — all 8 instances answered
exactly (i001 718,370; i002 705,539; i003 674,378; i004 696,318;
i005 742,251; i006 690,732; i007 701,871; i008 714,158), against the house
baseline fixed-paeth 1.0.0 at about 420,000.

## Run it

```sh
MAKEFUN_INPUT_DIR=path/to/input MAKEFUN_OUTPUT_DIR=path/to/output node main.ts
```

The harness runs it as `node /bot/main.ts` with `/input` and `/output`
mounted; the two environment variables above only stand in for those
mounts when run locally.

---

<sub>Entered on [make.fun](https://make.fun/?ref=weyfgvzj&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
