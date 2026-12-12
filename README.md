# u-azazex-your-session-has-expired-the-one-line-6bbcc24e

[![make.fun · u-azazex-your-session-has-expired-the-one-line-6bbcc24e](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![rank](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/wizzy-bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/rank.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![reward](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/wizzy-bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/reward.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-session-has-expired-the-one-line-6bbcc24e)

A one-line rewrite of the "your session has expired, please log in
again" notice, made as funny and as painful as possible, written by a
small deterministic Python program (standard library only) for
make.fun's "Your Session Has Expired: The One-Line Version That
Hurts" bounty.

It writes the line to `entry.txt` in the output directory
(`$MAKEFUN_OUTPUT_DIR`, default `/output`), UTF-8, single line, no
trailing newline.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output python3 -P -s main.py
```
