# BriefReady Feasibility & Execution Report — Calculation & Modeling Assumptions

This document outlines the transparent assumptions used to compute provisional effort, budget scenarios, and delivery timelines in the sample report ([sample-briefready-feasibility-report.pdf](./sample-briefready-feasibility-report.pdf) and [sample-briefready-feasibility-report.md](./sample-briefready-feasibility-report.md)).

## 1. Sample Project Profile

- **Illustrative Client Request:** BrightSmile Dental Clinic Website (`WhatsApp` channel)
- **Original Client Text (Unmodified):**
  > "Hi! We need a modern, clean, user-friendly website for our dental clinic "BrightSmile Dental". We want patients to view our services, meet our 3 doctors, and book appointments online. Needs to be fast on mobile and look professional. Also need a contact page with Google Maps and WhatsApp chat button. Let's launch ASAP, ideally within 2 weeks. Let me know cost!"
- **Requirement Completeness Score:** `54 / 100` (Preliminary — budget, content/photos, booking mechanism, CMS expectations, and hosting are unresolved).

## 2. Rate, Team & Scaling Assumptions

- **Currency:** `USD ($)`
- **Blended Rate:** `$65 / hour` across UI/UX design, full-stack engineering, and QA verification.
- **Delivery Pod Size:** `2` contributors working in parallel where dependencies allow (e.g., UI Design + Architecture; Frontend + Backend).
- **Project Complexity Scale Factor:** `0.75x` (applied to baseline full-stack hours because a clinic website with third-party booking/Maps/WhatsApp embeds is simpler than an authenticated B2B portal or telemetry platform).
- **AI/ML Exclusion:** Client did not request AI features. Therefore, Component 6 (`AI / API Integration`) is `0 hours / $0`, avoiding unnecessary complexity and token costs.

## 3. Budget Scenario Formulas

Every scenario follows the exact formula:

$$\text{Total Estimated Cost} = \text{Direct Labor Cost} + \text{Contingency Allowance} + \text{Third-Party Setup Buffer}$$

| Scenario | Direct Hours | Labor (`hours × $65`) | Contingency | 3rd-Party Buffer | Total Provisional Estimate |
|---|---:|---:|---:|---:|---:|
| **Minimum Budget (Essential MVP)** | 75 hrs | $4,875 | $488 (10%) | $130 (2 hrs equiv.) | **$5,493** |
| **Recommended Budget (Complete Scope)** | 113 hrs | $7,345 | $1,102 (15%) | $260 (4 hrs equiv.) | **$8,707** |
| **Extended Budget (Scalability & Enhancements)** | 165 hrs | $10,725 | $2,145 (20%) | $455 (7 hrs equiv.) | **$13,325** |

### Excluded Costs
- Domain registration, SSL renewals, and monthly cloud hosting (`$0–$45/mo` direct to client).
- Paid third-party SaaS plans (e.g., Calendly/Practo/Dentrix booking seats, SMS reminders, Google Maps usage beyond free tier).
- Professional copywriting or photography if not supplied by BrightSmile Dental.
- Regional taxes (VAT/GST/sales tax).

## 4. Timeline Scenario Assumptions

- **Standard Workweek:** `5 working days = 1 calendar week`.
- **Optimistic Timeline:** Assumes all missing answers, doctor photos, copy, and API keys are supplied on Day 1, same-day client approvals, and parallel Phase 2/3 & 4/5 execution.
- **Realistic Timeline:** Uses critical-path parallel overlap (Design + Architecture; Frontend + Backend + Integrations) with 48-hour client review turnarounds.
- **Maximum Planning Timeline:** Accounts for late content/photography handoff, third-party booking API verification delays, and two full UAT revision rounds.
