# Heatwave public snapshot 2026-12-16T05:53:32Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-16T05:52:59+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 13.514% |  | 0 | 2026-12-16T05:51:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-15T16:00Z .. 2026-12-16T05:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-15T19:00Z | HYPE | LONG | 1 | 3.232 | 3.721 | unknown (account read failed) | unknown (account read failed) | closed -1.0307R |
| 2026-12-16T01:00Z | TIA | LONG | 1 | 2.597 | 2.902 | unknown (account read failed) | unknown (account read failed) | open 0.103R so far |
| 2026-12-16T01:00Z | ENA | SHORT | 1 | 11.19 | 2.146 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-16T02:00Z | LTC | LONG | 1 | 4.861 | 2.181 | unknown (account read failed) | unknown (account read failed) | open 1.046R so far |
| 2026-12-16T03:00Z | LTC | LONG | 1 | 4.624 | 4.126 | unknown (account read failed) | unknown (account read failed) | open -0.038R so far |
| 2026-12-16T03:00Z | OP | LONG | 2 | 4.114 | 2.697 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-16T04:00Z | LTC | LONG | 1 | 2.702 | 1.855 | unknown (account read failed) | unknown (account read failed) | open 0.433R so far |
| 2026-12-16T05:00Z | LTC | LONG | 1 | 22.117 | 2.406 | unknown (account read failed) | unknown (account read failed) | pending |

