# AcornBank — Product Briefing

A community system for lending and swapping seeds and plant cuttings, comprising a **backend API** and a **static frontend client**.

## Domain briefing

- Members register using their email address and name, and hold a credit balance of "acorns."
- Members list listings they wish to share: a seed or plant cutting, identified by species and variety, with an available quantity and the season it can be collected.
- Members browse and search listings by species, variety, or type (seed or cutting).
- Members request a listing by spending acorns; the requested quantity is reserved from the listing's availability.
- The lifecycle of a request contemplates the sequential states: `requested` → `approved` → `collected`.
- A request can transition to `declined` by the listing's owner, or `expired` if not collected in time, both of which release the reserved quantity and refund the spent acorns.
- Collecting a request transfers the spent acorns to the listing's owner and decrements the listing's available quantity.
- Members earn acorns by having their own listings collected, keeping the acorn supply balanced across the community.
- Members can rate a completed exchange, contributing to a member's trust score.

## Out of scope

- Shipping, postal handling, or in-person meetup logistics.
- Plant health guarantees, invasive species screening, or quarantine rules.
- Real-currency payments or acorn purchases.
- Messaging or negotiation between members beyond the request lifecycle.

> [!WARNING]
> AcornBank is a fictional community exchange.
> This system is designed for demonstration and training purposes.
> Not for production use; no security is required at this stage.
