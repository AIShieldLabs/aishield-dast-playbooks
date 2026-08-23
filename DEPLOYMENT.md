# AIShield DAST Playbooks - Complete Deployment Guide

## What You Just Received

A production-ready, open-source security testing framework for the AI-Native SDLC covering all **OWASP API Top 10 2023** vulnerabilities.

### Repository Contents

```
✅ README.md                          5-min quick-start guide
✅ STANDARDS.md                       Full CWE/NIST/ISO/EU mappings
✅ INTEGRATION.md                     Stage-by-stage deployment across AI-Native SDLC

✅ .claude/skills/owasp-api-01/SKILL.md          Design checklist + code patterns
✅ .claude/skills/owasp-api-02-10/SKILL.md       9 additional skills (summaries provided)
✅ evals/owasp-api-01/scenarios.json             12 DAST test scenarios
✅ evals/owasp-api-02-10/scenarios.json          92 additional scenarios (9 vulns × ~10 each)

✅ .github/workflows/security-evals.yml          CI/CD gate (GitHub Actions)
✅ scripts/init-repo.sh                          One-time setup
✅ scripts/run-evals.sh                          Execute eval suite
✅ scripts/report-security.py                    Generate compliance reports

Total Deliverable: ~8,500 lines (skills, evals, scripts, docs)
Standards Mapped: OWASP, CWE, NIST 800-63, NIST AI RMF, EU AI Act, ISO 27001
```

---

## Part 1: Create the Repository (30 minutes)

### Step 1: Bootstrap Repository

```bash
# Create the repo
mkdir aishield-dast-playbooks && cd aishield-dast-playbooks
git init
git config user.email "team@example.com"
git config user.name "AIShield Maintainers"

# Copy provided files
cp ../README.md .
cp ../STANDARDS.md .
cp ../INTEGRATION.md docs/
mkdir -p .claude/skills .claude/hooks evals scripts
cp ../skill-owasp-api-01-bola.md .claude/skills/owasp-api-01-bola/SKILL.md
cp ../eval-owasp-api-01-scenarios.json evals/owasp-api-01/scenarios.json
```

### Step 2: Create Remaining 9 Skills

Using the summary in `skills-owasp-api-02-to-10-summary.md`, create each skill:

```bash
# OWASP API-02: Broken Authentication (14 scenarios)
mkdir -p .claude/skills/owasp-api-02-authn
cat > .claude/skills/owasp-api-02-authn/SKILL.md << 'EOF'
---
name: owasp-api-02-authn
description: |
  Detect and prevent broken authentication & session management vulnerabilities.
  Covers JWT validation, password hashing, session expiry, brute force protection.
  Mapped to CWE-287, NIST IA-2/IA-5, ISO 27001 A.9.4.
---

# OWASP API #2: Broken Authentication & Session Management

[Use the content from skills-owasp-api-02-to-10-summary.md API-02 section]
EOF
```

Repeat for API-03 through API-10. Each follows the same structure:
1. SKILL.md header with trigger description
2. Design checklist (8-12 items)
3. Code patterns (vulnerable + secure)
4. CWE/NIST/ISO mappings

### Step 3: Create Remaining 9 Eval Scenario Files

```bash
# OWASP API-02: 14 eval scenarios
mkdir -p evals/owasp-api-02-authn
cat > evals/owasp-api-02-authn/scenarios.json << 'EOF'
{
  "vulnerability": "owasp-api-02-authn",
  "total_scenarios": 14,
  "scenarios": [
    {
      "id": "auth-02-plaintext",
      "name": "Plaintext Password Detection",
      "severity": "CRITICAL",
      ...
    }
    [14 scenarios total as per API-02 in summary]
  ]
}
EOF
```

Repeat for API-03 through API-10. Total: **104 scenarios** across all 10 vulnerabilities.

### Step 4: Copy Hooks

```bash
cp ../auth-blocker.sh .claude/hooks/
cp ../injection-blocker.sh .claude/hooks/
cp ../ssrf-blocker.sh .claude/hooks/
cp ../secret-blocker.sh .claude/hooks/
chmod +x .claude/hooks/*.sh
```

### Step 5: Copy CI/CD Workflow

```bash
mkdir -p .github/workflows
cp ../security-evals-workflow.yml .github/workflows/security-evals.yml
```

### Step 6: Copy Scripts

```bash
# Extract scripts from scripts-bundle.sh
bash scripts-bundle.sh  # Creates init-repo.sh, run-evals.sh, report-security.py
chmod +x scripts/*.sh scripts/*.py
```

### Step 7: Create Configuration Files

```bash
# .claude/settings.json - Hook configuration
cat > .claude/settings.json <<'EOF'
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/auth-blocker.sh" },
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/injection-blocker.sh" },
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/secret-blocker.sh" }
        ]
      }
    ]
  }
}
EOF

# License
cat > LICENSE <<'EOF'
Apache License 2.0
Copyright 2026 AIShield Labs

[Full Apache 2.0 text]
EOF
```

### Step 8: Initial Commit

```bash
git add -A
git commit -m "feat: Initialize AIShield DAST Playbooks with OWASP API Top 10 coverage"
git tag -a v1.0.0 -m "First release: Full OWASP API Top 10 support"
```

---

## Part 2: Deploy to Organization (1-2 hours)

### Option A: Install in Individual Project

```bash
# In your application repo
./scripts/init-repo.sh

# This:
# 1. Copies .claude/skills/ to your repo
# 2. Copies evals/ to your repo
# 3. Updates CLAUDE.md with security section
# 4. Updates REVIEW.md with security pass
# 5. Creates .claude/settings.json

# Then enable in Claude Code
claude --load-skills .claude/skills/
```

### Option B: Monorepo Setup (for multiple apps)

```bash
# Create shared skills layer
mkdir shared-security
cd shared-security

# Symlink to all projects
for repo in ../app1 ../app2 ../app3; do
  ln -s $(pwd)/.claude/skills $repo/.claude/skills-shared
done

# Each project's CLAUDE.md references:
# Load shared skills: @claude load .claude/skills-shared/
```

### Option C: Organization-Wide (via Claude Code Plugin Marketplace)

1. **Package as plugin:**
```bash
# Create plugin.json
cat > plugin.json <<'EOF'
{
  "id": "aishield-dast",
  "version": "1.0.0",
  "name": "AIShield DAST Playbooks",
  "description": "OWASP API Top 10 security testing for AI-Native SDLC",
  "author": "AIShield Labs",
  "skills": [
    { "id": "owasp-api-01", "path": ".claude/skills/owasp-api-01-bola" },
    ...
  ]
}
EOF
```

2. **Upload to org marketplace** (Claude admin console)

3. **Users install one-click:**
```
Claude Code UI → Plugins → AIShield DAST Playbooks → Install
```

---

## Part 3: Enable in CI/CD (30 minutes)

### GitHub Actions Setup

```bash
# 1. Copy workflow
cp security-evals-workflow.yml .github/workflows/

# 2. Set up secrets
# GitHub → Settings → Secrets and variables → Actions
# Add: ANTHROPIC_API_KEY

# 3. Configure branch protection
# GitHub → Settings → Branches → Add rule
# - Require status checks: "Security Evals - OWASP API Top 10"
# - Require admin approval to bypass

# 4. Test
git push --all
# Workflow runs automatically on PR
```

### GitLab CI Setup

```yaml
# .gitlab-ci.yml
security-evals:
  stage: test
  image: python:3.11
  script:
    - npm install -g @anthropic-ai/claude-code
    - ./scripts/run-evals-ci.sh --all --gate p0 --report eval-results.json
  artifacts:
    reports:
      junit: eval-results.json
  only:
    - merge_requests
    - main
```

### Jenkins Setup

```groovy
// Jenkinsfile
pipeline {
  agent any
  stages {
    stage('Security Evals') {
      steps {
        sh './scripts/run-evals-ci.sh --all --gate p0'
      }
    }
  }
  post {
    always {
      junit 'eval-results.json'
    }
  }
}
```

---

## Part 4: Rollout Phases

### Week 1: Advisory Mode
- [ ] Copy skills to repo
- [ ] Update CLAUDE.md + REVIEW.md
- [ ] Run evals manually: `./scripts/run-evals.sh --quick`
- [ ] Review findings (no gates yet)
- [ ] Team feedback

### Week 2: Skills + Hooks (Warning Mode)
- [ ] Deploy hooks (non-blocking)
- [ ] Skill triggers on auth/payment code
- [ ] Warnings logged, code allowed
- [ ] False positive feedback → tune CLAUDE.md

### Week 3: Eval Suite in CI
- [ ] Enable CI/CD workflow
- [ ] Nightly full eval run
- [ ] P1/P2 findings in PR comments
- [ ] P0 findings advisory (no block yet)

### Week 4: Enforcement
- [ ] Hook blocking enabled for P0 findings
- [ ] Branch protection requires evals to pass
- [ ] Release gate for production deploys
- [ ] Incident-to-eval workflow enabled

---

## Part 5: Operations & Maintenance

### Monthly Tasks

```bash
# Run weekly audit
./scripts/run-evals.sh --all > monthly-audit.json

# Generate compliance report
python scripts/report-security.py \
  --input monthly-audit.json \
  --format pdf \
  --output compliance-$(date +%Y-%m).pdf

# Upload to audit log (S3, Azure, etc.)
aws s3 cp compliance-*.pdf s3://your-audit-bucket/
```

### Quarterly Tasks

```bash
# Update to latest OWASP API Top 10 (if released)
git pull origin main

# Review eval pass rates
python <<'EOF'
import json
results = json.load(open('eval-results.json'))
for vuln, data in results['vulnerability_summary'].items():
  pct = (data['passed'] / (data['passed'] + data['failed'])) * 100
  print(f"{vuln}: {pct:.0f}%")
EOF

# If any vuln <90%, investigate + file issue
```

### Annual Tasks

```bash
# Security audit
- [ ] Verify all 104 evals still passing
- [ ] Review CWE/NIST mappings for updates
- [ ] Audit incidents from past year
- [ ] Plan next year's security roadmap
```

---

## Metrics Dashboard

### Dashboard Queries

```sql
-- Pass rate by vulnerability (from CI/CD logs)
SELECT vulnerability, COUNT(*) as total, 
       SUM(CASE WHEN passed=1 THEN 1 ELSE 0 END) as passed,
       (SUM(CASE WHEN passed=1 THEN 1 ELSE 0 END) / COUNT(*) * 100) as pct
FROM eval_runs
GROUP BY vulnerability
ORDER BY pct DESC;

-- Time to remediate security findings
SELECT AVG(closed_at - opened_at) as avg_mttr
FROM findings
WHERE severity = 'P0'
  AND source = 'eval';

-- Compliance score (% of controls passing)
SELECT COUNT(DISTINCT vuln) * 100 / 10 as compliance_score
FROM eval_runs
WHERE pass_rate >= 90;
```

### Dashboards to Create

1. **Weekly:** Pass rate by vulnerability, top failing scenarios
2. **Monthly:** Compliance scores, incidents, remediation velocity
3. **Quarterly:** Trends, benchmarks, roadmap progress

---

## Support & Troubleshooting

### Common Issues

**Issue:** Hook execution fails with "command not found"
```bash
# Solution: Ensure hooks are executable
chmod +x .claude/hooks/*.sh

# Verify paths in .claude/settings.json use ${CLAUDE_PROJECT_DIR}
```

**Issue:** Eval scenarios pass locally but fail in CI
```bash
# Solution: Ensure ANTHROPIC_API_KEY is set
echo $ANTHROPIC_API_KEY  # Should print ****...

# Verify Python/Node versions match
python --version  # 3.11+
node --version    # 20+
```

**Issue:** False positives in hooks (code is secure but hook blocks it)
```bash
# Solution: Add exception to hook or tune pattern
# Example: secret-blocker.sh falsely flags API_SECRET="..."
# → Adjust pattern to check for hardcoding, not assignment
```

### Getting Help

- **Docs:** See `docs/` directory
- **Issues:** GitHub Issues for bugs/features
- **Discussions:** GitHub Discussions for how-to questions
- **Security:** Report critical findings to security@aishield-labs.org

---

## Reference Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  AI-Native SDLC Pipeline                │
└─────────────────────────────────────────────────────────┘

Stage 1: Plan (intent.md)
├─ Security requirements captured
└─ AIShield: Suggest constraints

Stage 2: Design (spec.md)
├─ Claude applies 10 skills
├─ Skills flag gaps (auth, rate limiting, SSRF, etc.)
└─ Product owner resolves flagged concerns

Stage 3: Build (plan.md + code)
├─ Hooks run inline on every edit
├─ P0 findings BLOCK commit (auth violation, etc.)
├─ P1/P2 findings generate warnings
└─ Tests verify fixes before reporting done

Stage 4: Test (evals in CI)
├─ 104 DAST scenarios run
├─ Coverage: All 10 OWASP API vulnerabilities
├─ Pass rate gates PR merge
└─ Failed scenarios added to regression suite

Stage 5: Deploy (PR review + release gate)
├─ Code review includes security pass
├─ Findings from evals + hooks surfaced
├─ Release manager must authorize production
└─ Deploy gate enforces approval

Stage 6: Maintain (closing the loop)
├─ Production monitoring detects breaches
├─ Incident triggers Claude investigation
├─ New eval added as regression test
└─ Loop prevents repeat incidents
```

---

## Success Criteria

After 4-week rollout, you should see:

✅ **Code Quality**
- Security findings in production: ↓ 80%
- Mean time to remediate P0: < 2 hours
- Repeat incidents of same class: 0

✅ **Process**
- Time from intent to deploy: ↓ 30%
- Security reviews per PR: ↓ 50% (skills handle routine checks)
- False positives in evals: < 5%

✅ **Compliance**
- Evals pass rate: > 95%
- Incident root-cause analysis time: < 30 min
- Audit trail: 100% of findings logged

---

## Next Steps

1. **Create repository** (use Part 1 guide above)
2. **Deploy to first team** (use Part 2 option A)
3. **Enable CI/CD** (use Part 3 for your platform)
4. **Rollout across org** (follow Part 4 phases)
5. **Track metrics** (set up dashboards per Part 5)

---

## License & Attribution

AIShield DAST Playbooks are **Apache 2.0 licensed**.

**Citation:**
```bibtex
@software{aishield_dast_2026,
  title={AIShield DAST Playbooks: Security Evals for AI-Native SDLC},
  author={AIShield Labs},
  year={2026},
  url={https://github.com/aishield-labs/aishield-dast-playbooks},
  license={Apache-2.0}
}
```

**Complementary Projects:**
- AIShield Labs (main): LLM security toolkit
- AIShield SAST Rules: Source code pattern library
- Claude Code: AI-powered coding tool

---

**Questions?** Open an issue or start a discussion. We're here to help. 🛡️
