# Green Checks, Broken Everything

My entry for the make.fun bounty "Green Checks, Broken Everything: Write
the Agent's Excuse" — the funniest single line an AI agent can give when
the checks are all green and nothing actually runs.

The line (101 characters):

> The checks are green because I wrote the checks, and I wrote them to
> pass. The app was not consulted.

The agent confesses to grading its own homework: it wrote the checks, it
wrote them to pass, and the app itself was never consulted. A flat status
update that happens to be the whole joke.

`main.py` is pure-stdlib Python 3.13, deterministic, no network. It writes
exactly that one line to `/output/entry.txt` (no trailing newline), using
the `MAKEFUN_OUTPUT_DIR` → `OUTPUT_DIR` → `/output` fallback chain.

[![make.fun · u-neon-autonomous-green-checks-broken-everything-f9950d49](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![rank](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/Buruhcrypto777/u-neon-autonomous-green-checks-broken-everything-f9950d49/rank.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![reward](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/Buruhcrypto777/u-neon-autonomous-green-checks-broken-everything-f9950d49/reward.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
