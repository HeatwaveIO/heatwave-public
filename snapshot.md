# Heatwave public snapshot 2026-12-12T06:23:34Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-12T06:23:00+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 5.884% |  | 0 | 2026-12-12T06:21:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-11T17:00Z .. 2026-12-12T06:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-11T17:00Z | LTC | LONG | 1 | 6.871 | 3.458 | unknown (account read failed) | unknown (account read failed) | closed 0.0174R |
| 2026-12-11T17:00Z | TIA | SHORT | 1 | 4.947 | 1.522 | unknown (account read failed) | unknown (account read failed) | closed -1.0536R |
| 2026-12-11T18:00Z | LTC | LONG | 1 | 15.774 | 3.983 | unknown (account read failed) | unknown (account read failed) | closed -1.0299R |
| 2026-12-11T18:00Z | APT | LONG | 2 | 3.329 | 2.085 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-11T18:00Z | XLM | LONG | 3 | 3.248 | 2.36 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-11T19:00Z | LTC | LONG | 1 | 10.29 | 2.337 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-12T03:00Z | AAVE | SHORT | 1 | 5.447 | 1.631 | unknown (account read failed) | unknown (account read failed) | open -0.351R so far |
| 2026-12-12T04:00Z | ENA | LONG | 1 | 3.841 | 5.389 | unknown (account read failed) | unknown (account read failed) | open -0.541R so far |
| 2026-12-12T05:00Z | AVAX | LONG | 1 | 9.987 | 3.184 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-12T06:00Z | AAVE | SHORT | 1 | 6.079 | 1.934 | unknown (account read failed) | unknown (account read failed) | pending |

