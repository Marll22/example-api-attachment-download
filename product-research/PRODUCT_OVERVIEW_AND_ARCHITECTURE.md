# FMX (Facilities Management eXpress) — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/example-api-attachment-download`
**Category:** Cloud CMMS & Facilities / Event Scheduling Platform
**Primary Industries:** K-12 & Higher Education, Local Government, Commercial Real Estate, Manufacturing, Faith/Nonprofit

## 1. Core Architecture & Data Model
FMX unifies **Facilities Maintenance (CMMS)** with **Schedule/Event Requests** (rooms, gyms, vehicles, equipment) on a single shared calendar-centric platform—making it especially popular in schools and municipalities where maintenance directly supports facility reservations.

### Primary Entities
- **Maintenance Requests & Work Orders:** Custom request forms, approval routing, priority/SLA tracking, technician assignment, time/cost/parts logging, and file attachments.
- **Planned Maintenance (PM):** Calendar-based and meter-based recurring schedules.
- **Schedule Requests (Events/Spaces):** Room/facility booking with automatic setup/teardown/HVAC/custodial maintenance tasks.
- **Equipment/Assets & Buildings/Locations:** Hierarchical buildings, rooms, equipment, and fleet vehicles.
- **Inventory & Fleet:** Parts stock levels, fuel/mileage/fleet maintenance tracking.

## 2. Standout Differentiators for Nuvolo Bot to Study
1. **Unified Calendar for Maintenance + Facility Reservations:** Linking room/event bookings directly to HVAC/custodial work orders avoids conflicts and automates setup tasks.
2. **Tenant-Specific Live API Docs:** Every customer tenant hosts its own interactive API documentation at `https://<subdomain>.gofmx.com/api/docs` reflecting that tenant's exact custom fields.

## Verified Sources
- https://help.gofmx.com/hc/en-us/articles/14219252560269-Understanding-FMX-s-REST-API