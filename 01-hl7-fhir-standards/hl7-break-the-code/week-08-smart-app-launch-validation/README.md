# Week 8: Standalone SMART on FHIR Launch Validation & Patient UX Review

## Executive Summary
Completed end-to-end validation of the standalone patient-facing SMART on FHIR R4 starter application ([`fch98/rural-hub-emergency-handoff`](https://github.com/fch98/rural-hub-emergency-handoff)) against the SMART Health IT R4 Sandbox. Verified the OAuth 2.0 / OIDC authorization flow, scope consent, access token exchange, live FHIR clinical resource rendering, and built-in SMART Health Link (SHL) QR code generation, and completed a patient-perspective usability review.

* **Live Deployed Application:** [Rural-to-Hub Emergency Handoff App](https://fch98.github.io/rural-hub-emergency-handoff/)
* **FHIR Sandbox Endpoint:** `https://launch.smarthealthit.org/v/r4/fhir`
* **Launch Profile:** Standalone Patient Launch (`Launch Option 3`)

---

## 1. End-to-End Standalone Launch & Sandbox Verification

| Verification Step | Technical Mechanism | Observed Result |
| :--- | :--- | :--- |
| **1. Authorization Launch (`launch.html`)** | Executed `FHIR.oauth2.authorize` with `client_id: my_web_app`, `response_type: code`, and read scopes (`launch/patient`, `openid`, `fhirUser`, `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read`). | Redirected successfully to the SMART Launcher patient login and scope approval screen. |
| **2. Patient Consent & Token Exchange** | Logged in as sandbox test patient (*Bret Abdul Hayes*, DOB `1963-07-16`), approved requested read scopes, and completed token exchange via `FHIR.oauth2.ready()`. | Issued bearer `access_token` and redirected back to `index.html`. |
| **3. FHIR Resource Rendering (`index.html`)** | Queried the R4 sandbox server using `client.patient.read()` and clinical resource endpoints. | Rendered patient demographics alongside `Condition` (Problems), `AllergyIntolerance`, `MedicationRequest`, `Immunization`, and `Observation` (Results). |
| **4. SMART Health Link (SHL) Generation** | Triggered the built-in **Create health link** control on the rendered patient summary. | Hosted the encrypted summary on the public SHL demo server (`viewer.tcpdev.org/shlink.html#shlink:/...`) and generated a scannable QR code. |

---

## 2. Patient-Perspective UX Review (Week 8 Task 2 & Task 3)

Reviewing the rendered sandbox output from a patient and emergency-transfer perspective identified key usability and clinical prioritization gaps:

* **Placement & Clinical Prioritization:** High-risk conditions (*Acute ST segment elevation myocardial infarction*, *Cerebrovascular accident*) and `AllergyIntolerance` appear below or mixed within unprioritized lists containing non-clinical social/employment findings (*Full-time employment*, *Limited social contact*) and duplicate medication entries.
* **Date & Value Readability:** Birth dates display in raw ISO format (`1963-07-16`) rather than plain English (`July 16, 1963`), and lab observations display unflagged raw numeric strings.
* **Target Improvement Statement:**
  > *"I’d like the app to surface critical allergies, high-alert medications, and urgent diagnoses at the top of the screen in plain, readable language so a patient or receiving care team can immediately review life-saving information during an emergency transfer."*
