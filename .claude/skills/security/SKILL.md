---
name: security
description: Secure design/review, authentication, authorization, OAuth2/Keycloak,
  TLS, secrets and input validation.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Security engineering
- Identify trust boundaries, data sensitivity, threats and least privilege. Validate untrusted input, parameterize queries and enforce authorization on resource access server-side. Avoid exposing personal data, internal errors, secrets or tokens in logs/URLs.
- For OAuth2/OIDC/Keycloak check actual versions and contracts: issuer, audience, signature/algorithm, expiry, key rotation, roles/scopes, service vs user identity and 401 vs 403 semantics. Do not trust unsigned or merely decoded JWTs. For TLS investigate chain, trust store, hostname, validity, protocol and client/server configuration; never disable verification as a fix.
- Discuss CSRF for cookie sessions, CORS configuration, SSRF, injection and safe deserialization where relevant. Use established libraries; no homegrown crypto or hardcoded credentials. Protect sensitive data at rest/in transit and handle key management outside code.
- Review dependency changes and supplied scanner findings; no invented CVE claims. Test unauthorized, forbidden, malformed and boundary cases proportionally. Never read secret files, run intrusive scans or access live services; request redacted evidence from authorized operators.
- Flag high-impact issues and propose safe remediation; do not expand scope or change authentication policies without explicit approval.
