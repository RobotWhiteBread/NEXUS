# PURSUE catalogue metadata (Releases 01-06)

Index metadata for the U.S. Department of War **PURSUE** UAP record
releases published at <https://www.war.gov/ufo/>.

This is the **catalogue**, not the records. No PDFs, videos or audio
are included - those are on war.gov. There is no analysis here and no
conclusions: it is the index, published so nobody else has to rebuild
it by hand.

## What is here that is not elsewhere

Existing mirrors of this metadata stop at Release_01 or Release_02 and
were last updated in May 2026. This export adds:

- **Releases 03-06** catalogue metadata
- **A related-media graph** - 2,214 publisher-stated links between assets, taken from the
  "Related Media" strip on each record's detail pane. These group an
  event's documents, renderings and recreations the way the publisher
  grouped them, rather than by inference from text.

## Files

| File | Contents |
|---|---|
| `pursue_catalog.csv` / `.jsonl` | 525 rows, one per asset |
| `pursue_related_media.csv` | 2,214 parent to child asset links |
| `coverage.json` | per-release counts and field completeness |

## Coverage

| Release | Rows | Incident date | Incident location | VIRIN |
|---|---|---|---|---|
| Release_1 | 237 | 154 | 151 | 0 |
| Release_2 | 64 | 55 | 58 | 0 |
| Release_3 | 72 | 65 | 55 | 59 |
| Release_4 | 39 | 39 | 38 | 16 |
| Release_5 | 41 | 41 | 31 | 24 |
| Release_6 | 72 | 71 | 70 | 56 |

## Known limits - please read before using

- Incident Location is the publisher's own field and is NOT reliably an event location. Release_06 alone contains 44 records whose stated location is an institutional address - 'Las Vegas, Nevada' is Bigelow Aerospace, where the AAWSAP research was contracted, and 'Washington, D.C.' is where that contract was administered. Neither is where anything was observed.
- Location granularity is coarse: roughly 96% are country or region level ('USSR', 'Germany'). This data does not support spatial clustering.
- Incident Date formats are mixed and preserved verbatim rather than normalised: M/D/YY, 'November, 1955', '1952-1953' and bare years all appear.
- Release_01 and Release_02 rows largely originate from community mirrors on Hugging Face and carry no VIRIN, because those mirrors did not copy that column. The per-row `source` field records this.
- Related-media edges are only as complete as the detail panes that were read. An absent edge means it was not observed, not that the publisher asserts no relationship.

## Licence

Underlying records are US federal government works, public domain under 17 U.S.C. 105.

Rows sourced from community mirrors are marked in the per-row
`source` field so mirror-derived data can be separated from data read
off the publisher's own pages.

Generated 2026-09-21T12:43:21+00:00.
