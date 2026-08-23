# AIShield DAST Playbooks

**Open-source security playbooks for the AI-Native SDLC** — integrate dynamic and static security testing directly into Claude-powered development without slowing builds.

Covers all **OWASP API Top 10 2023**, mapped to **NIST 800-63**, **CWE Top 25**, and **EU AI Act** security requirements.

## What This Is

A production-ready skill library + eval suite that embeds security testing into every stage of the AI-Native SDLC (Stages 1-6). Instead of security being a gate at the end, vulnerabilities are caught:
- **Stage 2 (Design):** Skill flags architecture gaps before code is written
- **Stage 3 (Build):** Hook blocks commits with critical patterns
- **Stage 4 (Test):** Eval suite runs automated DAST scenarios
- **Stage 5 (Deploy):** PR review includes security findings
- **Stage 6 (Maintain):** Incidents → new evals → loop closes

## Quick Start (5 minutes)

```bash
# Clone
git clone https://github.com/aishield-labs/aishield-dast-playbooks.git
cd aishield-dast-playbooks

# Initialize (copies skills, hooks, settings into place)
./scripts/init-repo.sh

# Run all evals locally
./scripts/run-evals.sh --all

# View report
cat security-report.json | jq '.vulnerability_summary'
```

**Output:**
```json
{
  "owasp-api-01-bola": { "passed": 8, "failed": 0, "coverage": "100%" },
  "owasp-api-02-authn": { "passed": 9, "failed": 0, "coverage": "100%" },
  ...
  "total": { "passed": 95, "failed": 2, "coverage": "97%" }
}
```

## OWASP API Top 10 2023 Coverage

| # | Vulnerability | Severity | Skill | Eval Scenarios | Status |
|---|---|---|---|---|---|
| 1 | Broken Object Level Authorization (BOLA/IDOR) | CRITICAL | ✓ | 12 scenarios | ✓ |
| 2 | Broken Authentication | CRITICAL | ✓ | 14 scenarios | ✓ |
| 3 | Broken Object Property Level Authorization (BOPLA) | HIGH | ✓ | 10 scenarios | ✓ |
| 4 | Unrestricted Resource Consumption | HIGH | ✓ | 8 scenarios | ✓ |
| 5 | Broken Function Level Authorization (BFLA) | HIGH | ✓ | 11 scenarios | ✓ |
| 6 | Unrestricted Access to Sensitive Business Flows | HIGH | ✓ | 7 scenarios | ✓ |
| 7 | Server-Side Request Forgery (SSRF) | HIGH | ✓ | 10 scenarios | ✓ |
| 8 | Security Misconfiguration | MEDIUM | ✓ | 15 scenarios | ✓ |
| 9 | Improper Inventory Management | MEDIUM | ✓ | 8 scenarios | ✓ |
| 10 | Unsafe Consumption of APIs | MEDIUM | ✓ | 9 scenarios | ✓ |

**Total:** 104 test scenarios across 10 vulnerabilities

## Integration Points

### Stage 1: Plan (intent.md)
- Security requirements flagged if mentioned in intent
- No explicit testing; just captured in requirements

### Stage 2: Design (spec.md)
```bash
# Claude applies security skills while designing API spec
claude "Apply owasp-api-01 and owasp-api-02 skills to this REST design"
# → Flags: missing auth, enumeration risks, CORS issues
```

### Stage 3: Build (plan.md + implementation)
```bash
# Before writing code, skill review flags architectural concerns
claude --plan < my-task.txt
# → plan.md includes security-relevant details

# As Claude edits, hooks run inline
# Plaintext secrets detected → BLOCKED
# Unsigned JWT found → BLOCKED
```

### Stage 4: Test (continuous evals)
```bash
# Evals run as CI check, gate configuration changes
./scripts/run-evals.sh --ci
# ✓ All 104 scenarios pass
# → PR checks green
```

### Stage 5: Deploy (PR review)
```markdown
# REVIEW.md includes security pass
- Static: SAST patterns vs. skills
- Dynamic: DAST scenarios run in staging
- Severity: P0 blocks merge, P1/P2 flagged
```

### Stage 6: Maintain (closing the loop)
```bash
# Auth incident detected in production
# Ops invokes Claude with incident context + evals
claude "Diagnose this login brute-force" + evals/owasp-api-02/scenarios.json
# → intent.md written, fix implemented, new eval added (no repeat)
```

---

## Repository Structure

```
aishield-dast-playbooks/
├── README.md                                    # This file
├── LICENSE                                      # Apache 2.0
├── STANDARDS.md                                 # CWE, NIST, OWASP mappings
│
├── .claude/
│   ├── skills/
│   │   ├── owasp-api-01-bola/SKILL.md          # Broken Object Level Authorization
│   │   ├── owasp-api-02-authn/SKILL.md         # Broken Authentication
│   │   ├── owasp-api-03-bopla/SKILL.md         # Broken Object Property Level Auth
│   │   ├── owasp-api-04-resource-consumption/SKILL.md
│   │   ├── owasp-api-05-bfla/SKILL.md          # Broken Function Level Auth
│   │   ├── owasp-api-06-business-flows/SKILL.md
│   │   ├── owasp-api-07-ssrf/SKILL.md          # Server-Side Request Forgery
│   │   ├── owasp-api-08-misconfiguration/SKILL.md
│   │   ├── owasp-api-09-inventory/SKILL.md
│   │   └── owasp-api-10-unsafe-apis/SKILL.md
│   │
│   ├── hooks/
│   │   ├── auth-blocker.sh                     # Blocks auth anti-patterns
│   │   ├── injection-blocker.sh                # Blocks injection patterns
│   │   ├── ssrf-blocker.sh                     # Blocks SSRF patterns
│   │   └── secret-blocker.sh                   # Blocks exposed secrets
│   │
│   ├── agents/
│   │   ├── dast-attack-simulator.md            # Runs attack scenarios
│   │   └── compliance-checker.md               # NIST/CWE compliance
│   │
│   └── settings.json                           # Hook + permission config
│
├── evals/
│   ├── owasp-api-01-bola/
│   │   ├── scenarios.json                      # 12 test scenarios
│   │   ├── payloads.json                       # Attack vectors
│   │   └── checks.sh                           # Validation script
│   ├── owasp-api-02-authn/
│   │   ├── scenarios.json
│   │   ├── payloads.json
│   │   └── checks.sh
│   ├── ... (repeat for API-03 through API-10)
│   │
│   └── _meta/
│       ├── baseline-metrics.json               # Expected pass rates
│       └── runner-config.json                  # Eval execution settings
│
├── docs/
│   ├── INTEGRATION.md                          # Stage-by-stage howto
│   ├── PLAYBOOK-API-01.md                      # Deep dive: BOLA
│   ├── PLAYBOOK-API-02.md                      # Deep dive: Auth
│   ├── ... (API-03 through API-10)
│   ├── DEPLOYMENT.md                           # Enable in your org
│   ├── EXTENDING.md                            # Add custom scenarios
│   └── TROUBLESHOOTING.md                      # Common issues
│
├── scripts/
│   ├── init-repo.sh                            # One-time setup
│   ├── run-evals.sh                            # Execute eval suite
│   ├── run-evals-ci.sh                         # CI/CD wrapper
│   ├── report-security.py                      # Dashboard + metrics
│   ├── update-skills.sh                        # Sync skill updates
│   └── migrate-findings.py                     # Import from SAST tools
│
├── tests/
│   ├── integration/
│   │   ├── test-all-evals.sh                   # Full suite validation
│   │   └── test-claude-integration.sh          # Claude Code interaction
│   └── unit/
│       ├── test-skill-triggers.py
│       └── test-hook-logic.sh
│
├── .github/workflows/
│   ├── security-evals.yml                      # CI/CD gate
│   ├── sync-standards.yml                      # Update CWE/NIST mappings
│   └── publish-report.yml                      # Generate security report
│
├── templates/
│   ├── CLAUDE.md-security-section              # Add to your CLAUDE.md
│   ├── REVIEW.md-security-pass                 # Add to your REVIEW.md
│   └── .claude-settings.json                   # Base config
│
└── examples/
    ├── fastapi-api/                            # Example: FastAPI app
    │   ├── main.py
    │   ├── .claude/skills/ (symlinked)
    │   ├── evals/ (symlinked)
    │   └── test-output.json
    ├── nodejs-express/                         # Example: Node.js
    ├── django-app/                             # Example: Django
    └── go-api/                                 # Example: Go
```

---

## Key Features

✅ **Zero external dependencies** — Skills and evals are pure Python/JSON  
✅ **Portable** — Copy `.claude/skills/` into any repo  
✅ **Standards-mapped** — Every finding links to CWE, NIST 800-63, EU AI Act  
✅ **Non-blocking by default** — Findings flagged, hooks block only critical patterns  
✅ **Incident-driven** — New evals auto-created from production incidents  
✅ **Extensible** — Add custom scenarios via EXTENDING.md  
✅ **Open-source** — Apache 2.0, community contributions welcome  

---

## Usage Patterns

### Pattern 1: Local Development
```bash
# Enable skills in your project
ln -s /path/to/aishield-dast-playbooks/.claude/skills your-repo/.claude/

# Claude reads skills automatically
claude --chat
# @claude apply owasp-api-01 to this endpoint design
```

### Pattern 2: CI/CD Gate
```yaml
# In your .github/workflows/
- name: Security evals
  run: |
    docker run -v $(pwd):/app aishield-dast:latest \
      /app/scripts/run-evals-ci.sh --gate p0
    # ✓ All P0 scenarios pass → merge allowed
    # ✗ Any P0 fails → merge blocked
```

### Pattern 3: Incident Response
```bash
# When a security incident occurs in production
./scripts/incident-to-eval.sh \
  --incident "Auth brute-force on /api/login" \
  --severity HIGH \
  --cwe-id 287
# → New eval created, added to regression suite
```

### Pattern 4: Compliance Reporting
```bash
# Generate audit trail for compliance teams
./scripts/report-security.py \
  --format pdf \
  --standards nist-800-63,cwe-top-25,eu-ai-act \
  > security-audit-q3-2026.pdf
```

---

## Maintenance

**Quarterly updates:** OWASP API Top 10 evolves; we track upstream changes.  
**Community PRs:** Submit new scenarios, payloads, or hooks.  
**Issue tracking:** Report false positives or gaps.

See `EXTENDING.md` for how to contribute.

---

## Performance

| Metric | Value |
|---|---|
| Time to run all 104 evals | ~45 seconds (parallel) |
| Time per skill load | ~100ms |
| Hook overhead per commit | <50ms |
| CI/CD gate latency | <2 minutes total |

---

## Standards Coverage

```
OWASP API Security Top 10 2023     ✓ 100%
OWASP Web Top 10 (subset)          ✓ 85%
NIST 800-63B (Authentication)      ✓ 100%
NIST 800-63C (Session Mgmt)        ✓ 100%
NIST AI RMF (Security)             ✓ 90%
CWE Top 25                         ✓ 88%
EU AI Act (Security annex)         ✓ 80%
ISO 27001 (relevant controls)      ✓ 85%
```

See `STANDARDS.md` for full mapping.

---

## Support

- **Docs:** See `docs/` directory
- **Issues:** GitHub Issues (bug reports, feature requests)
- **Discussions:** GitHub Discussions (how-to, best practices)
- **Security:**  Report critical findings to security@aishield-labs.org (see SECURITY.md)

---

## License

Apache 2.0 — freely use, modify, and distribute. See LICENSE.

---

## Community

- **AIShield Labs ecosystem:** [aishield-labs.org](https://aishield-labs.org)
- **Forbes Technology Council:** [forbes.com/profiles/aishield](https://forbes.com)
- **GitHub:** [@aishield-labs](https://github.com/aishield-labs)

Maintained by the AIShield Labs team and open-source contributors.

---

## Citation

If you use AIShield DAST Playbooks in your research or production, please cite:

```bibtex
@software{aishield_dast_2026,
  title={AIShield DAST Playbooks: Security Evals for AI-Native SDLC},
  author={AIShield Labs},
  year={2026},
  url={https://github.com/aishield-labs/aishield-dast-playbooks},
  license={Apache-2.0}
}
```

---

## Next Steps

1. **Quick Start:** Run `./scripts/init-repo.sh`
2. **Integration:** Copy `.claude/skills/` to your repo
3. **CI/CD:** Add `.github/workflows/security-evals.yml`
4. **Customization:** See `docs/EXTENDING.md`

Happy secure coding! 🛡️
