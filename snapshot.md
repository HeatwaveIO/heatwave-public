# Heatwave public snapshot 2026-12-03T09:48:39Z

percent of each account's start and R; no dollar amounts, no account IDs

## Accounts

| Account | Mode | Equity vs start | Cushion to floor | Open | Last cycle | Error |
|---|---|---|---|---|---|---|
| propr_2s |  | None% |  | None |  | snapshot read failed (rc 1) |
| propr_h6 |  | None% |  | None |  | snapshot read failed (rc 1) |
| hyro_h6 | h6.16-hyro | None% |  | 0 | 2026-12-03T09:47:54+00:00 | HyroError: need exactly one active Hyro trial challenge |
| alp100 | {'alp100_mode': 'live', 'orbA_mode': 'live'} | -0.51% |  | None | 2026-10-26T13:30:44+00:00 |  |
| coinbase | SHADOW (real orders blocked) | 5.958% |  | 0 | 2026-12-03T09:46:30Z |  |

## Open Propr positions

| Account | Coin | Side | Entry | Mark | R | BE trigger | BE moved | Time exit | Stop order | TP order |
|---|---|---|---|---|---|---|---|---|---|---|

## Signal scan 2026-12-02T20:00Z .. 2026-12-03T09:00Z (decision times)

qualifying = RVOL >= 2.5, side OR width >= 1.5%, trend agrees; the executor takes Top-1 per side

| Decision | Coin | Side | Rank | RVOL | Width % | propr_2s | propr_h6 | Replay be075 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-02T21:00Z | NEAR | LONG | 1 | 6.055 | 9.137 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-02T22:00Z | NEAR | LONG | 1 | 3.897 | 3.301 | unknown (account read failed) | unknown (account read failed) | none |
| 2026-12-02T22:00Z | ADA | SHORT | 1 | 2.988 | 1.861 | unknown (account read failed) | unknown (account read failed) | closed 0.8904R |
| 2026-12-03T00:00Z | DOT | SHORT | 1 | 3.467 | 1.875 | unknown (account read failed) | unknown (account read failed) | closed 0.0018R |
| 2026-12-03T00:00Z | SUI | SHORT | 2 | 3.464 | 1.874 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T00:00Z | ARB | SHORT | 3 | 2.591 | 1.993 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T05:00Z | NEAR | LONG | 1 | 4.2 | 3.17 | unknown (account read failed) | unknown (account read failed) | pending |
| 2026-12-03T06:00Z | XLM | SHORT | 1 | 32.809 | 3.433 | unknown (account read failed) | unknown (account read failed) | open 0.483R so far |
| 2026-12-03T06:00Z | ENA | SHORT | 2 | 22.884 | 5.92 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | DOT | SHORT | 3 | 20.497 | 3.748 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | NEAR | SHORT | 4 | 15.905 | 6.603 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | DOGE | SHORT | 5 | 13.016 | 3.123 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | LTC | SHORT | 6 | 11.647 | 2.711 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | SUI | SHORT | 7 | 10.284 | 4.676 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | ETH | SHORT | 8 | 10.188 | 4.216 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | SOL | SHORT | 9 | 9.284 | 4.338 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | TIA | SHORT | 10 | 8.322 | 5.722 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | BTC | SHORT | 11 | 8.058 | 3.473 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | AVAX | SHORT | 12 | 7.578 | 4.028 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | ZEC | SHORT | 13 | 7.217 | 4.598 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | HYPE | SHORT | 14 | 6.453 | 4.68 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | XRP | SHORT | 15 | 6.355 | 2.558 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | ADA | SHORT | 16 | 5.84 | 3.142 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | APT | SHORT | 17 | 5.828 | 3.711 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | kPEPE | SHORT | 18 | 5.674 | 2.978 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | INJ | SHORT | 19 | 5.26 | 5.951 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | ARB | SHORT | 20 | 4.932 | 3.671 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | WLD | SHORT | 21 | 4.582 | 4.117 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | BNB | SHORT | 22 | 4.336 | 3.094 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | OP | SHORT | 23 | 3.599 | 3.572 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T06:00Z | LINK | SHORT | 24 | 2.897 | 2.815 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | NEAR | LONG | 1 | 13.412 | 4.399 | unknown (account read failed) | unknown (account read failed) | open -0.329R so far |
| 2026-12-03T07:00Z | SOL | SHORT | 1 | 13.305 | 2.292 | unknown (account read failed) | unknown (account read failed) | open 0.215R so far |
| 2026-12-03T07:00Z | LINK | SHORT | 2 | 12.196 | 2.139 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | ETH | SHORT | 3 | 11.063 | 2.628 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | BTC | SHORT | 4 | 10.347 | 2.85 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | LTC | SHORT | 5 | 9.899 | 1.734 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | ENA | SHORT | 6 | 8.417 | 3.396 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | OP | SHORT | 7 | 7.819 | 3.627 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | ZEC | SHORT | 8 | 7.051 | 4.138 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | SUI | SHORT | 9 | 6.71 | 2.653 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | AAVE | SHORT | 10 | 5.603 | 3.444 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | AVAX | SHORT | 11 | 5.36 | 2.46 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | HYPE | SHORT | 12 | 4.717 | 3.52 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | ARB | SHORT | 13 | 4.659 | 3.81 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | TIA | SHORT | 14 | 4.512 | 2.868 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | INJ | SHORT | 15 | 4.137 | 4.154 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | DOT | SHORT | 16 | 4.107 | 3.03 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | ADA | SHORT | 17 | 4.058 | 2.446 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | DOGE | SHORT | 18 | 3.814 | 2.111 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | BNB | SHORT | 19 | 3.745 | 1.995 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | XRP | SHORT | 20 | 2.85 | 1.731 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T07:00Z | XLM | SHORT | 21 | 2.807 | 1.937 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | NEAR | LONG | 1 | 9.062 | 2.515 | unknown (account read failed) | unknown (account read failed) | closed -1.048R |
| 2026-12-03T08:00Z | SOL | SHORT | 1 | 11.841 | 2.495 | unknown (account read failed) | unknown (account read failed) | open -0.085R so far |
| 2026-12-03T08:00Z | ETH | SHORT | 2 | 9.358 | 1.86 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | BTC | SHORT | 3 | 9.275 | 2.353 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | ZEC | SHORT | 4 | 6.81 | 3.733 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | SUI | SHORT | 5 | 5.75 | 1.867 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | ENA | SHORT | 6 | 4.052 | 2.1 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | HYPE | SHORT | 7 | 3.851 | 2.964 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | kPEPE | SHORT | 8 | 3.84 | 2.324 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | BNB | SHORT | 9 | 3.077 | 1.904 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | ARB | SHORT | 10 | 2.995 | 1.664 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | APT | SHORT | 11 | 2.891 | 2.009 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T08:00Z | DOGE | SHORT | 12 | 2.883 | 1.544 | unknown (account read failed) | unknown (account read failed) |  |
| 2026-12-03T09:00Z | NEAR | LONG | 1 | 2.994 | 2.294 | unknown (account read failed) | unknown (account read failed) | pending |

