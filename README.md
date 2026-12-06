# Late for Work — One Line Only

[![Bounty](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![Rank](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/h05meigames/late-for-work-02/rank.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![Reward](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/h05meigames/late-for-work-02/reward.svg)](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)

Entry for the make.fun bounty
[One Line Only: The Late-for-Work Excuse Contest](https://make.fun/bounty/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40).

## The line (115 characters, one line, UTF-8)

> Sorry I'm late — my calendar pushed the meeting to yesterday, and I spent the morning apologising to an empty room.

`main.ts` (Node 22, stdlib only) writes that single line to `/output/entry.txt`
(or `$MAKEFUN_OUTPUT_DIR/entry.txt`). Deterministic: the same bytes on every
run. It self-checks the gate before writing: 1–120 characters, exactly one
line, no URL, not whitespace-only.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## Referral

https://make.fun/r/0ene8b3q
