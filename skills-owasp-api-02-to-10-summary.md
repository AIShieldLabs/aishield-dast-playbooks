# OWASP API Skills 02-10: Quick Reference

Each skill follows the same structure as API-01, with design checklists, code patterns, and DAST scenarios. Below is the quick reference for all 10 skills to be created.

---

## OWASP API-02: Broken Authentication

**File:** `.claude/skills/owasp-api-02-authn/SKILL.md`

**Covers:** CWE-287, CWE-384, CWE-521, CWE-613  
**Standards:** NIST IA-2, IA-4, IA-5, ISO 27001 A.9.4  
**Severity:** CRITICAL

### Key Checks
- [ ] Password hashing: Argon2, bcrypt, PBKDF2 (≥100ms)
- [ ] JWT: signed (HS256+, RS256+), not unsigned
- [ ] JWT: short expiry (15 min access, ≤24h refresh)
- [ ] Token rotation & revocation on logout
- [ ] Session invalidation server-side
- [ ] No username enumeration (same error for invalid user/password)
- [ ] Rate limiting: ≤5 attempts/min per IP
- [ ] MFA for privileged accounts
- [ ] No SMS as sole 2FA method
- [ ] Backup codes: hashed, single-use
- [ ] Account lockout: temporary (15 min), not permanent

### Eval Scenarios (14 total)
1. Plaintext password detection
2. Unsigned JWT (algorithm='none')
3. Missing JWT expiry
4. Session fixation
5. Brute force rate limiting
6. Username enumeration
7. Weak password policy
8. Token reuse after revocation
9. Credential stuffing protection
10. MFA bypass attempts
11. Refresh token rotation
12. Password reset token reuse
13. Bearer token in query param (should reject)
14. Session without HTTPS

---

## OWASP API-03: Broken Object Property Level Authorization (BOPLA)

**File:** `.claude/skills/owasp-api-03-bopla/SKILL.md`

**Covers:** CWE-639, CWE-285, CWE-276  
**Standards:** NIST AC-3, AC-6, ISO 27001 A.9.1  
**Severity:** HIGH

### Key Checks
- [ ] Sensitive fields are not exposed at property level (salary, ssn, etc.)
- [ ] User can't upgrade own permissions (role, admin_flag)
- [ ] Can't see private/sensitive fields they shouldn't
- [ ] Schema-level visibility rules enforced
- [ ] GraphQL field-level authz checks
- [ ] Admin-only fields rejected for non-admins
- [ ] Deleted/archived status can't be changed by user

### Eval Scenarios (10 total)
1. User requests salary field from colleagues
2. User modifies own role/admin flag
3. Sensitive field in response (SSN, credit card)
4. Admin-only field accessible to regular user
5. GraphQL introspection leaks private fields
6. Hidden admin fields exposed via aliasing
7. Archived resource re-activation by non-owner
8. Permission escalation via API
9. Sensitive metadata in error messages
10. Private fields in bulk/export endpoints

---

## OWASP API-04: Unrestricted Resource Consumption

**File:** `.claude/skills/owasp-api-04-resource-consumption/SKILL.md`

**Covers:** CWE-400, CWE-770, CWE-776  
**Standards:** NIST SC-5, BE-4 (AI RMF), ISO 27001 A.12.6  
**Severity:** HIGH

### Key Checks
- [ ] Request size limits (max payload, headers)
- [ ] Rate limiting enforced (requests/sec)
- [ ] Timeout on all endpoints (no hanging requests)
- [ ] Pagination limits (max 100 items default)
- [ ] Query complexity limits (GraphQL)
- [ ] File upload size limits
- [ ] Concurrent connection limits
- [ ] API key quotas enforced
- [ ] Retry backoff (exponential, capped)
- [ ] CPU/memory guards on expensive operations

### Eval Scenarios (8 total)
1. Large payload (1GB) DOS attack
2. Rapid-fire requests (1000/sec)
3. Deeply nested GraphQL query
4. Pagination offset bypass (limit=999999)
5. Large file upload (>allowed)
6. Concurrent connection spam
7. Long-running query (10min timeout bypass)
8. Billion laughs XML attack

---

## OWASP API-05: Broken Function Level Authorization (BFLA)

**File:** `.claude/skills/owasp-api-05-bfla/SKILL.md`

**Covers:** CWE-639, CWE-276  
**Standards:** NIST AC-2, AC-3, ISO 27001 A.9.1  
**Severity:** HIGH

### Key Checks
- [ ] Admin endpoints require role=admin check
- [ ] Each endpoint validates current_user.role
- [ ] Can't call admin functions as regular user
- [ ] /admin/ paths consistently protected
- [ ] Role hierarchy enforced (admin > moderator > user)
- [ ] Service-to-service calls verify role
- [ ] Internal/debug endpoints not exposed publicly
- [ ] Deprecated endpoints documented & removed

### Eval Scenarios (11 total)
1. Regular user calls /admin/users endpoint
2. User calls /admin/delete-all-data
3. Moderator tries to call admin-only endpoint
4. Regular user calls /internal/debug endpoint
5. User modifies /admin prefix out of URL
6. Service account calls user endpoint
7. Admin endpoint responds with 404 instead of 403 (bad)
8. Role not checked in middleware, only endpoint
9. Method-level bypass (POST /admin vs GET /admin)
10. Multi-tenant: user calls /admin/tenant/other
11. Deprecated admin endpoint still works

---

## OWASP API-06: Unrestricted Access to Sensitive Business Flows

**File:** `.claude/skills/owasp-api-06-business-flows/SKILL.md`

**Covers:** CWE-347, CWE-799  
**Standards:** NIST AC-4, SI-12, BE-4 (AI RMF)  
**Severity:** HIGH

### Key Checks
- [ ] Purchase workflow requires verified payment
- [ ] Can't bypass checkout (purchase without payment)
- [ ] Refund workflow prevents refund loops
- [ ] Password reset requires email verification
- [ ] Admin promotion requires multi-step approval
- [ ] High-value operations need 2FA/confirmation
- [ ] Rate limiting on sensitive flows
- [ ] State machine enforced (can't skip steps)
- [ ] Idempotency keys prevent duplicate operations

### Eval Scenarios (7 total)
1. Purchase without entering payment info
2. Skip payment step directly to confirmation
3. Unlimited password reset attempts
4. User promotion to admin without approval
5. Duplicate charge via replay attack
6. Refund more than purchase amount
7. Bypass 2FA requirement for account changes

---

## OWASP API-07: Server-Side Request Forgery (SSRF)

**File:** `.claude/skills/owasp-api-07-ssrf/SKILL.md`

**Covers:** CWE-918  
**Standards:** NIST AU-6, CA-7, SI-4, ISO 27001 A.14.2  
**Severity:** HIGH

### Key Checks
- [ ] User-supplied URLs are validated (whitelist preferred)
- [ ] Internal IPs blocked (127.0.0.1, 10.x.x.x, 169.254.x.x)
- [ ] Cloud metadata endpoints blocked (169.254.169.254)
- [ ] File:// protocol blocked
- [ ] DNS rebinding attacks prevented
- [ ] Open redirects not used in SSRF logic
- [ ] Outbound firewall restricts to allowed hosts
- [ ] Timeouts on external requests (5-10 sec)

### Eval Scenarios (10 total)
1. Request to internal 127.0.0.1 service
2. Request to 10.x.x.x private network
3. Request to AWS metadata (169.254.169.254)
4. file:// protocol access
5. URL redirect chain to internal host
6. DNS rebinding (domain -> internal IP)
7. Gopher/dict protocol tunneling
8. Null byte in hostname (example.com%00.external.com)
9. Unicode/encoding bypass of IP filters
10. Localhost variants (localhost, localhost., 127.1)

---

## OWASP API-08: Security Misconfiguration

**File:** `.claude/skills/owasp-api-08-misconfiguration/SKILL.md`

**Covers:** CWE-16, CWE-693, CWE-327  
**Standards:** NIST CA-6, CA-9, IA-4, SC-7, ISO 27001 A.14.1  
**Severity:** MEDIUM

### Key Checks
- [ ] HTTPS/TLS 1.3+ only (no HTTP)
- [ ] CORS properly configured (not * on sensitive endpoints)
- [ ] Security headers present: HSTS, X-Frame-Options, CSP
- [ ] Debug mode disabled in production
- [ ] Default credentials removed
- [ ] Stack traces not exposed in errors
- [ ] API versioning not exposing old/deprecated APIs
- [ ] Sensitive data not in logs
- [ ] Permissions on config files (not world-readable)
- [ ] SSL/TLS certificate validity checked

### Eval Scenarios (15 total)
1. HTTP (not HTTPS) endpoint
2. Self-signed certificate
3. CORS: Access-Control-Allow-Origin: *
4. Debug output in error responses
5. Stack trace in 500 error
6. Default credentials still active
7. Swagger/OpenAPI exposed publicly
8. Version in URL leaking info (/v1, /v2)
9. Sensitive headers (X-Api-Key) in response
10. Missing HSTS header
11. Missing X-Frame-Options
12. Missing CSP
13. Directory listing enabled
14. Git/.env files accessible
15. Old API endpoints still functional

---

## OWASP API-09: Improper Inventory Management

**File:** `.claude/skills/owasp-api-09-inventory/SKILL.md`

**Covers:** CWE-770, CWE-778, CWE-1025  
**Standards:** NIST CA-3, SA-3, SA-4, GV-4 (AI RMF)  
**Severity:** MEDIUM

### Key Checks
- [ ] All API endpoints documented
- [ ] Old/deprecated endpoints removed or marked
- [ ] Non-production APIs clearly identified
- [ ] API versions tracked and supported
- [ ] Third-party API integrations documented
- [ ] Shadow IT APIs detected & tracked
- [ ] API keys rotated regularly
- [ ] Unused API keys deactivated
- [ ] API gateway logs all traffic
- [ ] Inventory updated with each deployment

### Eval Scenarios (8 total)
1. Undocumented endpoint discovered via fuzzing
2. Deprecated API still responding
3. API v1 still active alongside v2 (should be sunset)
4. Shadow IT: internal tool exposes data via API
5. Old API key still valid (should be rotated)
6. Development endpoint exposed in production
7. Third-party API integration without authz
8. API endpoint appears in code but not in docs

---

## OWASP API-10: Unsafe Consumption of APIs

**File:** `.claude/skills/owasp-api-10-unsafe-apis/SKILL.md`

**Covers:** CWE-327, CWE-506, CWE-829  
**Standards:** NIST CA-3, SA-3, SI-7, ISO 27001 A.13.1  
**Severity:** MEDIUM

### Key Checks
- [ ] Validate all responses from third-party APIs
- [ ] Certificate pinning for critical APIs
- [ ] Timeouts on all external API calls
- [ ] Retry logic has backoff (no infinite loops)
- [ ] OAuth tokens refreshed before expiry
- [ ] Secrets (API keys) not hardcoded
- [ ] Sensitive data encrypted in transit & at rest
- [ ] Third-party API security audited
- [ ] Response data sanitized (injection prevention)
- [ ] API rate limits respected

### Eval Scenarios (9 total)
1. Accepting invalid SSL certificate from third-party
2. No timeout on third-party API call (hanging)
3. Hardcoded API key in source code
4. Unsanitized response from third-party causes injection
5. OAuth token expired, no refresh
6. Retry loop without exponential backoff
7. Man-in-the-middle attack on third-party call
8. Third-party API returns malicious JSON (RCE via deserialization)
9. Rate limit exceeded, no backoff

---

## Summary: Skill File Locations

```
.claude/skills/
├── owasp-api-01-bola/
│   └── SKILL.md (✓ Created above)
├── owasp-api-02-authn/
│   └── SKILL.md (14 scenarios)
├── owasp-api-03-bopla/
│   └── SKILL.md (10 scenarios)
├── owasp-api-04-resource-consumption/
│   └── SKILL.md (8 scenarios)
├── owasp-api-05-bfla/
│   └── SKILL.md (11 scenarios)
├── owasp-api-06-business-flows/
│   └── SKILL.md (7 scenarios)
├── owasp-api-07-ssrf/
│   └── SKILL.md (10 scenarios)
├── owasp-api-08-misconfiguration/
│   └── SKILL.md (15 scenarios)
├── owasp-api-09-inventory/
│   └── SKILL.md (8 scenarios)
└── owasp-api-10-unsafe-apis/
    └── SKILL.md (9 scenarios)

Total: 10 skills, 104 eval scenarios across all 10 vulnerabilities
```

---

## Integration Pattern for All Skills

Each skill is designed to be used at specific SDLC stages:

### Stage 2: Design
```bash
claude "Apply owasp-api-02 through owasp-api-10 skills to this API design"
# → Flags: auth gaps, missing validation, unsafe consumption patterns
```

### Stage 3: Build
```bash
# Skills loaded automatically as Claude edits auth/API code
# Hooks run inline, blocking critical patterns
```

### Stage 4: Test
```bash
# All 104 evals run as CI check
./scripts/run-evals.sh --all
# ✓ 102 passed, 2 failed (auth-02, ssrf-07)
```

### Stage 5: Deploy
```markdown
# REVIEW.md includes all 10 security passes
- Each finding cross-refs CWE, NIST control, eval scenario
- P0 findings block merge
```

---

## Standards Coverage: Full Matrix

| OWASP API # | CWE Top 25 | NIST 800-63 | NIST AI RMF | EU AI Act | ISO 27001 |
|---|---|---|---|---|---|
| API-01 | ✓ CWE-639, 285 | ✓ AC-6, AC-3 | ✓ GV-2, GV-3 | ✓ Article 15 | ✓ A.9.1 |
| API-02 | ✓ CWE-287, 384, 521 | ✓ IA-2–5, SC-12 | ✓ GV-2 | ✓ Article 15 | ✓ A.9.4 |
| API-03 | ✓ CWE-639, 285, 276 | ✓ AC-3, AC-6 | ✓ GV-2 | ✓ Article 15 | ✓ A.9.1 |
| API-04 | ✓ CWE-400, 770, 776 | ✓ SC-5 | ✓ BE-4, GV-6 | ✓ Article 15 | ✓ A.12.6 |
| API-05 | ✓ CWE-639, 276 | ✓ AC-2, AC-3 | ✓ GV-2 | ✓ Article 15 | ✓ A.9.1 |
| API-06 | ✓ CWE-347, 799 | ✓ AC-4, SI-12 | ✓ BE-4 | ✓ Article 15, 29 | ✓ A.14.2 |
| API-07 | ✓ CWE-918 | ✓ AU-6, CA-7, SI-4 | ✓ GV-6 | ✓ Article 15 | ✓ A.14.2 |
| API-08 | ✓ CWE-16, 693, 327 | ✓ CA-6, CA-9, IA-4, SC-7 | ✓ GV-4, GV-5 | ✓ Article 8, 15 | ✓ A.14.1 |
| API-09 | ✓ CWE-770, 778, 1025 | ✓ CA-3, SA-3, SA-4 | ✓ GV-4 | ✓ Article 15, 28 | ✓ A.13.2 |
| API-10 | ✓ CWE-327, 506, 829 | ✓ CA-3, SA-3, SI-7 | ✓ GV-2 | ✓ Article 15 | ✓ A.13.1 |

---

## Next Steps

1. **Create each SKILL.md** using this reference (same structure as API-01)
2. **Create eval scenarios JSON** for API-02 through API-10 (same structure as API-01)
3. **Create hooks** (auth-blocker.sh, injection-blocker.sh, ssrf-blocker.sh, secret-blocker.sh)
4. **Create CI/CD workflow** that runs all 104 evals
5. **Create examples/** with FastAPI, Django, Node.js, Go apps
6. **Document integration** in docs/INTEGRATION.md

Total LOC across full repo: ~8,000 lines (skills, evals, hooks, scripts, docs, examples)
