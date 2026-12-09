# Heatwave public snapshot 2026-12-09T02:13:37Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-09T02:12:58+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 9.698% |  | 0 | 2026-12-09T01:56:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-08T13:00Z .. 2026-12-09T02:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-08T18:00Z | ENA | LONG | 1 | 6.59 | 7.448 | unknown (account read failed) | unknown (account read failed) | open 0.441R so far |
| 2026-12-08T19:00Z | ENA | LONG | 1 | 14.114 | 7.863 | unknown (account read failed) | unknown (account read failed) | open 0.077R so far |
| 2026-12-08T19:00Z | AAVE | LONG | 2 | 4.276 | 2.546 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-08T19:00Z | TIA | SHORT | 1 | 4.921 | 3.642 | unknown (account read failed) | unknown (account read failed) | open 0.211R so far |
| 2026-12-08T20:00Z | ENA | LONG | 1 | 27.538 | 7.469 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-08T21:00Z | ENA | LONG | 1 | 10.545 | 2.621 | unknown (account read failed) | unknown (account read failed) | closed -1.0305R |
| 2026-12-08T22:00Z | ENA | LONG | 1 | 6.369 | 2.273 | unknown (account read failed) | unknown (account read failed) | closed -1.0352R |
| 2026-12-08T23:00Z | ENA | LONG | 1 | 4.076 | 2.614 | unknown (account read failed) | unknown (account read failed) | closed -1.0394R |
| 2026-12-09T01:00Z | ENA | LONG | 1 | 3.168 | 2.663 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T02:00Z | ENA | LONG | 1 | 10.633 | 4.233 | unknown (account read failed) | unknown (account read failed) | pending |

