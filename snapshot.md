# Heatwave public snapshot 2026-12-13T10:08:31Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-13T10:07:57+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 5.416% |  | 0 | 2026-12-13T09:56:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-12T21:00Z .. 2026-12-13T10:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-12T22:00Z | AAVE | LONG | 1 | 6.608 | 3.115 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-13T04:00Z | TIA | SHORT | 1 | 13.895 | 2.571 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-13T05:00Z | LTC | LONG | 1 | 2.55 | 1.577 | unknown (account read failed) | unknown (account read failed) | open 0.025R so far |
| 2026-12-13T06:00Z | AAVE | LONG | 1 | 4.81 | 4.7 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-13T06:00Z | WLD | LONG | 2 | 3.209 | 1.804 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-13T07:00Z | OP | LONG | 1 | 4.926 | 1.845 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-13T09:00Z | LTC | LONG | 1 | 2.652 | 1.56 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-13T10:00Z | XLM | LONG | 1 | 2.555 | 1.59 | unknown (account read failed) | unknown (account read failed) | pending |

