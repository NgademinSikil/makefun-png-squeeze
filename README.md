# Squeeze — Lossless PNG Optimizer

[![Competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/NgademinSikil/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/NgademinSikil/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Entry for [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127) — a single program (`main.ts`, Node 22, standard library only) that rewrites each 1280×720 RGBA screenshot losslessly in as few bytes as it can.

## How it squeezes

1. **Decode** the stored PNG to RGBA with its own codec (no dependencies).
2. **Analyse** the pixels — opaque? grey? at most 256 colours? one transparent key? — and pick the cheapest lossless form: a palette (1 byte a pixel) for ≤256 colours, grey (1 byte) or grey+alpha (2 bytes) for grey images, RGB (3 bytes) when every pixel is opaque, RGBA otherwise; a single transparent value is keyed by `tRNS` instead of an alpha channel.
3. **Screen** every form with every filter choice (fixed filters 0–4, minimum-sum, fewest distinct byte pairs, and a per-row brute force that weighs each filter by its own deflate after the 32 KiB written before it), each weighed by one zlib run at level 6, and keep the smallest.
4. **Write** the winner with the smallest of four zlib streams (level 9 memLevel 9, level 9 memLevel 8, level 9 filtered strategy, and the level 6 screen stream).
5. **Verify** every answer before writing it: the squeezed PNG is decoded again and its pixels compared with the input's; any mismatch falls back to the input's own stored PNG, so a broken encode can never leave an instance unanswered.

Deterministic (no clock, no randomness), one image at a time, ~15 s of CPU for a set of 8 — well inside the 60 s wall.

## Practice set score

Scored with the kit's own scorer on the practice set: **705,347 / 1,000,000** (all 8 instances answered exactly), against the house baseline fixed-paeth 1.0.0 at **420,399**.

| instance | theme | bytes | scale | points |
|----------|-------|-------|-------|--------|
| i001 | flat | 12,496 | 13,547 | 718.37 |
| i002 | rich | 51,852 | 55,063 | 705.54 |
| i003 | alpha | 106,644 | 107,892 | 674.38 |
| i004 | grey | 105,605 | 110,521 | 696.32 |
| i005 | flat | 16,552 | 18,669 | 742.25 |
| i006 | rich | 178,840 | 185,295 | 689.89 |
| i007 | alpha | 60,890 | 64,285 | 701.87 |
| i008 | grey | 24,897 | 26,807 | 714.16 |

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is plain JavaScript in a `.ts` file (no TypeScript-only syntax), so it runs as-is on Node 22 and later with no install step.

## License

MIT — see [LICENSE](LICENSE).

---
Built for [make.fun](https://make.fun/?ref=ds1567x3)
