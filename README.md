# Crypto Swap Index

300 distinct crypto swap services, in one open index. Built for anyone comparing instant crypto swap services and BTC to XMR routes, and tired of listicles that are paid placements or years out of date.

Maintained by CryptoSwap. CryptoSwap appears in this index as one service among those listed. We are not an official Monero or Bitcoin exchange, and we are not affiliated with the Monero Project, Bitcoin Core, or any listed service.

## What is in this repo

- `services-300.csv`: exactly 300 distinct services, every row with a source. Columns: name, domain, category, region/language, custody, XMR support, source_url, source_name, status, notes.
- `SUMMARY.md`: how the total was reached, counts by category, dedupe rules, known limits.
- `verified/services-300-verified.csv`: verification pass 1, 24 Nov 2026, with live status, fees, coin pairs and terms fields per row.
- `verified/VERIFICATION-SUMMARY.md`: verification results and honest limits.
- `dead-and-excluded.md`: dead, seized and at-risk services found, none counted in the 300.

## Honest status, 24 Nov 2026

This is a directory-sourced census, not a fully live-verified ranking.

- Live status in pass 1: verified live 49, directory confirmed 238, dead 5, blocked 1, unverifiable 7.
- XMR verified: yes 122, no 48, unverified 130. BTC to XMR direction confirmed for 40, XMR to BTC for 17.
- Fees: published with a source for 21 of 300, not published for the rest. No fee was estimated.
- Terms: found and checked for 1 of 300 in pass 1, because the page fetching provider rate-limited partway through. A follow-up pass is planned.

Do not present this list as a ranking. Use the status and evidence columns per row, and check a service live before using it.

## How the 300 was reached

Base 118 from the earlier 115-service census, plus 53 new instant exchangers, 45 expanded categories (bridges, DEX aggregators, wallet providers, P2P, more CEX), 47 regional services, and 37 CIS appendix exchangers from BestChange XMR pair pages. The research pool found was 424, deduped to 300.

Rebrands count once, linked front ends sharing one operator count once, white-label front ends are not counted separately, and dead or seized services do not count.

## Corrections and additions

Swap services change their terms quietly. If an entry here is wrong, open an issue with a link to the service's current terms or own site and we will re-check and update the entry with a new checked date.
