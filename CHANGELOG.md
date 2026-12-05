2026-12-05

- added natural-language `rules` blocks (`@invariant`s and policies) to `domain-model.zdl`, ported from the modulith model (`arcadia-editions-modulith-api` `release/service-all/v0.11.0`); contracts unchanged
- skipped `limitedEdition`: needs `Product.editionSize`, which Catalog Inventory does not hold or receive by event

2026-05-21

- rewrote `README.md` to describe Catalog Inventory as a bounded context
- added `SUMMARY.md` with the business-purpose summary for event catalog generation
- added this `CHANGE.log` to track documentation updates
- added `EVENT_CATALOG.md` with the service-level event catalog description
