# Web3 Attribution Data (2026)

Open-source, machine-readable data on the web3 marketing-attribution category. Maintained by [Web3 Trackers](https://www.web3trackers.com).

The category has a transparency problem: most attribution tools hide pricing behind sales calls, feature lists are buried in product pages, and there is no neutral comparison anyone can fork or cite. This repo fixes the first two — pricing and feature parity, both as CSVs, both updated quarterly.

## What's in here

| File | Description |
|------|-------------|
| [`pricing-2026.csv`](pricing-2026.csv) | 8 web3 attribution tools × 8 pricing fields (free tier, plan tiers, billing model, hidden costs). |
| [`feature-matrix-2026.csv`](feature-matrix-2026.csv) | 8 tools × 13 features (wide format). Values: `yes` / `no` / `partial` / `unknown`. |
| [`feature-matrix-2026-long.csv`](feature-matrix-2026-long.csv) | Same data, long format (one tool/feature pair per row). Easier for SQL/Pandas. |
| [`methodology.md`](methodology.md) | How the data was collected, the categorization rules, and the limits of each value. |
| [`UPDATE_LOG.md`](UPDATE_LOG.md) | Versioned history of changes. |
| [`LICENSE`](LICENSE) | CC-BY-4.0 — commercial use OK, attribution required. |

## Tools covered

Web3 Trackers, Formo, Spindl, Addressable, Dune, Cookie3, Safary, Nansen.

Inclusion criteria: any tool that markets itself as on-chain attribution, web3 marketing analytics, or wallet-level analytics with attribution features, and is operational as of the snapshot date.

## How to cite

```
Web3 Trackers (2026). Web3 Attribution Data, 2026 edition. https://github.com/aerobean/web3-attribution-data
```

Or attribute inline: *Source: Web3 Trackers Web3 Attribution Data 2026 (github.com/aerobean/web3-attribution-data).*

## Snapshot date

2026-04-07. The pricing fields and feature values reflect public information as of that date. Vendors change pricing without notice — always verify on the vendor website before publishing.

## Updating

The canonical source lives in the [Web3 Trackers app repo](https://github.com/aerobean/web3-attribution) under `src/app/research/`. This repo is a quarterly snapshot. Issues and PRs welcome for data corrections — please link to the public vendor page that supports your change.

## Live versions (with charts + commentary)

- Pricing report: https://www.web3trackers.com/research/web3-attribution-pricing-report-2026
- Feature matrix: https://www.web3trackers.com/research/web3-attribution-feature-matrix
- 2026 DeFi marketing benchmarks: https://www.web3trackers.com/research/defi-marketing-benchmarks-2026
- 6-channel ROAS case study: https://www.web3trackers.com/case-studies/defi-protocol-first-million-attribution

## License

Creative Commons Attribution 4.0 International (CC-BY-4.0). See [LICENSE](LICENSE). TL;DR — use it commercially, fork it, build on it; just credit the source.
