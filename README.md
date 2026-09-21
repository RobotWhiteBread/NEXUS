# NEXUS

**Document intelligence applied to large public records releases.**

NEXUS treats a bulk government document release as a dataset rather than a reading assignment. Scanned paper carries structure that is measurable at scale, and measurement scales in a way close reading does not.

## Status

Exploratory research instrument, in private development. Methods and findings are not published here. Hypotheses stay private until they are defensible, and the bar for defensible is set by the same claims-audit discipline used across every Anima Audire pipeline.

## What is public

### 1. The PURSUE catalogue — [`data/pursue-catalog/`](data/pursue-catalog/)

Index metadata for all six U.S. Department of War **PURSUE** UAP record releases (May–September 2026), published at <https://www.war.gov/ufo/>.

This is the catalogue, not the records, and not analysis. No PDFs, videos or audio — those are on war.gov. No scores and no conclusions.

| | |
|---|---|
| Assets indexed | 525 across Releases 01–06 |
| Related-media links | 2,214 |
| Fields | agency, release, incident date, incident location, document type, VIRIN |

**Why it exists.** war.gov returns 403 to automated clients and paginates over roughly 38 pages, so this metadata is laborious to collect by hand. Existing community mirrors stop at Release 01 or 02 and were last updated in May 2026; Releases 03–06 and the related-media graph appear in none of them.

**Read the limits before using it.** They are in [`data/pursue-catalog/README.md`](data/pursue-catalog/README.md) and they matter. In particular: *Incident Location is the publisher's own field and is not reliably where anything was seen.* Release 06 alone contains 44 records whose stated location is an institutional address — "Las Vegas, Nevada" is the contractor that held the AAWSAP research contract, "Washington, D.C." is where that contract was administered.

Underlying records are U.S. federal government works, public domain under 17 U.S.C. § 105.

### 2. The engineering discipline — [research-defensibility-kit](https://github.com/RobotWhiteBread/research-defensibility-kit)

Published separately and domain-neutral: a claims registry, fail-closed release gates, blind locks, and negative controls. Applied to a document corpus, the same rule holds. An interesting pattern is not a finding until it has survived an attempt to kill it.

---

Anima Audire, LLC Â· [Profile](https://github.com/RobotWhiteBread)
