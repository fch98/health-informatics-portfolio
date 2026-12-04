# Week 7: Rural-to-Hub Emergency Transfer & Specialist Handoff Architecture

## Live Application & Starter Fork
- **Forked Application Repository:** [fch98/rural-hub-emergency-handoff](https://github.com/fch98/rural-hub-emergency-handoff) (forked from `samoanGuy7/Smart-App`)
- **Live GitHub Pages Endpoint:** `https://fch98.github.io/rural-hub-emergency-handoff/`
- **Static Hosting Health Check:** `https://fch98.github.io/rural-hub-emergency-handoff/health.html`

---

## App Purpose Statement 
> My app helps rural patients and accompanying family caregivers prevent blind emergency transfers by bringing verified identity, baseline vitals and cardiac labs, critical allergies, active conditions, blood thinners, and required receiving hub specialists together into one mobile-ready SMART Health Link summary.

---

## Clinical Data & FHIR R4 Resource Mapping 

| Screen Section | Information Displayed | FHIR R4 Resource | Key Elements & Terminologies |
| :--- | :--- | :--- | :--- |
| **1. Patient Identity** | Full name, DOB, sex, rural origin ZIP | `Patient` | `name`, `birthDate`, `gender`, `address.postalCode` |
| **2. Vitals & Cardiac Labs** | Height, Blood Pressure, HDL, LDL + timestamps | `Observation` | LOINC (`8302-2`, `85354-9`, `2085-9`, `2089-1`), `effectiveDateTime` |
| **3. Critical Allergies** | Drug/contrast allergies, severity, reaction | `AllergyIntolerance` | `code`, `criticality` (`high`), `reaction.manifestation` |
| **4. Active Conditions** | Congestive Heart Failure & chronic diagnoses | `Condition` | SNOMED CT `code`, `clinicalStatus` (`active`) |
| **5. Blood Thinners & Meds** | Active anticoagulants & cardiac medications | `MedicationRequest` | RxNorm `medicationCodeableConcept`, `status` (`active`) |
| **6. Hub Specialist Triage** | Required receiving specialists (e.g., Cardiology) | `ServiceRequest` | SNOMED CT specialty `performerType`, `priority` (`stat`) |

---

## First Version Screen Wireframe & Scope

```text
+-----------------------------------------------------------------------+
|  RURAL-TO-HUB EMERGENCY TRANSFER SUMMARY                              |
|  Patient: [Name] | DOB: [YYYY-MM-DD] | Sex: [Sex] | Rural ZIP: [ZIP]  |
+-----------------------------------------------------------------------+
|  [!] TOP PRIORITY SAFETY BANNER                                       |
|  - Critical Allergies (AllergyIntolerance): High-criticality reactions  |
|  - Active Blood Thinners (MedicationRequest): Anticoagulant alerts    |
+-----------------------------------------------------------------------+
|  CLINICAL SNAPSHOT                                                    |
|  - Active Conditions (Condition): SNOMED CT active diagnoses          |
|  - Baseline Vitals & Labs (Observation): Height, BP, HDL, LDL + dates |
+-----------------------------------------------------------------------+
|  RECEIVING HUB HANDOFF                                                |
|  - Required Specialists (ServiceRequest): STAT Cardiology / Trauma    |
|  - [ Generate SMART Health Link QR ]                                  |
+-----------------------------------------------------------------------+
