# Data dictionary

**Status:** Provisional field inventory. Confirm exact schema, types, units and definitions against the current official source before use.

| Source field | Proposed canonical field | Provisional interpretation | Validation status |
|---|---|---|---|
| `year` | `year` | Source reporting year | Pending NC-016 |
| `month` | `month` | Source reporting month | Pending NC-016 |
| `division` | `source_division_label` | Source-provided operational division label | Pending NC-016 and identity audit |
| `section` | `source_section_label` | Source-provided operational section label | Pending NC-016 and identity audit |
| `noofbookings` | `booking_count` | Primary target candidate: reported tanker bookings | Definition pending NC-017 |
| `delivered` | `delivered_count` | Secondary descriptive field only | Definition pending NC-017 |

## Semantic constraints

- `booking_count` is not household water consumption, litres, unique households, private tanker demand or a direct water-scarcity measurement.
- Do not assume `booking_count - delivered_count` represents failed or unfulfilled bookings.
- Missing, absent, null or empty reporting months are not zero bookings.
- Pre- and post-February-2026 operational boundary regimes must remain distinct unless an authoritative crosswalk is verified.

This dictionary is provisional and must not be used to certify source semantics before NC-016–NC-021 are complete.
