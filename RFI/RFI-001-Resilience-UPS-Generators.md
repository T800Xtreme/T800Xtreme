# RFI-001 — Resilience Requirements (UPS & Generators)

**Project:** [Project Name]
**Submitted by:** [Contractor / Consultant Name]
**Submitted to:** [Client Name]
**Date:** 2026-03-26
**RFI Reference:** RFI-001
**Subject:** Clarification of Resilience Requirements — UPS & Generator Provision

---

## Purpose

Prior to commencing design and procurement activities, the following clarifications are required to establish the resilience strategy for power continuity. Your responses will directly inform the electrical infrastructure design, equipment selection, and system architecture.

Please respond to each question individually. Where a question references a standard or tier classification, please confirm the applicable level or provide the equivalent specification.

---

## Section 1 — Criticality & Availability Targets

**RFI-001-Q01**
What is the required system availability target (e.g., 99.9%, 99.99%, 99.999%) for the critical loads identified within this project?

**RFI-001-Q02**
Is a formal resilience tier classification required (e.g., Uptime Institute Tier I–IV, or equivalent)? If so, please confirm the target tier and any certification obligations.

**RFI-001-Q03**
Please identify and categorise all loads by criticality:
- **Critical (A):** Cannot tolerate any power interruption (e.g., life safety, IT/data systems)
- **Essential (B):** Can tolerate a brief interruption (up to transfer time, typically <10s)
- **Non-essential (C):** Can be shed during a resilience event

Please provide, or confirm, a load schedule or load list that distinguishes these categories.

---

## Section 2 — UPS Requirements

**RFI-001-Q04**
What is the required UPS battery autonomy (runtime on battery alone, without generator support) for critical loads? Please specify in minutes (e.g., 5 min, 10 min, 30 min, 60 min).

**RFI-001-Q05**
Is a redundant UPS topology required? If so, please confirm the required configuration:
- N (single UPS, no redundancy)
- N+1 (one UPS module redundant)
- 2N (fully duplicated, dual-bus)
- Other (please specify)

**RFI-001-Q06**
Are there any constraints or preferences on UPS technology type?
- Double-conversion (online)
- Line-interactive
- Modular/scalable UPS
- Other (please specify)

**RFI-001-Q07**
Is a static bypass or maintenance bypass required? If a maintenance bypass is required, should it be manual or motorised?

**RFI-001-Q08**
Are there any harmonic distortion limits (THDi) specified for the UPS, or applicable to the facility supply? Please provide the relevant standard or threshold if known.

**RFI-001-Q09**
What battery chemistry is preferred or mandated?
- VRLA (sealed lead-acid)
- Lithium-ion (Li-ion)
- Nickel-cadmium (Ni-Cd)
- No preference — performance specification only

---

## Section 3 — Generator Requirements

**RFI-001-Q10**
What is the required generator run time (fuel autonomy) without resupply? Please specify in hours (e.g., 8 h, 24 h, 48 h, 72 h).

**RFI-001-Q11**
Is generator redundancy required? If so, please confirm the required configuration:
- N (single generator)
- N+1 (one generator redundant)
- 2N (fully duplicated sets)
- Other (please specify)

**RFI-001-Q12**
Is there a preference or requirement for fuel type?
- Diesel (HVO-compatible preferred?)
- Natural gas / piped mains gas
- Dual-fuel (diesel + gas)
- Other (please specify)

**RFI-001-Q13**
Are there any site constraints or planning conditions that limit:
- Generator noise output (dB(A) at boundary)?
- Exhaust emissions (NOx, particulate matter)?
- Fuel storage tank capacity (fire regulations, Environment Agency permit thresholds)?
- Physical footprint or installation location?

**RFI-001-Q14**
What is the maximum acceptable transfer time from mains failure to generator power being available at the load (excluding UPS bridge time)? Typically 10–15 seconds — please confirm or specify.

**RFI-001-Q15**
Is automatic mains failure (AMF) detection and automatic transfer switching (ATS) required? If so, is a manual paralleling facility also required (e.g., for load testing or planned maintenance)?

**RFI-001-Q16**
Is the ability to parallel generators with each other, or with the mains supply, a requirement? If so, please confirm:
- Load sharing across multiple sets
- Peak-lopping / grid export capability
- Island mode only

---

## Section 4 — Monitoring, Testing & Maintenance

**RFI-001-Q17**
Is a Building Management System (BMS) or centralised power monitoring system in scope? If so, what data points are required to be reported (e.g., UPS state, battery health, generator run hours, fuel level, ATS position)?

**RFI-001-Q018**
What are the client's requirements for periodic testing of the resilience system?
- Weekly/monthly automatic no-load self-test
- Periodic full-load transfer test (frequency?)
- Witnessed testing by the client or an independent party

**RFI-001-Q19**
Are there requirements for remote monitoring or remote alerting (SMS/email/SCADA) for resilience plant alarms?

**RFI-001-Q20**
Are there maintenance contract or spares-holding requirements that should be considered at the design stage (e.g., critical spares on-site, 24/7 response SLA)?

---

## Section 5 — Utility Supply & Interface

**RFI-001-Q21**
Is a second independent mains utility feed (dual-diverse supply) available, or required? If available, please confirm the supply characteristics (voltage, fault level, point of common coupling).

**RFI-001-Q22**
Are there any network operator or DNO/DSO restrictions on the use of standby generators (e.g., prohibition of parallel operation, G99 connection agreement requirements)?

**RFI-001-Q23**
What is the current confirmed or anticipated maximum demand (kVA/kW) for the site/facility? Please include any known future growth projections and the timeframe.

---

## Section 6 — Future-Proofing & Sustainability

**RFI-001-Q24**
Is there a requirement or preference to accommodate future integration of on-site renewable generation (solar PV, wind) with the resilience system?

**RFI-001-Q025**
Is there a net-zero or carbon-reduction target that should influence equipment selection (e.g., preference for HVO-ready generators, Li-ion UPS, or battery energy storage systems (BESS) in place of or alongside traditional UPS)?

**RFI-001-Q26**
Are there provisions for electric vehicle (EV) charging infrastructure that could affect resilience load estimates or generator sizing?

---

## Response Required By

Please provide written responses to all questions by **[DATE]**. If any question cannot be answered at this stage, please indicate the expected date by which the information will be available.

Responses should be directed to: **[Contact Name / Email]**

---

*This RFI forms part of the project pre-construction information. Responses will be incorporated into the design basis and may be referenced in subsequent contract documentation.*
