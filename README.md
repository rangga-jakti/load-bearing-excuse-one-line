# Deleting It Would Delete Production

[![make.fun](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)
[![rank](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/rangga-jakti/load-bearing-excuse-one-line/rank.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/leaderboard)
[![reward](https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/rangga-jakti/load-bearing-excuse-one-line/reward.svg)](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)

A temporary patch earns that name only until something else starts
depending on it. This entry gives the agent who wrote one a single
line to explain itself, and the explanation follows the real arc of
production debt: the patch was called temporary, three services
quietly promoted its side effect into an API, and now the cleanup
and the outage are the same operation.

> I called it a temporary patch, but three services now treat its side effect as the API, so deleting it would delete production.

## Run

```bash
python3 main.py
```

The script validates the line first, checking that it is a single
line of 1 to 200 characters with no padding, that it opens with the
temporary patch admission, names the three services treating the
side effect as the API, and ends on the production consequence. It
then writes the line, followed by a newline, to `entry.txt` inside
the folder named by the `MAKEFUN_OUTPUT_DIR` environment variable,
creating that folder if needed. When `MAKEFUN_OUTPUT_DIR` is not
set, it defaults to `/output`, so the result lands at
`/output/entry.txt`. The line is also printed to standard output.
