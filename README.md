# Ethical Hacking & Vulnerability Assessment Lab

Codomax Digital Solutions – Internship, Module 04
Author: Usha Nandhini C

## Objectives

1. Understand the ethical hacking lifecycle, asset discovery, and vulnerability assessment.
2. Study CVE, CVSS scoring, and vulnerability prioritization.
3. Perform a hands-on Broken Access Control (IDOR) exercise in an authorized training lab (PortSwigger Web Security Academy).

## Contents

| File | Description |
|------|-------------|
| notes/ethical-hacking-notes.pdf | Learning notes: ethical hacking lifecycle, CVE/CVSS, credential testing, report structure |
| screenshots/ | Evidence screenshot from the solved lab |

## Lab Performed

**Lab:** User ID controlled by request parameter (Insecure Direct Object Reference)
**Platform:** PortSwigger Web Security Academy (authorized training environment)
**Result:** Solved — logged in as user "wiener", then changed the `id` parameter in the URL from `wiener` to `carlos` and retrieved carlos's private API key without authorization.
**OWASP category:** A01:2021 – Broken Access Control

## Findings

| # | Finding | CVSS-style Risk | Mitigation |
|---|---------|------------------|------------|
| 1 | User-supplied `id` parameter used directly to fetch account data with no ownership check | High | Verify server-side that the logged-in user owns the requested resource before returning data |

## Ethics & Legal Note

Testing was performed only on PortSwigger's intentionally vulnerable training application, built for this purpose. No unauthorized targets were tested.

## Key Learning

- Access control must be enforced on the server for every request, not assumed from the UI.
- A predictable or user-controlled ID parameter can expose other users' data (IDOR).
- Fixing this requires an explicit ownership/authorization check, not just hiding the ID in the UI.
