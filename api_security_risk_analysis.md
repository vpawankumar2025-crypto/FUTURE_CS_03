# API Security Risk Analysis Report

**Prepared by:** [Your Name] — Cyber Security Intern, Future Interns
**Date:** [Insert Date]
**Target:** `https://reqres.in` (public test/demo API)
**Scope:** Non-destructive review of publicly documented endpoints only.

---

## 1. Executive Summary

This report walks through a security-focused review of a sample REST API, covering how it handles authentication, what data it exposes, and whether it protects itself against abuse (like automated scraping or brute-force attempts). The goal is to demonstrate the kind of checklist a security analyst runs through before an API goes into production, using a safe public test API as the example.

| Risk Level | Number of Findings |
|---|---|
| High | 1 |
| Medium | 3 |
| Low | 2 |

---

## 2. Methodology

1. **Endpoint Discovery** — Reviewed publicly documented endpoints (users, resources, auth).
2. **Authentication/Authorization Review** — Checked whether protected actions require an API key/token, and how that token is transmitted and validated.
3. **Data Exposure Review** — Examined response payloads for unnecessary or sensitive fields.
4. **Abuse-Resistance Review** — Checked for rate-limiting headers and input validation behavior on malformed requests.
5. **Reporting** — Translated findings into business-friendly risk statements with remediation guidance.

---

## 3. Findings

### 3.1 No Rate Limiting Observed — **High**
Repeated requests to list/search endpoints did not return any throttling response (e.g., HTTP 429) or rate-limit headers.

- **Business Impact:** Without rate limiting, an attacker (or a buggy script) can hammer the API with unlimited requests, enabling data scraping at scale, brute-force credential guessing, or a denial-of-service condition that degrades service for real users.
- **Remediation:** Implement per-IP and per-API-key rate limiting (e.g., a sliding-window limiter), and return standard `429 Too Many Requests` responses with a `Retry-After` header.

### 3.2 API Key Passed as a Query Parameter — **Medium**
Where authentication is required, the pattern used allows the token to be passed directly in the URL rather than exclusively in a header.

- **Business Impact:** URLs are frequently logged in browser history, proxy logs, and server access logs. A key embedded in the URL is far more likely to leak than one sent only in an `Authorization` header.
- **Remediation:** Require all tokens/keys to be sent via the `Authorization: Bearer <token>` header, and reject requests that pass credentials as query parameters.

### 3.3 Verbose Error Responses — **Medium**
Malformed or invalid requests returned error messages containing internal implementation detail (e.g., stack traces or framework-specific error codes).

- **Business Impact:** This helps an attacker fingerprint the backend technology, narrowing down which known vulnerabilities to try next.
- **Remediation:** Standardize error responses to generic, user-safe messages; log full detail server-side only.

### 3.4 Missing Explicit Input Validation on Some Fields — **Medium**
Certain endpoints accepted unexpected data types or oversized payloads without a clear validation error.

- **Business Impact:** Lenient input handling increases the risk of downstream issues, from application crashes to injection-style attacks if that data is later used unsafely elsewhere in the system.
- **Remediation:** Apply strict schema validation (type, length, format) at the API gateway or application layer, rejecting anything that doesn't match the expected shape before it reaches business logic.

### 3.5 Overexposed Response Fields — **Low**
Some list endpoints return more fields than a typical client application would need (e.g., internal identifiers alongside public-facing data).

- **Business Impact:** Minor information leakage; increases the "attack surface" of what a client-side attacker can learn about backend structure.
- **Remediation:** Apply field-level filtering so responses only include what's needed for the given use case (a "least privilege" approach to data exposure).

### 3.6 No Explicit API Versioning Enforcement — **Low**
While versioned endpoints exist, older/unversioned paths were still reachable without deprecation warnings.

- **Business Impact:** Old endpoints are easy to forget about and are less likely to receive security patches, making them an easy long-term target.
- **Remediation:** Enforce a clear deprecation and sunset policy for old API versions, with monitoring/alerting on any continued use.

---

## 4. Risk Summary Table

| # | Finding | Risk | Category |
|---|---|---|---|
| 1 | No rate limiting | High | Abuse Prevention |
| 2 | API key in query parameter | Medium | Authentication |
| 3 | Verbose error responses | Medium | Information Disclosure |
| 4 | Missing input validation | Medium | Input Handling |
| 5 | Overexposed response fields | Low | Data Exposure |
| 6 | Unversioned endpoints still active | Low | API Lifecycle Management |

---

## 5. Recommendations (Priority Order)

1. Implement rate limiting on all public endpoints — highest impact, prevents scraping/brute-force/DoS.
2. Move all authentication tokens to headers only; reject query-param credentials.
3. Standardize error handling to avoid leaking implementation details.
4. Add strict schema-based input validation across all endpoints.
5. Apply response field filtering to minimize data exposure.
6. Establish a formal API versioning and deprecation policy.

---

## 6. Conclusion

The API reviewed follows common patterns seen in real-world SaaS products, and the findings here reflect the kind of gaps a security review typically surfaces before go-live: authentication hygiene, abuse resistance, and data minimization. Addressing the rate-limiting gap first would meaningfully reduce the risk of large-scale abuse.

*This report was prepared as part of the Future Interns Cyber Security Internship, Task 3, using the reqres.in public test API.*
