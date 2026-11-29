# Data sources

**Status:** Initial inventory placeholder. Official source revalidation is tracked by NC-011–NC-024.

## Primary source under review

- Dataset: HMWSSB Water Tankers Data
- Provider: Telangana Open Data Portal
- URL: https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-water-tankers-data
- Retrieval date: Not yet revalidated in this repository.
- Current latest reporting month: Not yet verified.
- Schema and field definitions: Pending direct source inspection.
- Reuse terms: Pending direct source inspection.

Do not treat this placeholder as evidence that the source is currently available or that its records may be redistributed.


## Secondary discovery evidence — not yet accepted as source of record

**Research status: UNVERIFIED; do not use these figures as NeerCast's validated dataset facts.**

- The official Telangana Open Data Portal dataset page is the intended source of record. An attempt to open that page through the current research channel returned an access/internal error; this does not establish that the portal itself is offline.
- OpenCity's mirror describes monthly HMWSSB tanker CSV resources from January 2022 through February 2024 and identifies the source as `data.telangana.gov.in`. Its resource metadata reports a November 2025 update and a Public Domain license label. This is a third-party mirror and is not sufficient to establish the current official dataset's license or latest coverage.
  - Mirror dataset: https://data.opencity.in/dataset/hyderabad-water-supply-through-tankers-data
  - Example resource metadata: https://data.opencity.in/dataset/hyderabad-water-supply-through-tankers-data/resource/d0c59b76-5aac-46f9-9060-dd39c9e3d81d
- A separate third-party Hyderabad water-data page reports a tanker series from January 2022 through September 2026, an empty December 2022 file, and a February 2026 division/section reorganisation. These are leads for the audit, not verified NeerCast inputs.
  - Secondary report: https://www.neervazhvu.org/hyderabad/tanker
- A separate repository's Hyderabad data-source notes also describe the six-field schema `year, month, division, section, noofbookings, delivered` and mention a February 2026 re-cut. This is secondary corroboration only:
  - https://github.com/SundareshPrasanna/neer-vazhvu/blob/main/docs/cities/hyderabad/data-sources.md

### Required verification before accepting any of the above

1. Access the official Telangana dataset page and capture its metadata, current resource list, modified dates, terms/license and source identifiers.
2. Download each official monthly file directly, preserve the raw bytes, and record retrieval time and SHA-256.
3. Compare the official files with the third-party reports; resolve discrepancies without copying derived totals from those reports.
4. Verify the December 2022 empty-file claim and the February 2026 section-regime boundary from the actual source files and authoritative HMWSSB documentation.
5. Do not use the mirror's Public Domain label as the legal basis for NeerCast redistribution or repository licensing.
