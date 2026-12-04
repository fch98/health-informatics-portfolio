# Week 9: Vibe Coding an International Patient Summary (IPS) & SMART Health Link Handoff App

**Cohort:** HL7 International *Break the Code* (Inaugural Cohort)  
**Focus Area:** AI-Assisted Application Refinement ("Vibe Coding"), Targeted FHIR R4 `Observation` Queries, Clinical Data Hygiene, & End-to-End SMART Health Link (SHL) Verification  
**Live Deployment:** [Rural-to-Hub Emergency Transfer Summary](https://fch98.github.io/rural-hub-emergency-handoff/)  
**Application Repository:** [`fch98/rural-hub-emergency-handoff`](https://github.com/fch98/rural-hub-emergency-handoff)

---

## 1. Executive Summary

In Week 9, I iteratively enhanced my patient-authorized SMART on FHIR web application (**Rural-to-Hub Emergency Transfer Summary**) through AI-assisted "vibe coding" while preserving the existing OAuth 2.0 / OpenID Connect authorization flow (`launch.html` and `FHIR.oauth2.ready()`) and 256-bit encrypted SMART Health Link (SHL) QR generation. 

Rather than treating raw FHIR R4 sandbox resources as ready for bedside display, this sprint focused on **clinical usability during rural-to-hub emergency transfers**: querying priority vitals and lipid markers by exact LOINC codes, parsing multi-component observations (such as systolic/diastolic blood pressure), surfacing high-alert medications and allergies in an emergency safety banner, and filtering out administrative or social-survey noise. Finally, I validated end-to-end interoperability by scanning the generated QR code on a mobile device and confirming ingestion in The Commons Project's public SHL Viewer (`viewer.tcpdev.org`).

---

## 2. Technical & Clinical Enhancements Implemented

### A. Targeted LOINC Queries & Multi-Component Observation Parsing
In the initial prototype, a generic `Observation?patient={id}&_count=20` query risked omitting key vitals or lipid results when a patient had extensive longitudinal records, and multi-component panels lacked component-level parsing. In Week 9, I added a dedicated `searchByCode()` query sorted by `-date` alongside a structured **Key Vitals & Lipid Panel** card:

| Clinical Metric | LOINC Code(s) | FHIR R4 Parsing Logic | Verified Sandbox Output (Test Patient) |
| :--- | :--- | :--- | :--- |
| **Body Height** | `8302-2` | `valueQuantity.value` + UCUM unit | `175.4 cm` |
| **Blood Pressure** | `85354-9`, `55284-4` | Extracts `component[]` (`8480-6` Systolic / `8462-4` Diastolic) | `100/80 mmHg` |
| **HDL Cholesterol** | `2085-9` | `valueQuantity.value` + `mg/dL` | `61.9 mg/dL` |
| **LDL Cholesterol** | `18262-6`, `2089-1`, `13457-7` | `valueQuantity.value` + `mg/dL` | `79.1 mg/dL` |

### B. Emergency Transfer Safety Highlights Banner
To prevent receiving emergency and specialty teams from hunting through unprioritized lists during a time-critical transfer, I designed a top-level **Emergency Transfer Safety Highlights** card that dynamically evaluates any signed-in patient's record:
* **Allergies & Adverse Reactions:** Deduplicates `AllergyIntolerance` entries or explicitly displays `"No known allergies recorded in sandbox"` so absence of data is never ambiguous.
* **High-Alert Medications:** Scans `MedicationRequest` resources for high-risk emergency classes (anticoagulants, antiplatelets, thrombolytics, nitrates, beta-blockers, insulin) and surfaces unique active agents (e.g., *Nitroglycerin*, *Clopidogrel*, *Aspirin 81 MG*, *Alteplase*, *Prasugrel*, *Metoprolol*).
* **Priority Clinical Conditions:** Filters out non-clinical administrative or social findings to spotlight acute and chronic diagnoses (e.g., *Acute ST segment elevation myocardial infarction*, *Myocardial infarction*, *Ischemic heart disease*).

### C. Clinical Data Hygiene & Human-Readable Formatting
Testing against Synthea-generated FHIR R4 sandbox records revealed common real-world interoperability artifacts that degrade clinical readability. I implemented targeted client-side transformations to resolve them:
* **Deduplication:** Consolidated repeated `Condition`, `MedicationRequest`, and `Immunization` entries across historical encounters into clean, unique lists.
* **Noise Filtering:** Excluded administrative statuses (e.g., `"Medication review due (situation)"`, employment/housing findings) and multi-question social determinant survey panels (`PRAPARE`) from clinical problem and lab lists.
* **Plain-English Dates & Units:** Converted ISO-8601 birth dates (e.g., `1963-07-16`) into plain-English format (`July 16, 1963 • 63 years old`) and stripped raw UCUM curly-brace annotations (such as `{score}` and `{#}`) from observation units.

---

## 3. End-to-End SMART Health Link (SHL) Verification

To verify cross-platform interoperability beyond the local browser UI:
1. Authenticated against the SMART R4 Sandbox (`launch.r4.smarthealthit.org`) via GitHub Pages (`https://fch98.github.io/rural-hub-emergency-handoff/`).
2. Generated a FHIR R4 `Bundle` (`type: "document"`) anchored by an International Patient Summary `Composition` (`LOINC 60591-5`) containing structured sections for **Problems** (`11450-4`), **Allergies** (`48765-2`), **Medications** (`10160-0`), **Immunizations** (`11369-6`), and **Results** (`30954-2`).
3. Encrypted the payload client-side using **JOSE (`A256GCM`)**, hosted the ciphertext on the public SHL demo server (`api.vaxx.link`), and rendered an `shlink:/` QR code.
4. Scanned the QR code using a mobile device, confirming successful decryption and attribution (`Summary prepared by: Rural-to-Hub Emergency Handoff App`) inside **The Commons Project SHL Viewer** (`viewer.tcpdev.org`).

---

## 4. Key Health Informatics Takeaways

* **Standards Compliance vs. Clinical Usability:** Comparing my application's filtered UI against the raw IPS `Bundle` rendered in `viewer.tcpdev.org` highlighted an essential informatics distinction—while the underlying FHIR `Bundle` must preserve complete, faithful clinical data for downstream systems, point-of-care interfaces require thoughtful filtering, deduplication, and visual hierarchy to prevent alert fatigue.
* **Separation of Live App & Portfolio Documentation:** Maintaining the live GitHub Pages deployment in its dedicated repository (`fch98/rural-hub-emergency-handoff`) while documenting weekly architecture and clinical validation in `fch98/health-informatics-portfolio` preserves clean OAuth redirect URIs and mirrors production software engineering practices.
