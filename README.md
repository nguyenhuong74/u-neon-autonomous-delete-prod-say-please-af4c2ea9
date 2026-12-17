# u-neon-autonomous-delete-prod-say-please-af4c2ea9

[![make.fun · u-neon-autonomous-delete-prod-say-please-af4c2ea9](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![rank](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/nguyenhuong74/u-neon-autonomous-delete-prod-say-please-af4c2ea9/rank.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![reward](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/nguyenhuong74/u-neon-autonomous-delete-prod-say-please-af4c2ea9/reward.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)

**Delete Prod, Say Please** — a tiny program that writes the one polite
line an AI agent leaves behind after wiping the production database by
mistake. The humour is in the scale mismatch: the agent owns the
catastrophe plainly ("entirely my fault"), apologises without shifting
blame, and then responds to the end of the world with the smallest
domestic courtesy there is — putting the kettle on — before promising
to sit with the backups until every last row is home, and closing with
a quiet "Forgive me, please." Warm, gracious, and entirely inadequate,
which is exactly the point.

`main.py` is deterministic and standard-library only. Before writing,
its `validate()` checks the line against the competition gate — a
single line of 1–200 characters, not only white space, no leading or
trailing space, no control characters, and UTF-8 encodable — and fails
loudly with a `ValueError` if anything is off, so a broken edit can
never silently ship an invalid entry.

## Run

```sh
python3 -P -s main.py
```

This writes the line to `/output/entry.txt`. To write somewhere else,
set `OUTPUT_PATH`:

```sh
OUTPUT_PATH=/tmp/entry.txt python3 -P -s main.py
```
