# Starlink Global Satellite Internet Management System

**Software Construction & Development — Case Study**
Academic Year 2025–2026

> Presented by:
> Muhammad Abdullah Khan (4747) · Muhammad Usman (4763) · Muhammad Zayam (4765)

---

## Overview

This case study designs a unified software platform for Starlink's global satellite internet operations. The existing infrastructure is fragmented across disconnected tools, legacy codebases, and manual workflows that cannot support Starlink's scale or future ambitions. The proposed system brings all critical operations under one well-architected platform, applying SOLID principles and proven design patterns throughout.

---

## Problem Statement

Starlink currently operates with:

- Satellite telemetry, billing, device activation, and network routing handled by separate, poorly integrated systems
- No real-time visibility across the satellite constellation from a single view
- Security vulnerabilities from tightly coupled legacy modules built before modern auth standards
- A subscription system unable to handle tiered pricing, enterprise contracts, or real-time throttling
- Manual reconciliation workflows taking up to a full business day

---

## Proposed System Modules

| # | Module | Responsibility |
|---|--------|---------------|
| 1 | Authentication | Registration, login, MFA, session management |
| 2 | User Management | Profiles, roles, account CRUD |
| 3 | Subscription Management | Plan lifecycle, upgrades, cancellations |
| 4 | Satellite Monitoring | Real-time telemetry, health alerts |
| 5 | Network Routing | Traffic routing via dynamic strategy selection |
| 6 | Billing | Invoice generation, payments, refunds |
| 7 | Notification | Email, SMS, push delivery |
| 8 | Analytics | Usage reports, dashboards, enterprise data |
| 9 | Customer Support | Ticket lifecycle, agent console |
| 10 | AI Optimization | ML-driven traffic and routing optimization |

---

## SOLID Principles Applied

**Single Responsibility (SRP)**
Each class owns exactly one concern. `AuthenticationService`, `BillingService`, `NotificationService`, and `SatelliteHealthMonitor` are separate — a change in the payment gateway never touches authentication code.

**Open/Closed (OCP)**
The `NetworkRouter` depends on a `RoutingStrategy` interface. New routing algorithms are added as new classes without modifying the router. The same pattern applies to payment processors and notification channels.

**Liskov Substitution (LSP)**
`Customer`, `Administrator`, and `NetworkEngineer` all extend `User`. Any module that accepts a `User` reference works correctly regardless of which subtype it receives.

**Interface Segregation (ISP)**
Instead of one fat `IUser` interface, the system defines focused interfaces: `IBillable`, `INotifiable`, `ISupportable` — each consumed only by the module that needs it.

**Dependency Inversion (DIP)**
High-level modules depend on abstractions, not implementations. The `BillingService` depends on `IPaymentProcessor`, not on Stripe or PayPal directly.

---

## Design Patterns Used

- **Strategy** — Swappable routing algorithms in the Network Routing Module
- **Observer** — Event-driven notification dispatch across modules
- **Factory** — User and subscription object creation
- **Adapter** — Legacy system integration without modifying existing code
- **Decorator** — Layered service tier capabilities on top of base subscriptions
- **Singleton** — Centralized configuration and logging services
- **Repository** — Data access abstraction across all modules

---

## Key Requirements

### Functional (selected)
- Secure user registration and MFA-backed authentication
- Real-time satellite telemetry collection and alerting
- Automated billing, invoice generation, and payment retries
- AI-based network optimization with autonomous routing adjustments
- Role-based access control across all system features

### Non-Functional
| Attribute | Target |
|-----------|--------|
| Scalability | 50M+ active users, horizontal scaling |
| Availability | 99.99% uptime for core services |
| Performance | <200ms reads, <500ms writes |
| Security | TLS 1.3 in transit, AES-256 at rest |
| Maintainability | >85% test coverage per module |
| Compliance | GDPR, CCPA, telecom regulations |

---

## Repository Contents

```
├── Starlink_SCD_Case_Study.docx      # Full written case study
├── Starlink_SCD_Presentation.pptx    # Slide deck
└── README.md                         # This file
```

---

## Course

Software Construction & Development
University-Level Course · Academic Year 2025–2026
