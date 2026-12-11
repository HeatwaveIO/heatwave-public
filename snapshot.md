# Heatwave public snapshot 2026-12-11T09:53:40Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-11T09:52:56+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 6.988% |  | 0 | 2026-12-11T09:51:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-10T20:00Z .. 2026-12-11T09:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-10T22:00Z | ENA | SHORT | 1 | 8.319 | 1.636 | unknown (account read failed) | unknown (account read failed) | closed 1.4309R |
| 2026-12-10T23:00Z | ENA | SHORT | 1 | 10.699 | 3.78 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-11T00:00Z | AAVE | SHORT | 1 | 3.694 | 1.598 | unknown (account read failed) | unknown (account read failed) | open 0.313R so far |
| 2026-12-11T04:00Z | LINK | SHORT | 1 | 3.601 | 1.504 | unknown (account read failed) | unknown (account read failed) | open -0.355R so far |
| 2026-12-11T05:00Z | XLM | LONG | 1 | 4.282 | 3.675 | unknown (account read failed) | unknown (account read failed) | open -0.725R so far |
| 2026-12-11T06:00Z | AAVE | SHORT | 1 | 16.966 | 1.853 | unknown (account read failed) | unknown (account read failed) | open -0.726R so far |
| 2026-12-11T07:00Z | XLM | LONG | 1 | 17.639 | 2.85 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-11T07:00Z | TIA | SHORT | 1 | 15.862 | 3.328 | unknown (account read failed) | unknown (account read failed) | open -0.561R so far |
| 2026-12-11T08:00Z | ZEC | SHORT | 1 | 3.541 | 3.768 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-11T09:00Z | ENA | SHORT | 1 | 6.009 | 2.301 | unknown (account read failed) | unknown (account read failed) | pending |

