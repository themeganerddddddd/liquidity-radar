# Seller Intelligence completion report

Generated: 2026-11-30T08:43:02.263Z

Seller Intelligence aggregates real Cook County, DuPage County, and Illinois property-transfer records by seller. Cross-county dispositions use the same seller identity key. Recorded consideration is not net cash received. A manager, president, executive, attorney, or registered agent does not establish ownership or personal proceeds.

## Completion metrics

| Metric | Result |
| --- | ---: |
| Total seller entities | 11,813 |
| Unresolved sellers | 9,238 |
| Resolved seller entities | 2,575 |
| Confirmed/reported owners | 2,577 |
| Managers/officers found | 23 |
| $5M+ unresolved | 2,668 |
| $10M+ unresolved | 1,430 |
| $25M+ unresolved | 594 |
| $50M+ unresolved | 273 |
| $100M+ unresolved | 93 |
| Multiple-disposition sellers | 1,160 |
| Business exit candidates | 1,861 |
| Possible Exit Activity | 3,414 |
| Strong Exit Signals | 78 |
| High Exit Convergence | 0 |
| Recorded dispositions | $86.30B |
| People in Motion additions | 1,060 |
| Cross-county sellers | 57 |
| Cross-county recorded value | $1.51B |

No Strong or High Exit records are manufactured to satisfy counts.

## Automatic sources refreshed

The four-hour workflow incrementally refreshes the sources below, using persisted watermarks, overlap windows, retries, idempotent normalization, and source-level failure isolation. A source with no upstream change exits without replacing the snapshot.

| Source | Status | Watermark | Last successful sync | Error |
| --- | --- | --- | --- | --- |
| SEC EDGAR transactions | LIVE | — | 2026-11-29T17:48:03.952Z | — |
| HSR early-termination notices | LIVE | — | 2026-11-29T17:48:03.952Z | — |
| GDELT transaction news | DEGRADED | 2026-08-24T17:26:20.748Z | 2026-11-30T08:41:40.786Z | GDELT RATE_LIMITED: Please limit requests to one every 5 seconds or contact kalev.leetaru5@gmail.com for larger queries. All high-traffic users should switch to our ngrams dataset: https://blog.gdeltproject.org/using-the-new-web-ngrams-dataset-to-find-relevant-coverage/. For trend analysis, please see our daily newsletter briefings: https |
| CMS change of ownership | LIVE | — | 2026-11-30T08:41:40.265Z | — |
| FCC Universal Licensing System | LIVE | 2026-11-23 | 2026-11-30T08:41:40.265Z | — |
| USPTO patent assignments | DEGRADED | 2026-10-12T05:07:33.000Z | 2026-11-24T03:00:50.255Z | USPTO_MAX_DOWNLOAD_BYTES_EXCEEDED:291437355 |
| STB rail transaction dockets | LIVE | 2026-11-30T08:41:40.265Z | 2026-11-30T08:41:40.265Z | — |
| Bankruptcy asset-sale dockets | DEGRADED | — | — | CourtListener search returned 405 |
| DOJ and FTC transaction notices | LIVE | 2026-11-30 | 2026-11-30T08:41:40.265Z | — |
| Chicago Property transactions | LIVE | 2026-11-25 | 2026-11-30T08:38:53.264Z | — |
| Cook County parcel sales | LIVE | 2026-11-15T12:29:22.000Z | 2026-11-30T08:38:53.264Z | — |
| Illinois PTAX-203 transfer declarations | LIVE | 2026-11-29T12:02:32.000Z | 2026-11-30T08:38:53.264Z | — |
| Cook County and Chicago transfer forms | LIVE | 2026-11-29T12:00:35.000Z | 2026-11-30T08:38:53.264Z | — |
| Cook County parcel situs addresses | LIVE | 2026-11-15T12:28:14.000Z | 2026-11-30T08:38:53.264Z | — |
| Cook County commercial valuation | LIVE | 2025-12-30T00:08:33.000Z | 2026-11-30T08:38:53.264Z | — |
| Cook County parcel geography | LIVE | 2026-11-15T15:59:09.000Z | 2026-11-30T08:38:53.264Z | — |
| Chicago business licenses | LIVE | 2026-11-28T11:17:27.000Z | 2026-11-30T08:38:53.264Z | — |
| Chicago business owners | LIVE | 2026-11-28T10:49:28.000Z | 2026-11-30T08:38:53.264Z | — |

## Manual/import sources pending

- Illinois Secretary of State individual entity searches — manual audited enrichment; never bulk scraped.
- Cook County assumed-name records where no permitted machine-readable feed is available — manual/import pending.
- Manual UCC enrichment and other restricted corporate-registry sources — pending authorized data access.

Manual records store the source URL, lookup date, reviewer, and status. High-value active records become **Needs Refresh** after 30 days for $25M+, 60 days for $10M+, and 90 days otherwise.

## Product safeguards and validation

- Exact/normalized public business matching may associate a person; fuzzy candidates remain unresolved.
- Only CONFIRMED_OWNER and REPORTED_OWNER relationships support person-level attribution. Ownership percentage remains unknown unless reported.
- Multi-parcel transactions are clustered and counted once; repeated distinct transactions are aggregated by seller.
- Exit Convergence is recalculated from distinct evidence components after each four-hour sync and capped at 100.
- The API supports seller, person, location, value, disposition, resolution, exit, recency, and business-exit filters.
- Tests: targeted Seller Intelligence unit and integration contracts run in CI; the release also requires the complete `npm run validate` suite.
- Production build: the release requires a successful Vinext production build before Sites deployment.
