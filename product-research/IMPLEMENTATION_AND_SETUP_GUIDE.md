# FMX — Implementation & Setup Guide

## 1. Implementation Phases
1. **Site & Calendar Architecture:** Configure Buildings, Rooms/Resources, Request Types (Maintenance, Planned Maintenance, Schedule/Event, Technology, Transportation), and Custom Fields.
2. **Workflow & Approval Routing:** Define auto-assignment rules by building/request type, approval chains for events/capital requests, and email/SMS notifications.
3. **Data Import:** Import Buildings, Equipment/Assets, Inventory Parts, PM Schedules, and Users (with SSO/SAML/Google/Microsoft).
4. **API Integration:** Review tenant-specific docs at `https://<subdomain>.gofmx.com/api/docs`, authenticate via HTTP Basic/API credentials, and connect BAS/HVAC (e.g., for event-driven HVAC scheduling) or ERP.
5. **Training & Go-Live:** Train requesters, approvers, and technicians; roll out calendar + maintenance portals.

## Verified Sources
- https://help.gofmx.com/hc/en-us/articles/14219252560269-Understanding-FMX-s-REST-API