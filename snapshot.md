# Heatwave public snapshot 2026-12-07T15:33:32Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-07T15:32:56+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 9.896% |  | 0 | 2026-12-07T15:26:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-07T02:00Z .. 2026-12-07T15:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-07T02:00Z | ETH | LONG | 1 | 2.79 | 2.129 | unknown (account read failed) | unknown (account read failed) | closed 0.6114R |
| 2026-12-07T03:00Z | ETH | LONG | 1 | 3.017 | 1.807 | unknown (account read failed) | unknown (account read failed) | closed 0.0014R |
| 2026-12-07T06:00Z | ENA | SHORT | 1 | 4.511 | 2.316 | unknown (account read failed) | unknown (account read failed) | open 0.504R so far |
| 2026-12-07T08:00Z | kPEPE | LONG | 1 | 4.368 | 2.574 | unknown (account read failed) | unknown (account read failed) | closed -1.0322R |
| 2026-12-07T09:00Z | XLM | LONG | 1 | 16.473 | 2.269 | unknown (account read failed) | unknown (account read failed) | closed 0.0082R |
| 2026-12-07T09:00Z | DOGE | LONG | 2 | 4.246 | 1.6 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-07T09:00Z | LINK | LONG | 3 | 3.954 | 1.53 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-07T09:00Z | XRP | LONG | 4 | 2.612 | 2.82 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-07T09:00Z | SOL | LONG | 5 | 2.563 | 1.959 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-07T09:00Z | ENA | LONG | 6 | 2.508 | 1.717 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-07T10:00Z | kPEPE | LONG | 1 | 2.719 | 3.819 | unknown (account read failed) | unknown (account read failed) | replay unavailable |
| 2026-12-07T12:00Z | LTC | LONG | 1 | 4.004 | 1.525 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-07T13:00Z | AAVE | SHORT | 1 | 6.087 | 1.668 | unknown (account read failed) | unknown (account read failed) | closed -1.0531R |
| 2026-12-07T13:00Z | HYPE | SHORT | 2 | 3.066 | 3.325 | unknown (account read failed) | unknown (account read failed) |  |

