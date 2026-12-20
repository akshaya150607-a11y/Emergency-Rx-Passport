# EmergencyRx Passport

**Universal Medical Identity & Emergency Support System**  
*Road Safety Hackathon — IIT Chennai 2027*

> **Status:** Concept Proposal & Prototype Architecture. Proposed pilots, supplier quotes, and institutional partnerships are subject to approval and verification.

## Table of Contents
- [Overview](#overview)
- [Core Innovations](#core-innovations)
- [Proof-of-Concept & Demo Flow](#proof-of-concept--demo-flow)
- [Security, Privacy & Safety Guardrails](#security-privacy--safety-guardrails)
- [Phased Scalability (India)](#phased-scalability-india)
- [Feasibility, Cost & Pilot Metrics](#feasibility-cost--pilot-metrics)
- [Submission Assets](#submission-assets)
- [References](#references)

## Overview

**EmergencyRx Passport** is a low-connectivity medical identity and emergency-support concept designed around a single question:

> *"What if a stranger could help us share the right medical information when we cannot explain it ourselves?"*

In road crashes and acute health events, the critical bottleneck is often not unconsciousness alone—it is **delayed access to verified, context-relevant medical facts** (allergies, active medications, chronic conditions, preferred language, and emergency contacts). While built with highway and commuter safety in mind, the same NFC/QR passport supports conscious patients, elderly individuals, pregnant women, children, and people managing long-term conditions.

## Core Innovations

### A. Offline NFC + Visible/QR Fallback
* **Minimal Tag Payload:** Stores a compact, pre-written emergency summary on a passive NFC tag (identifier/name, critical allergy warnings, key conditions, emergency contact, and version/date) so a compatible NFC phone can read core facts with mobile data turned off.
* **Resilient Backup:** Printed QR and visible emergency ID fields remain usable if an NFC-capable reader is unavailable.
* **Explicit Scope Limit:** Passive NFC does **not** store or download a full EHR offline; cloud sync, new records, and tag rewrites require connectivity.

### B. AI-Assisted Clinician Summary (Human-in-the-Loop)
* Surfaces high-risk flags (such as drug allergies, diabetes, and current regimens) alongside provenance and last-updated timestamps.
* Designed to accelerate triage organization—**not** to diagnose or prescribe—requiring clinician verification of identity, allergies, and medications.
* Supports a deterministic, rule-based warning fallback offline when network or on-device AI capabilities are unavailable.

### C. Consent-Based SOS, Family Alert & Location Escalation
1. **Trigger:** User or permitted helper initiates an SOS/emergency alert.
2. **Locate:** Captures best available GPS/network coordinates.
3. **Notify / Queue:** Sends a consent-based SMS/data alert with location and summary to chosen family contacts; if no signal is present, queues the alert for transmission once connectivity returns.
4. **Escalate:** Prompts calling **112** (and supports approved government/dispatch routing only where formally authorized and tested).

## Proof-of-Concept & Demo Flow

| Demo Step | Flow Demonstrated | Verification Focus |
| :--- | :--- | :--- |
| **1. Create** | Register a dummy/volunteer profile (contacts, allergies, meds) and write a minimal NFC payload. | Schema compactness & consent capture. |
| **2. Tap Offline** | Disable mobile data, tap an NFC phone on the card, and display the offline summary. | Zero-network readability & QR fallback. |
| **3. Alert** | Trigger test SOS and show consent-based family alert + sample location + 112 option. | Queueing behavior when signal drops. |
| **4. Update** | Edit cloud profile, increment version date, and demonstrate NFC rewrite requirement. | Online/offline consistency awareness. |

## Security, Privacy & Safety Guardrails
* Encrypt cloud records and enforce role-based access controls.
* Maintain audit logs of profile views and edits with explicit user consent.
* Apply data minimization on NFC tags; support card revocation, replacement, and synthetic/dummy test data prior to any clinical pilot.

## Phased Scalability (India)
* **Phase 1 — Raichur (Pilot):** Validate with willing local hospitals/clinics, pharmacies, and proposed RTO outreach across volunteers, drivers, elderly residents, and families.
* **Phase 2 — Karnataka (District Expansion):** Expand via healthcare facilities, colleges, employers, localized UI translations, and tested referral/alert workflows with authorized agencies.
* **Phase 3 — Pan-India (Interoperability):** Pursue standards-based, consent-led alignment with ABDM/ABHA, insurers, public programs, and state-approved dispatch channels.

*Note: RTO, hospitals, 108 services, ABDM/ABHA, and insurers listed above are proposed partnership routes—not confirmed partners.*

## Feasibility, Cost & Pilot Metrics
* **Unit Cost Assumption:** ~₹15 per card + NFC tag in bulk (planning assumption only; requires vendor quotes, durability testing, and replacement modeling).
* **Illustrative Scale Milestones:** `1,000` pilot users → `1 lakh` across districts → `1 crore` via state/national partners.
* **Funding Routes (Post-Validation):** CSR grants, hospital sponsorships, employer/campus programs, and public procurement.
* **Scorecard KPIs:** Cards issued, offline tap success rate, profile update rate, alert delivery rate, time-to-key-info, and responder/user comprehension.

## Submission Assets
* **Pitch Deck:** `[Add link or relative path to your .pptx file]`
* **Demo Video:** `[Add link to MP4 / YouTube / Drive demo showing Data ON → OFF → Restored]`
* **Team:** `[Add Team Member Names & Roles]`

## References
* [Android Developers — NFC Tag Documentation](https://developer.android.com/develop/connectivity/nfc)
* Ministry of Home Affairs — ERSS-112
* PIB / ABDM — Consent and Interoperability Guidance
