# Crypto Swap Index: 300 services, summary

Date: 24 November 2026. File: services-300.csv, exactly 300 distinct services, every row with a source.

## How the total was reached

- Base: 118 rows from the existing verified census in crypto-swap-index/README.md (the 115 census rows across its seven categories, plus CryptoSwap from its ranked table, plus XOSwap and Swaps.xyz, named in that index as wallet-only providers).
- New instant exchangers: 53, mostly Monerica profiles (32, each with the service profile URL confirming domain and XMR support), plus Cryptwerk filtered to actual swappers only, SwapSpace partners, and an instant exchange list.
- Expanded categories: 45 of 69 found (more bridges and cross-chain protocols, DEX aggregators, wallet swap providers, P2P platforms, and 11 additional CEX with XMR markets). The rest of the found pool is kept in fragments/ as a reserve for the next expansion.
- Regional tier 1: 24 selected from 45 found (Indonesia, Turkey, Spanish-language Spain and Latin America, Brazil, Vietnam).
- Regional tier 2: 23 selected from 52 found (Korea, Hong Kong and Taiwan, Poland, Arabic and MENA, Iran, Japan, India).
- CIS appendix: 37 selected from 87 found on BestChange XMR pair pages (20 Russian-tier, 17 Ukrainian-tier). All 87 are in fragments/cis.csv; the appendix in the main file is a selection, not the full BestChange overlap, which runs much deeper.

Total found across all fragments before selection: 424 rows. After cross-fragment dedupe and selection for category and region balance: exactly 300.

## Count by category

| Category | Count |
|---|---|
| Instant exchanger | 112 |
| CEX (full account) | 57 |
| CIS exchanger (appendix) | 37 |
| Bridge / cross-chain | 28 |
| DEX / DEX aggregator | 21 |
| P2P / atomic swap | 14 |
| Wallet swap provider | 11 |
| Wallet built-in swap | 6 |
| P2P platform | 6 |
| Aggregator / routing | 4 |
| Manual exchanger | 4 |
| Total | 300 |

## Honest quality split

- By status: verified_live 8, listed_in_directory 292, unverified 0. This is a directory-sourced census, not a live-verified one. Only 8 rows had the service's own site opened in this combined work (CryptoSwap, the Korean majors that were selected, Bit2Me, Bitnovo, Remitano, Mynt, Bipa and peers). Every other row rests on a named directory, regulator list, or roundup source recorded in its source_url and source_name fields, and should be live-checked before any public ranking claim is made from it.
- By XMR support: yes 155, unverified 85, no 60. XMR yes means a source showed XMR support or an XMR pair or market. Regional full-account exchanges are mostly unverified on XMR, and several are known not to list it; they count as swap services because they offer crypto-to-crypto exchange, not as XMR venues.
- Domains: 185 rows have a domain recorded from a source, 115 do not. BestChange pair pages and several base census rows name the service without showing a domain; the domain field was left blank rather than guessed.
- Custody: instant and CIS exchangers are custodial in flight or manual custodial unless a source said otherwise; bridges, DEX and atomic swaps are on-chain; CEX rows are custodial account models and are marked as such in their category.

## Dedupe rules applied

- Rebrands counted once under the current name, old name in notes (examples in the base census: eigenwallet, RetoSwap, Velora, HTX).
- Linked front ends sharing one operator or fate counted once, aliases in notes (QuickEx and SwapGate group; MIXED, NeverKYC and BitXchange group).
- White-label front ends powered by another listed service were not counted separately (examples excluded: ExchangeNow as a ChangeNOW interface; Bit2Me appears once although found in two streams; CoinSwitch appears once although found as both an Indian exchange and on an instant exchange list; XOSwap and Swaps.xyz appear once although found in both the base census and Cake Wallet documentation).
- Dead, seized, closed and regulator-ordered services do not count toward the 300. They are listed separately in dead-and-excluded.md.
- PSPDex was not used: it is a payment processor directory, not a swap directory. Cryptwerk was filtered to actual swappers only, excluding merchants, payment processors and fiat-only services.

## Known limits

- The CIS appendix is a selection. BestChange lists far more XMR exchangers than the 37 included; including all of them would swamp every other category.
- Fees and times are not in this file. As with the focused XMR-BTC dataset, no fee or time figure was invented; that remains a separate dated live pass.
- Telegram bot swaps found in the expanded categories research were largely held back in the reserve pool rather than the main 300, because their sources were roundups and their risk profile is high. The few P2P and provider rows with risk flags keep those flags in their notes.
- Regional pilot or in-principle services (for example several Vietnamese names) are flagged in their notes and should not be presented as operating exchanges.
