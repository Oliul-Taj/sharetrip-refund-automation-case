# Refund Reserve System: Crackerjack 2.0 Case

Our solution for round 1 of the Crackerjack 2.0 case competition. The case was about ShareTrip, a Bangladeshi online travel agency, where air-ticket refunds took 7 to 14 days because the agency had to wait for each airline. We proposed a refund reserve: a fund set aside for qualifying bookings so eligible customers are refunded from the reserve straight away, while the agency settles with the airline in the background.

Built in March 2025.

## The idea
1. Keep a dedicated reserve for transactions that meet the refund rules.
2. Check eligibility automatically against a database of airline rules.
3. Pay eligible refunds from the reserve before the airline confirms.
4. Reconcile with airlines on the back end, and show customers the status in a portal with SMS and email updates.

The rollout was planned in three phases over nine months, with a risk dashboard for the finance team to cap exposure.

Full write-up: [docs/solution.md](docs/solution.md) and [docs/presentation.md](docs/presentation.md).

This was a student case competition entry, not work done for the company.
