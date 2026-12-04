# HL7 International: Break the Code

Executive portfolio documenting hands-on healthcare interoperability engineering, clinical data modeling, and patient-facing SMART on FHIR application development completed through the **HL7 International Break the Code** cohort.

## Core Technical Competencies

* **Clinical Data Modeling & Terminologies:** Authoring and validating FHIR R4/R5 resources (`Patient`, `Observation`, `AllergyIntolerance`, `Condition`, `MedicationRequest`, `ServiceRequest`) bound to LOINC, SNOMED CT, RxNorm, and UCUM.
* **RESTful Interoperability & Reference Integrity:** Executing `GET`, `POST`, `PUT`, and `DELETE` workflows against HAPI FHIR servers while enforcing cardinality rules (`0..1`, `1..1`, `0..*`) and relational resource references.
* **SMART on FHIR Authorization & Governance:** Configuring OAuth 2.0, OpenID Connect (OIDC), PKCE (`S256`), least-privilege `patient/*.rs` scopes, and HIPAA-aligned SMART Health Links (SHL).
* **Patient-Facing Application Architecture:** Designing and deploying a standalone SMART on FHIR R4 emergency transfer summary app hosted on GitHub Pages.

---

## Cohort Build Progression

| Build Module | Focus Domain | Key Artifacts | Status |
| :--- | :--- | :--- | :--- |
| **Week 1–2** | Foundations & Healthcare Interoperability Landscape | Environment setup, standard organizational models | Complete |
| [**Week 3: Resource Modeling**](./week-03-resource-modeling/) | R5 Schemas, Cardinality & Terminology Mapping | `patient-001.json`, `a1c-001.json` | Complete |
| [**Week 4: API Interactions**](./week-04-api-interactions/) | RESTful Operations & HAPI Server Integration | Swagger/Postman payloads, API transaction logs | Complete |
| [**Week 5: SMART Authorization**](./week-05-smart-authorization/) | OAuth 2.0, OIDC, PKCE (`S256`) & Least-Privilege Scopes | `README.md`, `smart-launch-config.json` | Complete |
| [**Week 6: Policy & SHL Governance**](./week-06-policy-and-shl-governance/) | HIPAA Privacy, Consent & SMART Health Links (SHL) | `README.md` | Complete |
| [**Week 7: Rural Handoff Architecture**](./week-07-rural-handoff-architecture/) | SMART on FHIR R4 App Fork, GitHub Pages & Clinical Mapping | [`fch98/rural-hub-emergency-handoff`](https://github.com/fch98/rural-hub-emergency-handoff) · [Live App](https://fch98.github.io/rural-hub-emergency-handoff/) | Complete |
| [**Week 8: SMART Launch Validation**](./week-08-smart-app-launch-validation/) | Standalone OAuth 2.0 Sandbox Launch, SHL QR Verification & UX Review | `README.md` · [Live App](https://fch98.github.io/rural-hub-emergency-handoff/) | Complete |

---

## Directory Architecture

```text
hl7-break-the-code/
├── README.md                              # Executive overview and technical competency summary
├── week-03-resource-modeling/             # FHIR R5 Patient & Observation JSON schemas
│   ├── patient-001.json
│   ├── a1c-001.json
│   └── README.md
├── week-04-api-interactions/              # HAPI FHIR REST API execution scripts & logs
├── week-05-smart-authorization/           # SMART on FHIR OAuth 2.0, PKCE & scope configuration
│   ├── smart-launch-config.json
│   └── README.md
├── week-06-policy-and-shl-governance/     # HIPAA governance & SMART Health Link architecture
│   └── README.md
├── week-07-rural-handoff-architecture/    # Rural-to-Hub Emergency Transfer app design & live deployment
│    └── README.md
├── week-08-smart-app-launch-validation/   # Standalone OAuth 2.0 sandbox validation & UX review
    └── README.md
