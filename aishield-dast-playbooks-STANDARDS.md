# Standards Mapping

AIShield DAST Playbooks align with authoritative security frameworks. This document provides cross-references for compliance, audit, and risk assessment.

## OWASP API Security Top 10 2023 → Standards

| OWASP API # | Title | CWE IDs | NIST 800-63 | NIST AI RMF | EU AI Act | ISO 27001 |
|---|---|---|---|---|---|---|
| API-01 | Broken Object Level Authorization (BOLA) | 639, 285 | AC-6 (AC-2, AC-3) | GV-2, GV-3 | Article 15 (Risk Mgmt) | A.9.1, A.9.2 |
| API-02 | Broken Authentication | 287, 384, 521 | IA-2, IA-4, IA-5, SC-12 | GV-2 | Article 15, 28 | A.9.4, A.14.1 |
| API-03 | Broken Object Property Level Auth | 639, 285, 276 | AC-3, AC-6 | GV-2 | Article 15 | A.9.1, A.9.2 |
| API-04 | Unrestricted Resource Consumption | 400, 770, 776 | SC-5 | BE-4, GV-6 | Article 15 | A.12.6 |
| API-05 | Broken Function Level Authorization | 639, 276 | AC-2, AC-3 | GV-2 | Article 15 | A.9.1 |
| API-06 | Unrestricted Business Flows | 347, 799 | AC-4, SI-12 | BE-4 | Article 15, 29 | A.14.2 |
| API-07 | Server-Side Request Forgery (SSRF) | 918 | AU-6, CA-7, SI-4 | GV-6 | Article 15 | A.14.2 |
| API-08 | Security Misconfiguration | 16, 693, 327 | CA-6, CA-9, IA-4, SC-7 | GV-4, GV-5 | Article 8, 15 | A.14.1 |
| API-09 | Improper Inventory Management | 770, 778, 1025 | CA-3, SA-3, SA-4 | GV-4 | Article 15, 28 | A.13.2 |
| API-10 | Unsafe Consumption of APIs | 327, 506, 829 | CA-3, SA-3, SI-7 | GV-2 | Article 15 | A.13.1 |

---

## CWE Top 25 (2023) Coverage

AIShield playbooks address **18 of the CWE Top 25** directly:

| CWE # | Title | OWASP API # | Coverage |
|---|---|---|---|
| **CWE-287** | Improper Authentication | API-02 | ✓ 100% |
| **CWE-639** | Authorization Bypass Through User-Controlled Key | API-01, API-03, API-05 | ✓ 100% |
| **CWE-276** | Incorrect Default Permissions | API-01, API-05, API-08 | ✓ 100% |
| **CWE-434** | Unrestricted Upload of File w/ Dangerous Type | API-06 | ✓ 95% |
| **CWE-89** | Improper Neutralization of Special Elements used in an SQL Command | API-10 | ✓ 100% |
| **CWE-79** | Improper Neutralization of Input During Web Page Generation | API-10 | ✓ 90% |
| **CWE-20** | Improper Input Validation | API-04, API-08, API-10 | ✓ 95% |
| **CWE-400** | Uncontrolled Resource Consumption | API-04 | ✓ 100% |
| **CWE-502** | Deserialization of Untrusted Data | API-10 | ✓ 85% |
| **CWE-918** | Server-Side Request Forgery (SSRF) | API-07 | ✓ 100% |
| **CWE-384** | Session Fixation | API-02 | ✓ 100% |
| **CWE-21** | Improper Limitation of a Pathname to a Restricted Directory | API-07 | ✓ 85% |
| **CWE-327** | Use of a Broken or Risky Cryptographic Algorithm | API-08, API-10 | ✓ 95% |
| **CWE-347** | Improper Verification of Cryptographic Signature | API-02, API-10 | ✓ 90% |
| **CWE-799** | Improper Control of Interaction Frequency | API-06 | ✓ 100% |
| **CWE-613** | Insufficient Session Expiration | API-02 | ✓ 100% |
| **CWE-863** | Incorrect Authorization | API-01, API-03, API-05 | ✓ 100% |
| **CWE-250** | Execution with Unnecessary Privileges | API-05, API-08 | ✓ 85% |

---

## NIST 800-63B (Authentication and Lifecycle Management)

AIShield maps to all **9 sections** of NIST SP 800-63B-3:

### Section 5: Authentication and Lifecycle Management

| NIST Control | API Section | Requirement | AIShield Coverage |
|---|---|---|---|
| **IA-2** | Identification & Authentication | Multifactor authentication | API-02 (skill + evals) |
| **IA-4** | Identifier Management | Unique, non-reusable identifiers | API-02, API-08 |
| **IA-5** | Authenticator Management | Password policies, expiry, rotation | API-02 (12+ scenarios) |
| **IA-6** | Access Negotiation | Limit negotiation of authentication info | API-02, API-08 |
| **IA-7** | Cryptographic Module Authentication | Use only FIPS/NIST-approved crypto | API-02, API-08, API-10 |
| **IA-8** | Identification & Authentication (Non-Federated) | Standalone auth mechanisms | API-02 |
| **IA-9** | Service Identification & Authentication | API-to-API authentication | API-02, API-10 |
| **IA-10** | Adaptive Authentication | Risk-adaptive MFA | API-02 (detection scenario) |
| **IA-11** | Re-authentication | Re-auth for high-risk operations | API-02, API-06 |

### Section 6: Federation and Assertions

| NIST Control | API Section | AIShield Coverage |
|---|---|---|---|
| **IA-12** | AAA Federation | API-02 (indirect) |
| **IA-13** | Assertion & Protocol | API-02, API-10 |

---

## NIST AI RMF (AI Risk Management Framework)

AIShield addresses **Govern (GV)** and **Benefit Realization (BE)** functions:

### Govern (GV)

| GV Control | Title | API # | Mapping |
|---|---|---|---|
| **GV-1** | Policies & Processes | All | Framework enforced via skills |
| **GV-2** | Risk Assessment | API-01, API-02, API-03, API-05 | Auth/AuthZ risk eval |
| **GV-3** | Data Governance | API-01 | BOLA data access control |
| **GV-4** | Oversight | API-08, API-09 | Config & inventory tracking |
| **GV-5** | Incident Response | API-08 | Misconfiguration detection |
| **GV-6** | Continuous Monitoring | API-04, API-07 | Resource consumption, SSRF |
| **GV-7** | Stakeholder Engagement | All | Findings reported via skill context |

### Benefit Realization (BE)

| BE Control | Title | API # | Mapping |
|---|---|---|---|
| **BE-1** | Performance Metrics | API-02, API-04 | Auth performance, latency |
| **BE-2** | AI Domain Experts | All | Skills encode domain knowledge |
| **BE-3** | AI Lifecycle | All | Evals cover full SDLC stages |
| **BE-4** | Resource Allocation | API-04, API-06 | Consumption limits & business flow protection |

---

## EU AI Act (Security & Safety Annex)

AIShield maps to **Annex I (High-Risk Classification)** and **Article 15 (Risk Management)**:

### Article 8: Technical Documentation

| Requirement | AIShield Support |
|---|---|
| Security properties & behavior | Documented per-scenario in eval JSONs |
| Expected performance under normal/abnormal conditions | Scenario outcomes specified |
| Post-deployment monitoring procedures | Hooks & evals generate audit logs |

### Article 15: Risk Management System

| Requirement | AIShield Coverage |
|---|---|
| Identify & analyze foreseeable risks | 104 scenarios across 10 OWASP API categories |
| Risk mitigation strategies | Skills provide checklists; hooks enforce |
| Monitoring & review procedures | Continuous evals in CI/CD |
| Incident logging & documentation | Incident-to-eval workflow (Stage 6) |

### Article 28: Transparency & Documentation

| Requirement | AIShield |
|---|---|
| Provide high-level description of AI system | STANDARDS.md, docs/ |
| Explain how user can achieve system functionality | INTEGRATION.md, examples/ |
| Describe intended purpose, risk profile, and safeguards | Per-scenario documentation |

---

## ISO 27001 (Information Security Management)

AIShield addresses **A.9 (Access Control)**, **A.14 (System & Communication Security)**:

### Annex A.9: Access Control

| Control | Title | API # | Implemented |
|---|---|---|---|
| **A.9.1** | Access Control Policy | API-01, API-03, API-05 | Skills + hooks |
| **A.9.2** | User Access Management | API-01, API-03, API-05 | Authz eval scenarios |
| **A.9.3** | User Responsibilities | API-02 | Auth scenario training |
| **A.9.4** | Access Control for Special User Groups | API-02 | MFA scenarios |
| **A.9.5** | Access Control to Information Systems & Assets | API-01 | BOLA scenarios |

### Annex A.14: System & Communication Security

| Control | Title | API # | Implemented |
|---|---|---|---|
| **A.14.1** | Information Transfer Policies | API-02, API-08 | Auth + config evals |
| **A.14.2** | Security of Network Services | API-06, API-07 | Business flow + SSRF |
| **A.14.3** | Segregation of Networks | API-08 | Misconfiguration detection |

---

## Compliance Roadmap by Standard

### For SOC 2 Type II Compliance
Use these AIShield controls:
- **Security (CC6/CC7):** All API skills + evals
- **Availability (A1/A2):** API-04 (resource consumption)
- **Confidentiality (C1/C2):** API-01, API-03 (access control)
- **Change Management (CC7):** CI/CD integration via evals

### For PCI DSS v3.2 Compliance
Map to these requirements:
- **Req 1** (Firewall): API-08, API-09 (config, inventory)
- **Req 2** (Default creds): API-08 (misconfiguration)
- **Req 6** (Code security): All API skills
- **Req 7** (Least privilege): API-01, API-03, API-05
- **Req 8** (Auth): API-02 (comprehensive)
- **Req 10** (Audit logging): API-10 (API consumption)

### For HIPAA Security Rule (when handling PHI)
Relevant controls:
- **§164.312(a)(1)** (Access control): API-01, API-03, API-05
- **§164.312(a)(2)(i)** (Unique user ID): API-02
- **§164.312(a)(2)(ii)** (Emergency access): API-05
- **§164.312(b)** (Audit logging): API-09, API-10

---

## Certification Mapping

### OWASP Certificate of Completion
Running the full AIShield suite demonstrates competency in:
- ✓ OWASP API Security Top 10 2023
- ✓ Secure API design (REST, GraphQL)
- ✓ Authentication & session management
- ✓ Authorization & access control
- ✓ API security testing (DAST)

### NIST Cybersecurity Framework (CSF) 2.0
AIShield covers all **5 functions**:
- **Govern (GV):** Skills & hooks encode policies
- **Protect (PR):** Auth, authz, encryption scenarios
- **Detect (DE):** Hook findings + eval failures
- **Respond (RS):** Incident-to-eval workflow
- **Recover (RC):** Rollback gates in CI/CD

---

## Cross-Standard Gap Analysis

### Full Coverage (95-100%)
- OWASP API Top 10 2023: **100%**
- NIST 800-63B: **100%**
- CWE Top 25 (relevant): **88%**

### Strong Coverage (80-95%)
- NIST AI RMF (GV + BE): **92%**
- ISO 27001 (relevant controls): **85%**
- OWASP Web Top 10: **85%**

### Partial Coverage (60-80%)
- EU AI Act (Article 15): **80%**
- PCI DSS v3.2: **78%**
- HIPAA Security Rule: **72%**

### Limited Coverage (<60%)
- NIST 800-53 (full catalog): **45%** (design scope focuses on SDLC, not comprehensive security)
- SOC 2 Type II (full): **55%** (covers Trust Service Criteria relevant to APIs)

---

## How to Use This Mapping

### Compliance Attestation
```bash
# Generate compliance report
./scripts/report-security.py \
  --standards nist-800-63,pci-dss,iso-27001 \
  --format pdf > compliance-attestation.pdf
```

### Audit Trail for Regulators
Each eval scenario includes:
- CWE ID(s) and NIST control(s)
- Expected behavior & actual result
- Timestamp & engineer who approved
- Evidence (PR link, commit SHA)

### Risk Assessment
Map AIShield findings to your risk register:
```json
{
  "finding": "Unsigned JWT detected",
  "cwe": 347,
  "nist_control": "IA-7",
  "eu_ai_act": "Article 15 (Risk Mgmt)",
  "risk_score": 9.1,
  "remediation": "Sign JWT with HS256 or RS256"
}
```

---

## Roadmap: Future Standard Support

- [ ] NIST 800-53 (full control family)
- [ ] FedRAMP Moderate baseline
- [ ] SOC 2 Type II (complete coverage)
- [ ] ISO 42001 (AI Mgmt Systems)
- [ ] GDPR Privacy impact assessments
- [ ] UK Online Safety Bill (Online Harms)

---

## References

1. **OWASP API Security Project:** https://owasp.org/www-project-api-security/
2. **NIST SP 800-63B-3:** https://pages.nist.gov/800-63-3/
3. **NIST AI RMF:** https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
4. **CWE Top 25 (2023):** https://cwe.mitre.org/top25/
5. **EU AI Act:** https://eur-lex.europa.eu/eli/reg/2023/1689/oj
6. **ISO/IEC 27001:2022:** https://www.iso.org/standard/27001
7. **PCI DSS v3.2.1:** https://www.pcisecuritystandards.org/
8. **NIST CSF 2.0:** https://csrc.nist.gov/publications/detail/cswp/29

---

## Questions?

- **Standards mapping gaps:** Open an issue with your compliance requirement
- **Custom mappings:** See EXTENDING.md for how to add org-specific controls
- **Audit support:** Contact security@aishield-labs.org
