# Seller Intelligence completion report

Generated: 2026-12-22T11:51:01.335Z

Seller Intelligence aggregates real Cook County, DuPage County, and Illinois property-transfer records by seller. Cross-county dispositions use the same seller identity key. Recorded consideration is not net cash received. A manager, president, executive, attorney, or registered agent does not establish ownership or personal proceeds.

## Completion metrics

| Metric | Result |
| --- | ---: |
| Total seller entities | 11,978 |
| Unresolved sellers | 9,362 |
| Resolved seller entities | 2,616 |
| Confirmed/reported owners | 2,618 |
| Managers/officers found | 23 |
| $5M+ unresolved | 2,707 |
| $10M+ unresolved | 1,444 |
| $25M+ unresolved | 599 |
| $50M+ unresolved | 276 |
| $100M+ unresolved | 95 |
| Multiple-disposition sellers | 1,172 |
| Business exit candidates | 1,884 |
| Possible Exit Activity | 3,456 |
| Strong Exit Signals | 82 |
| High Exit Convergence | 0 |
| Recorded dispositions | $87.30B |
| People in Motion additions | 1,081 |
| Cross-county sellers | 57 |
| Cross-county recorded value | $1.56B |

No Strong or High Exit records are manufactured to satisfy counts.

## Automatic sources refreshed

The four-hour workflow incrementally refreshes the sources below, using persisted watermarks, overlap windows, retries, idempotent normalization, and source-level failure isolation. A source with no upstream change exits without replacing the snapshot.

| Source | Status | Watermark | Last successful sync | Error |
| --- | --- | --- | --- | --- |
| SEC EDGAR transactions | LIVE | — | 2026-11-30T22:30:44.695Z | — |
| HSR early-termination notices | LIVE | — | 2026-11-30T22:30:44.695Z | — |
| GDELT transaction news | DEGRADED | 2026-08-25T17:26:20.748Z | 2026-12-19T05:29:33.071Z | GDELT RATE_LIMITED: Please limit requests to one every 5 seconds or contact kalev.leetaru5@gmail.com for larger queries. All high-traffic users should switch to our ngrams dataset: https://blog.gdeltproject.org/using-the-new-web-ngrams-dataset-to-find-relevant-coverage/. For trend analysis, please see our daily newsletter briefings: https |
| CMS change of ownership | LIVE | — | 2026-12-22T11:49:43.621Z | — |
| FCC Universal Licensing System | LIVE | 2026-12-15 | 2026-12-22T11:49:43.621Z | — |
| USPTO patent assignments | DEGRADED | 2026-10-12T05:07:33.000Z | 2026-11-24T03:00:50.255Z | USPTO_ODP_FILE_HTTP_429 |
| STB rail transaction dockets | LIVE | 2026-12-22T11:49:43.621Z | 2026-12-22T11:49:43.621Z | — |
| Bankruptcy asset-sale dockets | DEGRADED | — | — | CourtListener search returned 401 |
| DOJ and FTC transaction notices | LIVE | 2026-12-22 | 2026-12-22T11:49:43.621Z | — |
| Chicago Property transactions | LIVE | 2026-12-18 | 2026-12-22T11:45:23.096Z | — |
| Cook County parcel sales | LIVE | 2026-12-17T18:52:02.000Z | 2026-12-22T11:45:23.096Z | — |
| Illinois PTAX-203 transfer declarations | LIVE | 2026-12-20T12:02:10.000Z | 2026-12-22T11:45:23.096Z | — |
| Cook County and Chicago transfer forms | LIVE | 2026-12-20T12:00:19.000Z | 2026-12-22T11:45:23.096Z | — |
| Cook County parcel situs addresses | LIVE | 2026-12-17T18:50:02.000Z | 2026-12-22T11:45:23.096Z | — |
| Cook County commercial valuation | LIVE | 2025-12-30T00:08:33.000Z | 2026-12-22T11:45:23.096Z | — |
| Cook County parcel geography | LIVE | 2026-12-17T21:32:36.000Z | 2026-12-22T11:45:23.096Z | — |
| Chicago business licenses | LIVE | 2026-12-22T10:58:10.000Z | 2026-12-22T11:45:23.096Z | — |
| Chicago business owners | LIVE | 2026-12-22T10:49:26.000Z | 2026-12-22T11:45:23.096Z | — |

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
