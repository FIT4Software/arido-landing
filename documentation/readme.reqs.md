# Security Requirements — Frontend

> **Confidential document:** internal use only. Do not share or distribute outside the authorized team.

| Project        |     |
| -------------- | --- |
| Project Name   | Arido Software Landing Page |
| Project Owner  | Fernando Rio |
| Technical Lead | fvicente |
| Version        | 1.0 |
| Date           | 2026-07-31 |
| Last Review    | 2026-07-31 |

---

# 1. Purpose

This document identifies the information security requirements applicable to this frontend project and records how they will be addressed throughout the project lifecycle. This project consumes backend services and does not own data storage, secrets, or infrastructure directly — those are covered by the corresponding backend/infra security requirements documents.

---

# 2. Project Overview

- Purpose: Static landing page representing the company profile, services, partners, information security policy, and contact forms for Arido Software.
- Scope: Publicly accessible corporate landing page.
- Main technologies: HTML5, Vanilla CSS, Vanilla JavaScript, Pannellum (360 Panorama viewer), AOS (Animate on Scroll).
- Consumed backend / APIs: None (contains direct mailto email link and external WhatsApp API link).
- Client (if applicable): Arido Software.

---

# 3. Information Classification

| Information Type            | Classification |
| ---------------------------- | -------------- |
| Source code                  | Confidential   |
| Build artifacts / bundles    | Internal       |
| Environment config (non-secret) | Internal    |
| Session tokens / cookies handled client-side | Not applicable (no sessions) |

> Note: this repo should not store credentials, customer data, or persistent personal/financial data. If it does, add those rows and classify accordingly.

---

# 4. Security Requirements

## Authentication

- [ ] Authentication is required (handled via backend/IdP, not implemented in this repo).
- [ ] Session/token handling on the client (storage location: memory / sessionStorage / cookie).
- [ ] Token refresh / expiration handled correctly.
- [ ] SSO (if applicable, consumed via redirect/OIDC flow).
- [x] Not applicable.

Comments:
This is a public, static landing page. It does not require user authentication.

---

## Authorization

- [ ] UI reflects role/permission restrictions (defense in depth — real enforcement is server-side).
- [ ] No sensitive UI logic relies solely on client-side checks.
- [x] Not applicable.

Comments:
No restricted areas or administrative interfaces exist. All content is public.

---

## Data Protection

### Data in Transit

- [x] All API calls use HTTPS.
- [x] No mixed content (http resources on https pages).
- [ ] Not applicable.

### Data Handled Client-Side

- [ ] No sensitive data persisted in localStorage/sessionStorage without justification.
- [ ] No sensitive data logged to browser console in production builds.
- [x] Not applicable.

Comments:
- External stylesheets, fonts, and scripts are loaded over secure HTTPS connections (Google Fonts, FontAwesome CDN).
- No sensitive user or transactional data is handled or stored client-side.

---

## Secrets Management

- [x] No credentials, API keys, or secrets committed to source code.
- [x] Environment variables used for config are non-sensitive (anything sensitive stays server-side).
- [x] `.env` files excluded via `.gitignore`.

Comments:
The website runs entirely client-side without API keys or administrative credentials.

---

## Client-Side Security Controls

- [ ] Content Security Policy (CSP) configured.
- [x] Protection against XSS (sanitized rendering, no unsafe `dangerouslySetInnerHTML` / `v-html` without sanitization).
- [ ] Protection against CSRF where applicable (tokens/cookies with SameSite).
- [x] Dependencies free of known vulnerable packages (see Dependency Scanning).
- [ ] Not applicable.

Comments:
- The site does not take dynamic user input or render user-generated content, preventing classic Reflected or Stored XSS.
- Content Security Policy (CSP) headers should be configured at the web server/CDN distribution layer where this landing page is hosted.

---

## Logging & Monitoring

- [ ] Client-side error tracking (e.g., Sentry) configured, without leaking sensitive data.
- [x] No sensitive data sent to analytics/monitoring tools.

Comments:
No tracking or analytical tools are configured in the current version.

---

## Secure Development

- [x] Secure coding guidelines apply (OWASP Top 10 for frontend).
- [x] Peer review required.
- [x] Static analysis / linting (ESLint security rules, etc.).
- [x] Dependency scanning (npm audit, Dependabot, Snyk, etc.).
- [ ] Not applicable.

Comments:
- Static analysis and dependency audits are recommended to be run periodically or integrated into the deployment pipeline.

---

## Third-Party Components

| Component | Purpose | Approved | Risk                |
| --------- | ------- | -------- | ------------------- |
| FontAwesome (CDN) | Iconography | Yes | Low |
| Space Grotesk (Google Fonts) | Typography | Yes | Low |
| AOS (Animate on Scroll) | Scroll animations | Yes | Low |
| Pannellum | 360 Panorama viewer | Yes | Low |

---

## Build & Deployment

- [x] Build pipeline does not expose secrets in logs or artifacts.
- [x] Source maps not published to production (or access-restricted).
- [x] Deployment target / hosting: Static hosting / CDN.

Comments:
The site is built and served as static HTML/CSS/JS. It is automatically deployed via Netlify CD on every push to the master branch.

---

# 5. Regulatory and Contractual Requirements

- [ ] GDPR / Local Privacy Law (if handling any personal data client-side, e.g., forms).
- [x] Customer contractual requirements.
- [x] NDA.
- [ ] Other.

Details:
The source code is subject to confidentiality agreements (NDA) and must remain secure. No personal identifier data (GDPR/PII) is stored or processed.

---

# 6. Risk Assessment

| Risk | Impact | Likelihood | Treatment |
| ---- | ------ | ---------- | --------- |
| Leakage of confidential source code | Low | Low | Private repository controls and restricted team access. |
| Use of compromised CDN package versions | Medium | Low | Ensure dependencies are locked to specific versions and inspect updates. Use subresource integrity (SRI) hashes when possible. |

---

# 7. Security Decisions

| Date | Decision | Approved By |
| ---- | -------- | ----------- |
| 2026-07-31 | Keep the landing page completely static, delegating all dynamic customer contacts directly to official mail/WhatsApp channels without storing any intermediate data. | Technical Lead |

---

# 8. Security Review

Security review performed by: fvicente

Date: 2026-07-31

Summary:
The application is a pure static landing page. It does not handle user sessions, credentials, database connections, or secrets. Information security risks are minimal and managed by securing the repository and using HTTPS.

Outstanding issues: None.

---

# 9. Changes

Security requirements shall be reviewed whenever:

- Project scope changes.
- New technologies are introduced.
- New integrations are added.
- Sensitive information changes.
- Significant vulnerabilities are identified.
- Regulatory requirements change.

---

# 10. Approval

| Role           | Name | Date |
| -------------- | ---- | ---- |
| Project Lead   | Fernando Rio | 2026-07-31 |
| Technical Lead | fvicente | 2026-07-31 |
| IT Manager     |              |            |
