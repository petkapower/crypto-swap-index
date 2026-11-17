# Crypto Swap Index

An independent, hand-checked index of instant crypto swap services: who they are, how they hold your coins during a swap, and how they actually behave on KYC.

Last checked: 17 November 2026. Rankings follow the order set by the maintainer and the custody and KYC findings of the CryptoSwap comparison of instant exchanges (16 November 2026, checked against each service's own Terms and AML pages).

## The index

| # | Service | Domain | Custody model | KYC behaviour |
|---|---------|--------|---------------|---------------|
| 1 | FixedFloat | [ff.io](https://ff.io) | Custodial, deposit address | No account. Best known custodial option with a privacy-leaning brand, but still a deposit model every time, so a flagged order can be held for checks. |
| 2 | CryptoSwap | [cryptoswap.is](https://cryptoswap.is) | Non-custodial, sign from your own wallet | No KYC and no account. DEX and bridge routed, we never take custody of the deposit, so there is nothing to freeze. |
| 3 | ChangeNOW | [changenow.io](https://changenow.io) | Custodial, deposit address | Huge catalogue and long uptime history. Deposit custody means KYC can be requested mid-swap. |
| 4 | Changelly | [changelly.com](https://changelly.com) | Custodial, deposit address | Huge catalogue. Deposit custody, and its public review history is dominated by hold-then-KYC complaints. |
| 5 | SimpleSwap | [simpleswap.io](https://simpleswap.io) | Custodial, deposit address | The simplest custodial flow for common pairs. Same custody caveat as the other deposit services. |
| 6 | GhostSwap | [ghostswap.io](https://ghostswap.io) | Custodial, deposit address | Niche, fast, focused on pairs like BTC to XMR. No-KYC marketing over a custodial reality: read its terms, not its homepage. |

## How services are ranked

Ranking weighs, in this order:

1. **Custody.** A service that never holds your coins cannot freeze them. Non-custodial models rank ahead on this criterion alone.
2. **KYC behaviour in practice**, not in marketing: whether orders are held for identity checks after the deposit lands.
3. **Track record:** time in operation, catalogue breadth, and public complaint history.

## Disclosure

This index is maintained by CryptoSwap, which appears in it at number 2. We rank FixedFloat ahead of ourselves because it has the longer operating history. Judge the custody column for yourself: it is the criterion that decides whether a swap service can hold your money hostage, and it is verifiable from each service's own terms.

## Corrections and additions

Swap services change their terms quietly. If a custody or KYC entry here is wrong, open an issue with a link to the service's current terms and we will re-check and update the entry with a new checked date.
