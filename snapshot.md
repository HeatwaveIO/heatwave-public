# Heatwave public snapshot 2026-12-07T08:53:37Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-07T08:52:56+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 8.336% |  | 0 | 2026-12-07T08:51:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-06T19:00Z .. 2026-12-07T08:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-07T02:00Z | ETH | LONG | 1 | 2.79 | 2.129 | unknown (account read failed) | unknown (account read failed) | open 1.267R so far |
| 2026-12-07T03:00Z | ETH | LONG | 1 | 3.017 | 1.807 | unknown (account read failed) | unknown (account read failed) | open 1.347R so far |
| 2026-12-07T06:00Z | ENA | SHORT | 1 | 4.511 | 2.316 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-07T08:00Z | kPEPE | LONG | 1 | 4.368 | 2.574 | unknown (account read failed) | unknown (account read failed) | open -0.02R so far |

