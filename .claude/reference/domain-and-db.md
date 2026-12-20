# Domain & Database Reference

## Order status codes
**Authoritative source — always query, never guess:**
```sql
SELECT serial_id, value
FROM <ORDERS_DB>.m_system_value_master
WHERE name = 'ORDER STATUS';
```
The table below is a convenience snapshot; the DB wins on any conflict.

| Code | Status | Code | Status |
|---|---|---|---|
| 1 | NEW ORDER | 55 | ORDER DELIVERED |
| 2 | PENDING VERIFICATION | 56 | ORDER RETURNED |
| 39 | DIGITIZED | 57 | ORDER CANCELED |
| 49 | INCOMPLETE ORDER | 58 | PAYMENT PENDING |
| 59 | READY TO DISPATCH | 60 | ORDER DISPATCHED |
| 66 | ORDER CONFIRMED | 81 | ON HOLD |
| 142 | PROCESSING | 174 | ORDER DISCARD |
| 191 | RETURN GENERATED | 199 | ORDER REFUNDED |
| 209 | DOCTOR ASSIGNED | 215 | DOCTOR CALL ATTEMPTED |
| 216 | DOCTOR ORDER ON HOLD | 217 | ASSIGNED TO DELIVERY PARTNER |
| 220 | INVOICE CREATED | 221 | PACKAGE CREATED |
| 233 | WAREHOUSE ASSIGNED | 244 | Checker Assigned |
| 245 | Picker Assigned | 275 | OUT FOR DELIVERY |
| 277 | BOX_ASSIGNED | 278 | RACK_ASSIGNED |
| 284 | DELIVERY FAILED | 289 | AWB STICKER PRINTED |
| 293 | ORDER VERIFIED | 312 | SCRAPPED |
| 317 | DR ORDER CONFIRMED | 330 | ORDER FULFILLED |
| 340 | CUSTOMER MODIFICATION REQUESTED | 452 | PARTIALLY DIGITIZED |
| 464 | PAYMENT COMPLETED | 590 | PROBLEM_SOLVER_ASSIGNED |

## Query safety
- Read-only by default; use `LIMIT`, explicit columns, and indexed filters.
- Never `SELECT *` on tables with PII; mask identifiers in outputs.
- Writes/migrations: approval + rollback plan required.

## Glossary
- **ATC** — add to cart · **CLM** — customer lifecycle management · **OMS** — order management service
- **Substitution** — suggesting an alternative product · **Consider/Exclusion flag** — controls whether a product is eligible as a substitute
- **RAAP / feed** — product feed pipeline to ad platforms
