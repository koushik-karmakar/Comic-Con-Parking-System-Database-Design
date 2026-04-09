# Comic-Con India 2026 — Parking Management System

Database design assignment for Web Dev Cohort 2026.

---

## ER Diagram

![Comic-Con Parking System ER Diagram](https://res.cloudinary.com/db7qmdfr2/image/upload/v1775755398/diagram-export-4-9-2026-10_52_17-PM_mohcsj.png)

---

## What This Models

A multi-zone parking facility for Comic-Con India where thousands of visitors arrive across multiple days using bikes, cars, SUVs, cabs and EVs. The system tracks vehicle entry and exit, spot allocation, reserved access categories, parking sessions, tickets and payments.

---

## Tables

| Table | Purpose |
|---|---|
| `vehicle_categories` | Bike, Car, SUV, Cab, EV with hourly rates |
| `vehicles` | Every vehicle that enters, reused across sessions |
| `access_categories` | VIP, Exhibitor, Staff, Cosplayer, General |
| `vehicle_access` | Maps vehicles to their access types |
| `parking_zones` | Zone A, B, C across floor levels |
| `spot_categories` | General, EV Charging, VIP Reserved, Exhibitor |
| `parking_spots` | Physical spots like A-023, C-004 |
| `spot_access_requirements` | Which access is needed for which spot type |
| `parking_tickets` | Issued on entry, one per session |
| `parking_sessions` | Entry and exit timestamps, the core table |
| `payment_records` | Fee, payment method and status |
| `spot_availability_log` | Audit trail of every spot status change |

---

## Key Design Decisions

- One vehicle can have multiple sessions across event days
- One parking spot can be reused across many sessions
- Exit time is `null` while the vehicle is still inside
- Tickets and sessions are separate — tickets are the physical proof, sessions track the time
- Payment is decoupled from the session so failed or pending payments can be tracked independently
- Junction tables handle many-to-many relationships cleanly (vehicle access, spot access requirements)

---

## Tools Used

- [Eraser.io](https://eraser.io) — for designing the ER diagram
