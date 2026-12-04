# Week 9: Vibe Coding an International Patient Summary (IPS) & SMART Health Link Handoff App

**Cohort:** HL7 International *Break the Code*  
**Live Deployment:** [Rural-to-Hub Emergency Transfer Summary](https://fch98.github.io/rural-hub-emergency-handoff/)  
**Application Repository:** [`fch98/rural-hub-emergency-handoff`](https://github.com/fch98/rural-hub-emergency-handoff)

---

## 1. Executive Summary

In Week 9, I used AI-assisted "vibe coding" to refine my patient-authorized SMART on FHIR application (**Rural-to-Hub Emergency Transfer Summary**) while preserving the working OAuth 2.0 / OpenID Connect sandbox sign-in (`launch.html` and `FHIR.oauth2.ready()`) and 256-bit encrypted SMART Health Link (SHL) QR generator.

Because raw FHIR R4 sandbox records are cluttered with repeated entries and administrative notes, I defined the clinical requirements and guided iterative AI code updates in `index.html` to make the summary practical for a rural-to-hub emergency transfer. Specifically, the updated app queries key vitals and lipid results by LOINC code, unpacks multi-component blood pressure observations, highlights allergies, high-alert medications, and priority conditions in an emergency safety banner, and filters out non-clinical noise. I then verified end-to-end interoperability by scanning the generated QR code on a mobile device and confirming decryption in The Commons Project's SHL Viewer (`viewer.tcpdev.org`).

---

## 2. Technical & Clinical Enhancements

### A. Targeted LOINC Queries & Multi-Component Observation Parsing
Instead of relying only on a generic `Observation?patient={id}&_count=20` fetch where important measurements could be missed, I specified priority emergency metrics and integrated AI-generated LOINC queries sorted by `-date` into a **Key Vitals & Lipid Panel** card:

| Clinical Metric | LOINC Code(s) | FHIR R4 Parsing Logic | Verified Sandbox Output |
| :--- | :--- | :--- | :--- |
| **Body Height** | `8302-2` | Reads `valueQuantity.value` + UCUM unit | `175.4 cm` |
| **Blood Pressure** | `85354-9`, `55284-4` | Reads `component[]` (`8480-6` Systolic / `8462-4` Diastolic) | `100/80 mmHg` |
| **HDL Cholesterol** | `2085-9` | Reads `valueQuantity.value` + `mg/dL` | `61.9 mg/dL` |
| **LDL Cholesterol** | `18262-6`, `2089-1`, `13457-7` | Reads `valueQuantity.value` + `mg/dL` | `79.1 mg/dL` |

### B. Emergency Transfer Safety Highlights Banner
To help receiving emergency teams spot critical risks immediately, I designed the layout for an **Emergency Transfer Safety Highlights** card at the top of the page that evaluates the signed-in patient's record:
* **Allergies & Adverse Reactions:** Lists unique `AllergyIntolerance` entries or clearly displays `"No known allergies recorded in sandbox"`.
* **High-Alert Medications:** Checks `MedicationRequest` resources for high-risk emergency classes (anticoagulants, antiplatelets, thrombolytics, nitrates, beta-blockers, insulin) and lists active medications (such as *Nitroglycerin*, *Clopidogrel*, *Aspirin 81 MG*, *Alteplase*, *Prasugrel*, and *Metoprolol*).
* **Priority Clinical Conditions:** Filters out non-clinical findings to highlight acute and chronic diagnoses (such as *Acute ST segment elevation myocardial infarction*, *Myocardial infarction*, and *Ischemic heart disease*).

### C. Clinical Data Hygiene & Formatting
Testing against Synthea sandbox records revealed several data issues that hurt clinical readability. After spotting those artifacts during live testing, I directed updates to `index.html` to clean the data before rendering:
* **Deduplication:** Removed repeated `Condition`, `MedicationRequest`, and `Immunization` entries across past encounters.
* **Noise Filtering:** Filtered out administrative statuses (such as `"Medication review due (situation)"` and employment/housing findings) as well as multi-question social determinant surveys (`PRAPARE`) from clinical problem and lab lists.
* **Readable Dates & Units:** Formatted ISO birth dates (`1963-07-16`) into plain English (`July 16, 1963 • 63 years old`) and cleaned raw UCUM curly-brace unit tags (`{score}`, `{#}`).

---

## 3. End-to-End SMART Health Link (SHL) Verification

1. Signed into a test patient record on the SMART R4 Sandbox (`launch.r4.smarthealthit.org`) via GitHub Pages (`https://fch98.github.io/rural-hub-emergency-handoff/`).
2. Generated a FHIR R4 `Bundle` (`type: "document"`) structured around an International Patient Summary `Composition` (`LOINC 60591-5`) with sections for **Problems** (`11450-4`), **Allergies** (`48765-2`), **Medications** (`10160-0`), **Immunizations** (`11369-6`), and **Results** (`30954-2`).
3. Encrypted the bundle client-side using **JOSE (`A256GCM`)**, hosted the encrypted payload on the public SHL demo server (`api.vaxx.link`), and generated an `shlink:/` QR code.
4. Scanned the QR code on a mobile device, confirming successful decryption and attribution (`Summary prepared by: Rural-to-Hub Emergency Handoff App`) in **The Commons Project SHL Viewer** (`viewer.tcpdev.org`).

---

## 4. Key Takeaways

* **Raw FHIR Data vs. Point-of-Care Usability:** Comparing the filtered web interface with the raw IPS `Bundle` displayed inside `viewer.tcpdev.org` showed the difference between moving data accurately and making it usable in an emergency. Even when resources follow FHIR and IPS standards, the receiving application still needs thoughtful filtering, deduplication, and layout hierarchy.
* **Separating Live App Code from Portfolio Documentation:** Keeping the live deployment in `fch98/rural-hub-emergency-handoff` and documenting weekly architecture and testing in `fch98/health-informatics-portfolio` keeps OAuth redirect URLs stable while maintaining a clean project record.
