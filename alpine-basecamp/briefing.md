# AlpineBasecamp — Product Briefing

A booking platform for outdoor guided tours and instructor-led activities, comprising a **backend API** and a **static frontend client**.

## Domain briefing

- Guides lead activities such as hiking, skiing, kayaking, or climbing courses, and hold qualifications (e.g. avalanche safety, dive certification) required for certain activities.
- An activity defines a duration, skill level, meeting point, price per participant, and the qualification a guide must hold to lead it.
- An activity is offered through sessions: specific dated occurrences assigned to a qualified guide, each with a maximum participant capacity.
- Customers register using their email address and name.
- Customers browse activities and book a session for one or more participants.
- Booking a session requires enough remaining capacity for the requested participants; capacity is reserved upon booking and released if the booking does not proceed.
- The lifecycle of a booking contemplates the sequential states: `requested` → `confirmed` → `completed`.
- A booking can transition to `canceled` by the customer before the session starts, or `aborted` by the guide (e.g. due to weather), both of which release the reserved capacity.
- Payments and refunds (resulting from a cancellation or abortion) are processed through a mock transactional gateway.
- Customers can rate and review completed sessions, contributing to a guide's average rating.

## Out of scope

- Equipment rental or sales.
- Multi-day itineraries and multi-region trip planning.
- Weather-based dynamic pricing.
- Group discounts and promotional pricing.
- Insurance and liability waiver management.

> [!WARNING]
> AlpineBasecamp is a fictional guided-tours company.
> This system is designed for demonstration and training purposes.
> Not for production use; no security is required at this stage.
