# AstroBookings — Product Briefing

A space-travel booking system comprising a **backend API** and a **static frontend client**.

## Domain briefing

- Rockets have limited seat capacity and a specific operational range.
- Launches are scheduled by associating them with a rocket on a future date.
- Each launch sets a price per seat and a minimum required occupancy threshold.
- The lifecycle of a launch contemplates the sequential states: `scheduled` → `confirmed` → `successful`.
- A launch can transition to `suspended` due to low occupancy or `canceled` due to technical causes.
- Users (identified as operators or passengers) register using their email address and name.
- Operators manage the registry of rockets and launches, including handling cancellations and suspensions.
- Passengers can formalize personal bookings for launches with available seats.
- Payments and refunds (resulting from a suspension or cancellation) are processed through a mock transactional gateway.

> [!WARNING]
> AstroBookings is a fictional space travel company.
> This system is designed for demonstration and training purposes.
> Not for production use; no security is required at this stage.


