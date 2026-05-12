# Methodology

## Inclusion criteria

A tool is included if all three are true:

1. **Markets itself as on-chain attribution or web3 marketing analytics.** General blockchain analytics tools (block explorers, raw indexers) are excluded. The tool must position itself as a marketing-attribution or marketing-analytics product, or be commonly referenced in that category by third parties.
2. **Has a product page with concrete feature descriptions.** Stealth or pre-launch tools are not included until they ship a public product page.
3. **Operational as of the snapshot date.** Tools that have shut down, pivoted away from attribution, or merged into a different product are excluded.

The 8 tools in this snapshot meet all three: Web3 Trackers, Formo, Spindl, Addressable, Dune, Cookie3, Safary, Nansen.

## Pricing values

| Value | Meaning |
|-------|---------|
| `$NN/mo` | Public price for that tier, billed monthly unless `billed yearly` noted in the `pricing_model` column. |
| `Yes` (free_tier) | A genuinely free tier exists. Free trials with a credit-card requirement do not count. |
| `Yes (limited)` (free_tier) | Free tier exists but with significant restrictions documented on the vendor's pricing page. |
| `No` (free_tier) | No free tier; paid plans only. |
| `Sales-led` | No public pricing; sales call or demo required to receive a quote. |
| `Custom` | Listed but not numerically specified — "contact us" placeholder. |
| `Unknown` | Vendor does not publish enough information to make a determination. |

Pricing is collected from the vendor's primary pricing page on the snapshot date. If pricing differs by chain, geography, or industry, the lowest publicly visible North America / global price is recorded.

## Feature values

| Value | Meaning |
|-------|---------|
| `yes` | The feature is publicly documented as available across the relevant pricing tiers, or is the product's core offering. |
| `partial` | The feature is documented but limited in scope (e.g. only some chains, only at a higher pricing tier, only in beta). |
| `no` | The feature is not offered, or is explicitly excluded in the vendor's documentation. |
| `unknown` | Vendor materials do not address the feature. Most common for sales-led tools where the public website lacks detail. |

The 13 features in this snapshot were chosen to cover what a DeFi or web3 marketing team would evaluate before choosing a stack. The full feature list and definitions are in the column headers of `feature-matrix-2026.csv` and the descriptions below.

| Feature | Definition |
|---------|------------|
| Free tier | Whether a no-cost, no-time-limit plan exists (free trials excluded). |
| Public pricing | Whether at least one paid plan price is published on the vendor website. |
| SDK-free setup | Whether the core product can be configured without installing a SDK on the dApp. |
| UTM/link tracking | Whether UTM-tagged or unique-per-campaign links are supported as a first-class attribution unit. |
| Wallet quality scoring | Whether wallets are scored by age, balance, prior activity, or sybil-resistance signals. |
| Spend tracking | Whether marketing spend can be associated with a campaign/link for ROI calculation. |
| On-chain conversion tracking | Whether the tool monitors specific contract events (swap, mint, deposit, transfer) as conversion signals. |
| Multi-chain | Whether 2+ blockchains are supported on the same account. |
| Solana support | Whether Solana is explicitly listed as a supported chain. |
| TON support | Whether TON is explicitly listed as a supported chain. |
| Identity graph | Whether the tool builds a probabilistic wallet-to-user identity graph across multiple wallets per user. |
| Product analytics | Whether the tool offers in-app event tracking, funnels, and cohort analysis beyond attribution. |
| Self-serve signup | Whether a new account can be created without a sales call or demo. |

## Sources

For each tool, the primary source is the vendor's pricing page, documentation, and (for some tools) their public API or SDK reference. Third-party reports and aggregators (G2, CB Insights, Crypto Twitter threads) were used as secondary sources only when vendor materials were ambiguous.

Specific source URLs are not embedded in the CSVs because they change frequently. To verify a value, check the vendor's current pricing or documentation page.

## Bias disclosure

Web3 Trackers maintains this dataset. The `tool: Web3 Trackers` row is verified against the product directly. Other tools' rows are based on public information; we do not have demo access to most sales-led tools, which is why several of their feature values are `unknown`.

If you find an error — especially in a competitor row — please open an issue with a link to the vendor page that contradicts the current value, and we will update.

## Update cadence

This dataset is snapshotted quarterly. The current snapshot date is in the `lastUpdated` field of [`UPDATE_LOG.md`](UPDATE_LOG.md). Mid-quarter corrections are accepted via PR but do not change the snapshot date.

## Limitations

This dataset is **not**:

- A pricing audit (vendors change pricing frequently).
- A benchmark (no performance comparisons or independent testing).
- A buyer's guide (it does not recommend tools, just describes them).

It **is**: a structured, citable snapshot of what each vendor publicly says about itself, plus our best assessment of the feature coverage based on documentation.
