# Heatwave public snapshot 2026-12-09T14:13:40Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-09T14:12:57+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 8.822% |  | 0 | 2026-12-09T13:56:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-09T01:00Z .. 2026-12-09T14:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-09T01:00Z | ENA | LONG | 1 | 3.168 | 2.663 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-09T02:00Z | ENA | LONG | 1 | 10.633 | 4.233 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-09T03:00Z | ENA | LONG | 1 | 3.069 | 2.073 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-09T03:00Z | LINK | SHORT | 1 | 3.949 | 1.804 | unknown (account read failed) | unknown (account read failed) | closed -1.0443R |
| 2026-12-09T08:00Z | ENA | LONG | 1 | 9.358 | 3.391 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T08:00Z | ETH | LONG | 2 | 3.4 | 1.98 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-09T08:00Z | DOGE | LONG | 3 | 3.243 | 2.046 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-09T08:00Z | BNB | LONG | 4 | 2.63 | 1.629 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-09T09:00Z | ENA | LONG | 1 | 8.306 | 1.657 | unknown (account read failed) | unknown (account read failed) | closed -1.0582R |
| 2026-12-09T09:00Z | NEAR | SHORT | 1 | 5.589 | 3.079 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T12:00Z | ENA | LONG | 1 | 2.8 | 1.539 | unknown (account read failed) | unknown (account read failed) | open 0.669R so far |
| 2026-12-09T13:00Z | ENA | LONG | 1 | 3.199 | 3.8 | unknown (account read failed) | unknown (account read failed) | open -0.248R so far |
| 2026-12-09T13:00Z | OP | SHORT | 1 | 3.604 | 1.787 | unknown (account read failed) | unknown (account read failed) | pending |

