# CryptoSwap GitHub SEO roadmap

Date: 2 December 2026. Owner: petkapower. Status: roadmap only, nothing in this document is published yet beyond what is stated as live below.

## Where we stand, verified

- Live repos under petkapower: `crypto-swap-index` (old 6-service README live, expanded 115 and 300 versions ready locally, not yet pushed), the `petkapower` profile repo, and `ashkey-monero-encrypted-vault-dead-mans-switch` (forked 28 Nov 2026, description and 14 topics set, no code changed, SEO files not yet pushed).
- Local packages ready: `workspace/cryptoswap-dev/xmr-btc-swap-compare/` (README, METHODOLOGY, `data/services.csv` with 32 rows, generator, sharing drafts), `workspace/cryptoswap-dev/crypto-swap-index-300/` (300 services, verification pass 1: 49 verified live, 238 directory confirmed, fees published 21/300, terms checked 1/300), publish staging in `workspace/cryptoswap-dev/publish-crypto-swap-index/`, and the Ashkey plan in `workspace/cryptoswap-dev/ashkey-fork-seo-plan.md`.
- API state: GitHub API connected as petkapower, read access to `crypto-swap-index` and the Ashkey fork verified, but creating or forking repos via the API fails with 403 because the App installation covers selected repos only. New repos must be created in the GitHub UI, or the installation changed to All repositories.
- Research basis, 26 Nov 2026: the README is the product and sub-pages are satellites. GitHub repo search by default searches name, description and topics. Linking is the main technical lever: Google can index rendered blob views, not folder listings, and raw files do not rank. The main risk is Google scaled content and doorway policy for templated pages, and silent non-indexing is the usual outcome when that line is crossed.

## 1. Goal and non-goals

Goal: earn trust and referral traffic to CryptoSwap from genuinely useful, open-source comparison work. A developer or Monero user who finds our index, checks a figure, and can reproduce it is the win. Search visibility follows from that, it does not lead it.

Non-goals:

- No keyword stuffing in repo names, descriptions, topics or READMEs.
- No fake, bought or incentivised stars. We never buy or incentivise stars.
- No templated page farms. A page that would read the same if the service name were swapped does not ship.
- No ranking claim built on directory data alone. If a fee, time, direction or terms clause is not verified, we say so on the page.
- No implication that we are an official Monero, Bitcoin or Internet Computer project, and no official-exchange framing.
- No daily publishing. Daily publishing has no supporting evidence. We publish in thematic batches and promote once per batch.

## 2. Repo architecture

| Repo | Role | Owns | Links out |
|---|---|---|---|
| `petkapower/crypto-swap-index` | Broad index | The 300-service census, verification status per row, dead and excluded list | To `xmr-btc-swap-compare` for the XMR-BTC detail, to cryptoswap.is with UTMs |
| `petkapower/xmr-btc-swap-compare` | Canonical XMR-BTC tool | Pair comparison, methodology, fee and time basis, custody and route detail for BTC to XMR and XMR to BTC | To `crypto-swap-index` for the full census, to cryptoswap.is pair pages with UTMs |
| `petkapower/btc-xmr-swap-index` | Pointer only | No dataset of its own. One README for BTC-first searchers that points to the canonical tool | To `xmr-btc-swap-compare` only |
| `petkapower/ashkey-monero-encrypted-vault-dead-mans-switch` | Separate niche fork | Encrypted vault and dead man's switch docs, FAQ, trust model, reproducible build | To upstream `icpbuilder01/ashkey` only. No CryptoSwap link, no swap widget |
| `petkapower/petkapower` | Profile | Who we are, what we maintain, where the work lives | To `crypto-swap-index` and `xmr-btc-swap-compare`. Ashkey may be listed factually as a separate project, with no cross-promotion inside the Ashkey repo |

Linking rules:

- Every page that can rank is a rendered blob view, so every satellite page is linked from its repo README, and the README is linked from the profile. Folder listings do not rank, so a page with no inbound link from a README or a linked page is invisible by design.
- Raw file URLs are for machines, not for search. We link to blob views for readers and keep CSVs as data downloads.
- Every outbound link to cryptoswap.is carries UTMs: `utm_source=github`, `utm_medium=readme` or `utm_medium=docs`, `utm_campaign=<repo-name>`, and `utm_content=<page-slug>`. No bare cryptoswap.is links in new content.
- Internal links use descriptive anchor text that names the destination page, not "click here" and not the target keyword repeated.
- The pointer repo never duplicates tables from the canonical tool. Duplicate data drifts, splits trust, and reads as doorway content.

## 3. Publish sequence

Cadence: thematic batches of 8 to 15 pages every 2 to 3 weeks, promoted once per batch, with a monthly release. Smallest batch first. We do not scale a batch until the previous batch has been checked for indexing.

### Launch gate, every page, no exceptions

A page ships only if all of these are true:

- The slug carries the query words a reader would search.
- One H1, and the H1 carries the checked month, for example "December 2026".
- The verdict is in the first 2 to 3 sentences. No throat-clearing before the answer.
- A sourced facts table with a Last checked date, and a source link per row or per claim.
- One worked example with real inputs from the data, not a hypothetical.
- At least 2 specific cons, named for that service or route, not generic warnings.
- At least 150 words specific to that page that could not appear on a sibling page.
- 3 to 5 FAQs, each answered directly in 2 to 3 sentences.
- At least 3 unique verified data points on the page.
- The swap test: if the page would still read correctly with a sibling service name swapped in, it does not ship.
- Outbound links to cryptoswap.is carry UTMs, and internal links point to at least the repo README and one sibling page.

### Batch 1, foundation plus XMR-BTC core, 10 pages

Publish first, in this order:

1. `crypto-swap-index/README.md`, the 300-service README from publish staging, with the honest verification split in the text.
2. `xmr-btc-swap-compare/README.md`, the canonical tool README.
3. `xmr-btc-swap-compare/METHODOLOGY.md`, how fees, times, routes and custody are calculated and checked.
4. `xmr-btc-swap-compare/docs/btc-to-xmr-swap-comparison.md`
5. `xmr-btc-swap-compare/docs/xmr-to-btc-swap-comparison.md`
6. `xmr-btc-swap-compare/docs/how-xmr-btc-swap-fees-work.md`
7. `xmr-btc-swap-compare/docs/custody-models-for-xmr-btc-swaps.md`
8. `xmr-btc-swap-compare/docs/basicswap-btc-xmr-atomic-swap.md`
9. `xmr-btc-swap-compare/docs/bisq-btc-xmr.md`
10. `btc-xmr-swap-index/README.md`, the pointer README, published last in the batch so it points at live pages.

Batch 1 makes no cheapest or fastest claim. Pages 4 and 5 present direction, custody and route from verified rows, and mark every fee and time figure with its source and checked date, or as not published. Service pages are deliberately not in Batch 1, because terms were checked for only 1 of 300 rows in pass 1.

### Batch 2, service pages for verified rows only, 8 to 12 pages

One page per service, only for services that clear the verification gate in section 6: own site opened, fee source opened, terms opened, both directions checked or marked unverified with the reason. Slug pattern: `<service>-btc-to-xmr.md`, for example `fixedfloat-btc-to-xmr.md` and `changenow-btc-to-xmr.md`, each with its own worked example, cons, and limits from that service's own terms. If fewer than 8 services clear the gate, Batch 2 is smaller. We do not fill a batch to hit a number.

### Batch 3, route and custody explainers, 8 to 15 pages

Thematic batch on how routes actually work: deposit-address custody, sign-from-your-own-wallet routing, atomic swaps, escrow and P2P, aggregator routing and who holds coins at each step, fixed versus floating rates, and what a freeze or hold clause means in practice. Each page is built from terms clauses we have actually opened, quoted in summary with a link, never paraphrased from a roundup.

### Batch 4, Ashkey docs, separate cadence

Ashkey pages ship on their own batch rhythm and are promoted only in Monero, privacy and Internet Computer developer spaces, never as CryptoSwap content: README, `docs/how-it-works.md`, `docs/faq.md`, `llms.txt`, and CHANGELOG.md, as set out in the Ashkey plan. Ashkey batches do not count toward the CryptoSwap page count for the GitHub Pages trigger.

### After Batch 3

We count proven pages: pages that are indexed and earning impressions, not pages published. Only at 20 to 30 proven pages do we consider GitHub Pages, per section 5. Batches continue every 2 to 3 weeks, each with one promotion round in the spaces where developers actually discuss tools, findings first and link last, and one monthly GitHub release that summarises new pages and the new verification date.

## 4. Content plan

### Page types

- Pair pages: one direction, one pair, full comparison from verified rows. BTC to XMR and XMR to BTC are separate pages because direction support, routes and fees differ by direction.
- Service pages: one service, one pair, fees, limits, custody, terms clauses, worked example, cons.
- Comparison pages: a small set of services on one criterion that we have verified for every service in the set, for example custody model, or published fixed-rate fees. A comparison page with an unverified cell shows that cell as not published, it does not estimate it.
- Methodology pages: how a figure is calculated, what counts as verified, how often we recheck, and how corrections work.
- FAQ pages and FAQ sections: direct answers to the questions readers actually ask, each answer sourced.

### Long-tail keyword clusters, XMR-BTC

Each phrase is used once, in a natural sentence, on the page that answers it:

- Pair comparison: `btc to xmr swap comparison`, `xmr to btc swap comparison`, `cheapest way to swap btc to xmr` (only on a page where every fee in the table is sourced), `fastest btc to xmr swap` (only where every time basis is sourced).
- Custody and route: `non-custodial btc to xmr swap`, `swap bitcoin to monero from your own wallet`, `atomic swap btc xmr how it works`, `deposit address swap freeze risk`, `who holds my coins during a crypto swap`.
- Service specific: `<service> btc to xmr fees and limits`, `<service> xmr to btc rate fixed or floating`, `is <service> custodial`.
- Methodology: `how crypto swap fees are calculated`, `fixed vs floating rate crypto swap`, `how swap times are estimated confirmations and processing`.

### Long-tail keyword clusters, Ashkey

From the Ashkey plan, each used once in the README or docs:

- `encrypted dead man's switch paid in monero`
- `how to leave monero to heirs without an email account`
- `dead man's switch for crypto holders`
- `private encrypted vault with no email or phone`
- `monero dead man's switch internet computer`
- `encrypted inheritance message for up to 5 heirs`
- `self-custody encrypted storage no account`
- `how to set up a dead man's switch for bitcoin and monero`, answered honestly: Ashkey is paid in Monero and the switch can carry any message, including Bitcoin seed instructions, but it does not hold Bitcoin.
- `vetkeys dead man's switch example`
- `reproducible rust canister dead man's switch`
- Supporting: `what happens to my monero if I die`, `how to pass crypto to family without a lawyer`, `encrypted vault that self-destructs after expiry`, `monero view key payment verification canister`.

### Unique data rule

Every page needs unique verified data that a sibling page does not have: a fee from that service's own fee page, a limit from its own terms, a direction confirmed on its own site, a custody clause from its own terms, a worked example at a stated test amount. Directory listings are a starting point for research, never the published evidence.

## 5. Technical SEO

- Repo name, description, topics: GitHub repo search by default searches name, description and topics, so all three carry the niche phrase. Description puts the niche phrase first, then the differentiator, in one sentence. Topics: max 20, in practice 5 to 14 precise topics, no filler topics and no broad topics we do not belong in.
- README structure, every repo: one H1 with the niche phrase and checked month where the page makes dated claims, verdict in the first 2 to 3 sentences, contents list linking every satellite page, facts table with Last checked date, worked example, cons, FAQs, methodology link, corrections route, disclosure that we maintain the index and appear in it.
- Social preview: 1280 by 640, under 1 MB, per repo, set in repo settings. Text on the image repeats the repo title only, no claims.
- `llms.txt` at each repo root: a short plain-text summary of the repo, its data files, its methodology, and its limits, written for AI crawlers and kept in sync with the README on each monthly release.
- GitHub Pages trigger point: Pages is the biggest controllable upgrade later, and it is recommended only after 20 to 30 proven pages. Before that trigger, blob views plus linking are the surface. After the trigger, Pages serves `docs/` as static HTML with a sitemap, canonical links back to the repo pages, and schema for SoftwareApplication, FAQPage and HowTo where the content supports it.
- Sitemap: only with Pages. The sitemap lists proven pages, not every file in the repo.
- Search Console: verify the Pages property when Pages launches, submit the sitemap, and watch coverage for silent non-indexing, which is the usual failure mode for templated pages.
- AI crawler policy: allow. On Pages, `robots.txt` allows AI crawlers, and `llms.txt` gives them the accurate summary. We do not block AI search for our own comparison content.

## 6. Verification backlog that gates publishing

Current state from pass 1: 49 verified live, 238 directory confirmed, fees published 21/300, terms checked 1/300. No ranking claim ships on directory data alone. The backlog, in gate order:

1. Terms pass for all 300 rows: open the terms page, record custody as the terms describe it, identity-check wording, freeze or hold clause, refund policy, and published limits, each with the terms URL.
2. Fee and time pass: for each service, a published fee with its source page and checked date, or an explicit not published. Times split into network confirmations and provider processing, both sourced, or not published. No fee or time is ever estimated from a quote.
3. Direction confirmations: BTC to XMR and XMR to BTC checked separately on the service's own site. General XMR support is never treated as proof of a direction.
4. Own-site checks for the 238 directory-confirmed rows, upgrading each to verified live, dead, blocked, or unverifiable with an evidence URL.
5. Rechecks of the dead, blocked and unverifiable rows from pass 1, so dead services stay out of every comparison.

Gate rule: a service enters a comparison or ranking table only when its row has an opened own site, an opened fee source or an explicit not published, an opened terms page, and a checked direction. Rows that fail the gate stay in the census with their status shown, and stay out of ranked tables.

## 7. Measurement

- GitHub Traffic shows only the last 14 days, so we export it weekly, every Monday, to a dated log file per repo: views, unique visitors, clones, referrers, and popular content. A week with no export is a week of data lost for good.
- Search Console, once Pages exists: impressions, clicks, indexed pages, and coverage exclusions per page, reviewed at each batch boundary.
- UTM reporting: every outbound link to cryptoswap.is carries UTMs, and referral sessions from GitHub are reported per repo and per page slug monthly, alongside the Traffic export.
- Monthly release: one GitHub release per repo per month, listing new pages, corrections, and the new Last checked date. The release is the freshness signal and the promotion hook, once per batch.
- Kill criteria: a page that is not indexed after 6 weeks, or indexed with zero impressions after 8 weeks, is merged into its parent page or removed, and its internal links are updated in the same batch. A page that fails the swap test on re-read is rewritten with unique verified data or removed. We keep the page count honest rather than large.
- Stars are reported, never chased. We never buy or incentivise stars, and a star count is never used as a quality claim in our copy.

## 8. Timeline and first actions

### Phases, relative to December 2026

- Phase 0, first week of December 2026: installation fix, repo creation, Batch 1 push, Traffic export habit starts.
- Phase 1, December 2026: Batch 1 live and promoted once, verification backlog items 1 and 2 in progress, first monthly release.
- Phase 2, January 2027: Batch 2 service pages for gate-clearing services, Ashkey docs batch, second monthly release, first kill-criteria review of Batch 1 pages.
- Phase 3, January to February 2027: Batch 3 route and custody explainers, proven-page count assessed against the 20 to 30 Pages trigger.
- Phase 4, February to March 2027: GitHub Pages launch only if the trigger is met, with sitemap, Search Console, schema, and AI crawler policy in place. If the trigger is not met, batches continue on blob views and the trigger is reassessed monthly.

### First 5 concrete next actions, in order

1. Fix the installation: change the GitHub App installation for petkapower to All repositories, or create `xmr-btc-swap-compare` and `btc-xmr-swap-index` in the GitHub UI and add both to the installation. Until one of those is done, repo creation and forking via the API will keep failing with 403.
2. Verify API access to the new repos with a read tool, and confirm write access with one test push to a scratch branch or a first real commit.
3. Push the publish staging in `workspace/cryptoswap-dev/publish-crypto-swap-index/` to `crypto-swap-index` main, then verify the live README renders, and set the repo description, topics and 1280 by 640 social preview.
4. Push `xmr-btc-swap-compare` (README, METHODOLOGY, `data/services.csv`, generator), set its description, topics and social preview, then push the `btc-xmr-swap-index` pointer README last so every link in it is live.
5. Push the Ashkey SEO files from the Ashkey plan (README, `docs/how-it-works.md`, `docs/faq.md`, `llms.txt`, CHANGELOG.md) to the Ashkey fork, verify the render, and confirm the fork carries no CryptoSwap link and keeps its upstream attribution and MIT licence.

After action 5, Batch 1 promotion happens once, in the Monero and Bitcoin developer spaces named in the sharing drafts, findings first and link last, and the first weekly Traffic export is taken the following Monday.
