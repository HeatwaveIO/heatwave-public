# Heatwave public snapshot 2026-12-09T08:08:31Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-09T08:07:57+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 9.524% |  | 0 | 2026-12-09T07:56:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-08T19:00Z .. 2026-12-09T08:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-08T19:00Z | ENA | LONG | 1 | 14.114 | 7.863 | unknown (account read failed) | unknown (account read failed) | closed 0.0394R |
| 2026-12-08T19:00Z | AAVE | LONG | 2 | 4.276 | 2.546 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-08T19:00Z | TIA | SHORT | 1 | 4.921 | 3.642 | unknown (account read failed) | unknown (account read failed) | closed 0.4478R |
| 2026-12-08T20:00Z | ENA | LONG | 1 | 27.538 | 7.469 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-08T21:00Z | ENA | LONG | 1 | 10.545 | 2.621 | unknown (account read failed) | unknown (account read failed) | closed -1.0305R |
| 2026-12-08T22:00Z | ENA | LONG | 1 | 6.369 | 2.273 | unknown (account read failed) | unknown (account read failed) | closed -1.0352R |
| 2026-12-08T23:00Z | ENA | LONG | 1 | 4.076 | 2.614 | unknown (account read failed) | unknown (account read failed) | closed -1.0394R |
| 2026-12-09T01:00Z | ENA | LONG | 1 | 3.168 | 2.663 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-09T02:00Z | ENA | LONG | 1 | 10.633 | 4.233 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T03:00Z | ENA | LONG | 1 | 3.069 | 2.073 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T03:00Z | LINK | SHORT | 1 | 3.949 | 1.804 | unknown (account read failed) | unknown (account read failed) | closed -1.0443R |
| 2026-12-09T08:00Z | ENA | LONG | 1 | 9.358 | 3.391 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-09T08:00Z | ETH | LONG | 2 | 3.4 | 1.98 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-09T08:00Z | DOGE | LONG | 3 | 3.243 | 2.046 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-09T08:00Z | BNB | LONG | 4 | 2.63 | 1.629 | unknown (account read failed) | unknown (account read failed) |  |

