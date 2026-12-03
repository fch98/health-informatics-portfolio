# Week 5: SMART on FHIR Authorization, OAuth 2.0 & Scope Architecture

Hands-on security and authorization design completed during HL7 International's **Break the Code** cohort, focusing on SMART App Launch v2, OpenID Connect (OIDC), PKCE, and least-privilege FHIR scopes.

## Technical Artifacts Implemented
* `smart-launch-config.json`: Sample SMART on FHIR standalone patient launch client configuration defining PKCE (`S256`) and granular read-only `.rs` scopes.

## Authorization & Launch Framework

| Component | Standard / Mechanism | Clinical & Security Implementation |
| :--- | :--- | :--- |
| **Launch Context** | `launch-standalone` (`launch/patient`) | Enables patient-initiated access directly from a standalone web application |
| **Authorization Flow** | OAuth 2.0 Authorization Code + PKCE (`S256`) | Secures public browser applications without storing a static client secret |
| **User Identity** | OpenID Connect (`openid fhirUser`) | Verifies the authenticated user context against FHIR identity endpoints |
| **Data Permissions** | Granular SMART v2 Scopes (`patient/*.rs`) | Enforces HIPAA minimum-necessary read/search access across clinical resources |
