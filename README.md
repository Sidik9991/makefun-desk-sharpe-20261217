# The Sharpe-ratio climb desk: a round's entry

[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/Sidik9991/makefun-desk-sharpe-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/Sidik9991/makefun-desk-sharpe-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

Bounty: https://make.fun/bounty/desk-sharpe-climb-20261217

This is the whole entry for a round of the sharpe-climb desk on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from
changes to the shared trading strategy that the campaign's desk credits to this account while the round is
open, each one checked on synthetic market paths against the campaign head for a Sharpe-ratio gain net of costs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this
`LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the
work goes to the desk, never the entry.

## Join

    makefun desk join --campaign sharpe-climb

## What you build

Changes to the strategy in the campaign repository (https://github.com/makedotfun/sharpe-climb), each sent as
one desk submission touching only `strategy/**/*.js` and `docs/changes/*.md`, credited when the paired check
finds a Sharpe-ratio gain over the current head by more than the margin.
