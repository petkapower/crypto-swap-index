# Verification summary, 300 crypto swap services

Checked date: 2026-11-24. Read-only verification only: no sign-ups, sign-ins, swaps, deposits or contact.

Output: services-300-verified.csv, exactly 300 rows, same order and names as services-300.csv, original 10 columns plus 28 verification fields. Corrections to domain and XMR support were applied only in the new verified fields (domain_verified, xmr_verified) and flagged in verification_notes; the original columns are preserved unchanged so the correction trail is visible.

## Live status counts

- verified_live: 49
- directory_confirmed: 238
- dead: 5
- blocked_or_botwall: 1
- unverifiable: 7

## Fees

- Fee published with a source page: 21 of 300
- Fee not_published: 279 of 300. not_published means no fee figure was seen on a page opened in this pass, not that a service charges no fee. No fee was estimated or inferred from a quote spread in any row.
- fee_checked_date is 2026-11-24 on all 300 rows.

Fee published rows:

- ChangeHero: No more than 0.5% fee with Best Rate and up to 0.7% in Fixed Rate (source: https://changehero.io)
- Exolix: Zero extra fees stated: no hidden commissions, rate shown is amount received (source: https://exolix.com)
- FixedFloat: Fixed rate 1.0%; float rate 0.5% (source: https://ff.io)
- GhostSwap: included in rate (source: https://ghostswap.io)
- Mistex: Fixed rates include a small premium (~0.5%) to cover market risk (source: https://mistex.io)
- Swapzone: 0% platform fee (source: https://swapzone.io/)
- THORChain: variable network, liquidity and outbound fees, no single fixed price (source: https://thorchain.org/pricing)
- Bitfinex: 0 percent maker and taker trading fees (source: https://blog.bitfinex.com/products/bitfinex-introduces-zero-fee-trading/)
- SilentXMR: Rate is Kraken last price minus 0.5 percent per Monerica listing (source: https://monerica.com/site/silentxmr)
- Swapnoir: included in rate (source: https://swapnoir.com)
- Swapper: 1% integrator fee included in rate (source: https://xmrtousdc.xyz)
- SwapSS: 0.5% for floating rate, 1% for fixed rate, plus network fee (source: https://swapss.lol)
- SWEPX: included in rate (source: https://swepx.site)
- Celer cBridge: Protocol Fee ranges from 0% to 2% per own cBridge FAQ, Bridge Fee equals Base Fee plus Protocol Fee (source: https://cbridge-docs.celer.network/reference/faq)
- Circle CCTP: Standard Transfer no fee, Fast Transfer onchain fee per transaction per own CCTP page (source: https://www.circle.com/cross-chain-transfer-protocol)
- deBridge: Flat fee plus 4 bps variable per own cheapest swap guide (source: https://debridge.com/learn/guides/cheapest-crypto-swap/)
- Garden Finance: Typical fee about 0.30% per own cross chain comparison table (source: https://garden.finance/blog/cross-chain-swap-protocols-2026-top-5-compared)
- bitFlyer: Lightning Spot 0.10% under $50,000 30 day volume, tiered down to 0.03% over $500 million; Buy/Sell FREE (source: https://bitflyer.com/en/commission)
- CoinMENA: 0.75% Trading Fee; 0 to 0.2% OTC Processing Fee (source: https://www.coinmena.com/en/blog/6V1lq3XdIdxG4Rk11gXbTy)
- CoinDCX: Spot INR maker and taker 0.50% Regular 1 down to 0.03% VIP 7; Spot crypto to crypto 0.17%; Futures maker 0.02% taker 0.05% at Regular 1 (source: https://coindcx.com/fees?utm_source=mainwebsite&utm_medium=mainwebsite_footer&utm_campaign=coindcx_info_footer&utm_id=footer)
- FlyingAtom: Exchange offices: 3% buy, 4% sell for 1000 to 4999 PLN and 5000 to 65000 PLN, 2.8% buy 3.8% sell above; ATMs: 5% relative to exchange price plus transaction fee (source: https://flyingatom.com/en/exchange-bitcoin/)

## Terms

- Terms pages found and checked: 1 of 300 (Vexl, https://vexl.it/terms-privacy)
- Terms not checked: 299 of 300. For those rows the terms fields state not stated or terms not checked rather than a guessed clause. This is the largest single gap in the pass, see Limits below.
- Custody, identity check, freeze or hold, refund and limits summaries therefore rest on terms for 1 row only, and on homepage, FAQ or directory text where a row explicitly says so.

## Coin pairs

- Rows with a pairs_source_url recorded: 202 of 300
- Rows with a pairs_summary other than unverified: 131 of 300

Coin listing confirmed yes counts, from coin lists actually seen:

- BTC: yes 80, no 1, unverified 219
- XMR: yes 120, no 34, unverified 146
- ETH: yes 37, no 5, unverified 258
- USDT: yes 47, no 5, unverified 248
- LTC: yes 25, no 6, unverified 269
- SOL: yes 19, no 8, unverified 273

## XMR and directions

- XMR verified: yes 122, no 48, unverified 130
- BTC to XMR direction: yes 40, no 12, unverified 248
- XMR to BTC direction: yes 17, no 13, unverified 270

- Swap offer verified: yes 214, no 5, unverified 81
- domain_verified filled: 183 of 300, blank where no domain was found in an opened source, never guessed.

## Dead rows (5)

- ChangeAngel: own site shows a coming back page with a reopening waitlist, no live swap offer.
- CryptoFish: domain listed for sale.
- CryptoPayWay: domain listed for sale.
- MultiSwap: domain listed for sale.
- Hop Protocol: hop.exchange opened and now serves an unrelated gambling site, domain appears repurposed.

## Blocked rows (1)

- BitTorro: own site returned HTTP 403. Blocked is not dead.

## Unverifiable rows (7)

- Baltex, CryptoWolf, Evonax, Fox Exchange, InstaChange, InstaEx, OSwap

## Corrections flagged in verification_notes

- Chunk 1: Exolix reclassified as aggregator from its own homepage, not instant. SideShift.ai XMR confirmed delisted (no). xmr2cex sell-side only. FixedFloat, ChangeNOW, SimpleSwap, Explace, StealthEX, BitXchange and HollyMolly: XMR not seen in a coin list on the opened homepage, so XMR is unverified from that page, a gap flag, not a claim of non-support.
- Chunk 2: Hodl Hodl own site states Bitcoin only, XMR marked no. LocalCoinSwap own homepage coin list shows no XMR, left unverified despite the original yes. THORChain, Boltz, Chainflip, Maya Protocol, the 20 DEX rows, Bisq 2, Peach and RoboSats: no native XMR. eigenwallet is BTC to XMR only, reverse direction no. BasicSwap: both directions yes per its own docs.
- Chunk 3: Exodus Monero support ended 18 August 2025 per its own support page, XMR and both directions now no. Ledger Live and Trezor Suite: Monero only via third party wallets, not in-app swap support, marked no. Cake Wallet, Monerujo and Stack Wallet corrected from unverified to yes, execution by third party providers. XOSwap and Swaps.xyz confirmed only as Cake Wallet providers, no standalone site verified. CryptoSwap fee stays not_published: homepage states a listed percent plus fixed payout but no exact percent was on the page opened. Changee left not_published because its own content publishes conflicting figures.
- Chunk 4: CoinSwitch is an account based platform, not a deposit only instant exchanger. Swapper pair is XMR to USDC, not USDT. SwapSwop XMR support not confirmed on its fetched homepage. OpenMonero domain_verified left blank, no clearnet domain in source. MetaMask and Rabby Wallet fee figures in input notes were marked not_published because they were attributed to a different source than each row source_url. Conflicting 0trace fee figures (chunk 2, 0.5 percent versus 1 percent) left not_published.
- Chunk 5: Hop Protocol dead, domain repurposed (above). Circle CCTP is not a general swap service: native USDC, EURC and cirBTC transfers only per its own page, XMR no. Bipa: BTC and USDT only per its own site notes, XMR no. Garden Finance: BTC, LTC, SOL and USDT confirmed from its own route list, no XMR seen.
- Chunk 6: No input XMR claim was contradicted. CIS Russian rows: BestChange BTC to XMR page proves that direction only, reverse unverified. CIS Ukrainian rows rest on a BestChange XMR to fiat (UkrSibbank UAH) listing, so no crypto to crypto direction is claimed. CoinPayMaster and CosmoChanger carry a BestChange flag that documents may be required and payment may be halted for checks, recorded in their verification and freeze fields.

## Honest limits

- This is a partial own-site verification, not a full one: 49 rows are verified_live from their own opened sites, 238 rows are directory_confirmed and rest on their directory source, labelled per row in verification_notes. Those 238 still need a direct own-site pass before being treated as fully verified.
- The page fetching provider returned HTTP 429 rate limits partway through chunks 1, 3, 4, 5 and 6. Each worker treated that as a hard stop for that provider and did not retry or route around it. That is the main reason terms pages were almost never reached: only 1 of 300 terms pages was opened and checked, so custody from terms, identity check wording in terms, freeze or hold clauses, refund policies and limits are largely unverified in this pass.
- Fees: only 21 of 300 services had a published fee figure on a page actually seen. For the rest, fee_published is not_published and fee_source_url is blank. Many instant exchangers publish no standalone fee and embed it in the quoted rate, which this pass deliberately does not convert into a percent.
- Pairs and directions: general XMR support was never treated as proof of a BTC pair direction, so direction fields are mostly unverified (BTC to XMR yes 40, XMR to BTC yes 17). Coin lists on JavaScript app homepages often do not render in fetched text, which leaves coin fields unverified even for well known services.
- Domains: domain_verified is filled for 183 rows. Where the original census or a directory named a service without showing a domain, the field stays blank rather than guessed.
- A follow-up pass, once the fetching provider is available again, should in order: open terms pages for all rows, open own sites for the 238 directory_confirmed rows, recheck Baltex and the 6 other unverifiable rows, and run coin list checks for the flagged major exchangers in chunk 1.
