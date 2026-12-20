# Organization Context

> Replace bracketed placeholders with real values locally. Keep real IDs out of shared/committed copies.

## Company
- **Company:** [Company Name] — online pharmacy / healthcare commerce platform.
- **My vertical:** Revenue & Growth (plus adjacent commerce-platform teams).
- **Reporting line:** Engineering Manager → Director of Engineering → [VP / CTO].

## Business model (what engineering optimises for)
- Revenue = orders × basket value × retention; engineering levers are conversion, substitution acceptance, pricing/discounts, and repeat purchase (CLM).
- Compliance matters: prescription handling, pharmacist verification, and customer data privacy are non-negotiable constraints.

## Domains owned
| Domain | What it covers |
|---|---|
| Substitution | Suggesting/ranking cheaper or equivalent alternatives; consider/exclusion flags |
| Pre-order | Cart → checkout → order-intent flows before an order exists |
| Order Management Service (OMS) | Order lifecycle, status transitions, fulfilment hand-offs |
| Growth & Revenue | Experiments, funnel metrics, feeds, acquisition-side integrations |
| CLM, Discount & Pricing | Customer lifecycle messaging, coupons, price computation |

## Chat spaces (placeholders)
| Purpose | Space | ID |
|---|---|---|
| Team main channel | Growth & Revenue | `spaces/<ID>` |
| Substitution core | Substitution Core Group | `spaces/<ID>` |
| Staging branch coordination | Stage Substitution Branch | `spaces/<ID>` |
| Pricing / substitutes | Substitutes & Pricing | `spaces/<ID>` |
| Team alerts (on-call) | rng-alerts | `spaces/<ID>` |
| Backend P0 alerts | backend-p0-alerts | `spaces/<ID>` |
| Backend P1 alerts | backend-p1-app-alerts | `spaces/<ID>` |
| Stage environment alerts | Stage Env Alerts | `spaces/<ID>` |
| Backend support requests | BE Support Request | `spaces/<ID>` |
| General backend | Backend | `spaces/<ID>` |
| Director's reportees | Director Reportees | `spaces/<ID>` |
| CX feedback intake | Customer Experience Feedback | `spaces/<ID>` |
| Analytics | Consumer Analytics Core Group | `spaces/<ID>` |
| SEO collaboration | Tech <> SEO | `spaces/<ID>` |

## Rituals (fill in cadence)
- Daily standup · Weekly team sync · Sprint planning / retro · Weekly 1:1s · Monthly skip-levels · Quarterly planning
- On-call rotation: [tool] schedule; handover each [day].
