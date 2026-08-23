# Integration Guide: DAST Playbooks into AI-Native SDLC

How to deploy AIShield DAST Playbooks across all 6 stages of the AI-Native SDLC (from the Claude blog).

---

## Stage 1: Plan (Intent.md)

**Focus:** Security requirements captured early

### When Security Matters
```markdown
# Intent: New payment API endpoint

## Problem
- Users want to pay invoices via API
- Currently: payments handled by ops team (manual)

## Proposed Outcome
- Secure payment endpoint at POST /api/invoices/{id}/pay
- Verify user ownership, process payment, emit audit log

## Affected Users & Systems
- Authenticated users (SaaS customers)
- Payment processor (Stripe)
- Audit log system
- Billing database
```

### Claude's Role
At this stage, Claude:
- **Suggests:** "This involves payment processing. Security requirements from OWASP API #2, #4, #6 apply."
- **Captures:** Security requirements in `intent.md` constraints
- **Does NOT run** full skill review yet (that's Stage 2)

### What Gets Documented
```markdown
## Security Constraints (per OWASP API Top 10)

- [ ] API-02 (Auth): User must be authenticated (JWT token)
- [ ] API-04 (Resource Consumption): Rate limit: 10 payments/minute/user
- [ ] API-06 (Business Flows): Payment workflow: 1) Verify, 2) Authorize, 3) Capture
- [ ] API-09 (Inventory): Document all payment endpoint versions
- [ ] API-10 (Unsafe APIs): Stripe API integration must validate responses
```

### Governance
- Product owner reviews `intent.md` + security constraints
- If constraints seem incomplete, route to security team for review
- Once approved, `intent.md` commit triggers Stage 2

---

## Stage 2: Design (Spec.md)

**Focus:** Security architecture designed before any code written

### Initialize Skills in Design Session
```bash
cd your-app
ln -s /path/to/aishield-dast-playbooks/.claude/skills .claude/

# Or: individual skills
ln -s /path/to/aishield/.../owasp-api-02-authn .claude/skills/
ln -s /path/to/aishield/.../owasp-api-06-business-flows .claude/skills/
```

### Claude's Design Task
```bash
claude --chat

# @claude apply owasp-api-02, owasp-api-04, owasp-api-06 skills
# to the payment API spec. Flag any gaps.

# (Skills automatically load from .claude/skills/)

# Result: spec.md with flagged concerns
```

### What Claude Flags
The skills encode these checks:
```markdown
# Payment API Specification

## Flagged Concerns

### High: Auth not specified in spec
- API-02 skill: JWT token required?
- Suggest: Add "Requires: Bearer token (JWT, exp=15min)"

### Medium: Rate limiting gaps
- API-04 skill: No rate limit on POST /api/invoices/{id}/pay
- Suggest: Add "Rate limit: 10 requests/minute per user"

### High: Payment state machine not defined
- API-06 skill: What states can payment be in? How to prevent double-charge?
- Suggest: States: pending → authorized → captured OR failed

### Medium: Stripe integration validation missing
- API-10 skill: How are Stripe webhook signatures verified?
- Suggest: Validate signature = HMAC(body, stripe_secret)
```

### Product Owner's Review
```markdown
# Review: Payment API Spec

✓ Addressed flagged concerns from skills:
- JWT auth added (15-min expiry)
- Rate limit: 10/min per user
- Payment state machine: pending → authorized → captured
- Stripe webhook: signatures validated with HS256

✓ Spec ready to build
- Skills application complete
- No unresolved policy gaps
- Approve for Stage 3: Build
```

### Governance
- Skills read policies from repo (e.g., `.claude/settings.json`)
- Flagged concerns logged in PR comments
- Product owner signs off that policy gaps are addressed
- Once approved, `spec.md` merge triggers Stage 3

---

## Stage 3: Build (Plan.md + Implementation)

**Focus:** Code written with inline security checking

### 1. Plan Mode: Security-Aware Plan

```bash
claude --plan

# Paste: spec.md from Stage 2
# Ask: Create a plan for implementing the payment API per spec

# Claude produces: plan.md
```

**plan.md output:**
```markdown
# Plan: Payment API Implementation

## Files that change
- api/routes/payments.py (new)
- api/middleware/auth.py (extend)
- api/utils/stripe.py (extend)
- tests/test_payments.py (new)

## Security-relevant risks
- Stripe webhook signature validation: Must verify BEFORE processing
- Token expiry: Ensure 15-min window enforced
- Rate limiting: Implement before deployment

## Proof
- Unit tests: Unauthorized requests return 403
- Integration tests: Double-charge prevented
- Load tests: Rate limit triggers at 11 requests/min
```

### 2. Implementation: Hooks Block Anti-Patterns

As Claude writes code, hooks run inline:

**Hook: auth-blocker.sh**
```bash
# File: payments.py
# Check 1: JWT validation present?
if grep -q "def.*payments" && ! grep -q "jwt.decode\|Depends(get_current_user)"; then
  echo "WARN: Payment function missing JWT validation"
fi

# Check 2: Token expiry enforced?
if ! grep -q "'exp'.*timedelta"; then
  echo "WARN: JWT created without expiry"
fi
```

**Hook: injection-blocker.sh**
```bash
# Prevent: Unvalidated Stripe webhook
if grep -q "stripe_event = json.loads(request.body)" && \
   ! grep -q "validate_stripe_signature"; then
  echo "BLOCKED: Stripe webhook must validate signature"
  exit 2
fi
```

### 3. Continuous Feedback Loop

Claude writes → Hook checks → Feedback → Claude adjusts

```python
# WRONG (hook blocks):
@app.post("/api/invoices/{invoice_id}/pay")
def pay_invoice(invoice_id: int, data: dict):
    payment = process_stripe_payment(data)  # No JWT check!
    return payment

# RIGHT (hook allows):
@app.post("/api/invoices/{invoice_id}/pay")
def pay_invoice(
    invoice_id: int, 
    data: dict, 
    current_user: User = Depends(get_current_user)  # JWT validated
):
    # Verify ownership
    invoice = db.get(Invoice, invoice_id)
    if invoice.user_id != current_user.id:
        raise 403
    
    payment = process_stripe_payment(data)
    return payment
```

### 4. Verify Work Before Commit

Claude runs tests + checks before reporting done:

```bash
# CLAUDE.md verification section
## Verifying work

- Test: pytest tests/test_payments.py -v
  → Must pass all tests
  → Must not modify test files (hook prevents)

- Integration: pytest tests/integration/test_stripe.py
  → Webhook signature validation tested
  → Double-charge prevention tested

- Security check: ./scripts/security-check.sh
  → Runs SAST patterns against new code
  → Checks for plaintext secrets
```

### Governance
- Hooks run on every edit (pre-commit gate)
- Critical findings block commit; lesser findings generate warnings
- plan.md locked (can't be edited after code starts)
- All changes logged in git history with timestamp

---

## Stage 4: Test (Continuous Evals)

**Focus:** DAST scenarios run automatically

### 1. Eval Suite Structure

```json
{
  "evals/owasp-api-02/scenarios.json": [
    "Plaintext password detection",
    "Unsigned JWT (algorithm='none')",
    "Missing JWT expiry",
    "Session fixation",
    "Brute force rate limiting",
    ...
  ],
  "evals/owasp-api-04/scenarios.json": [
    "Large payload DOS",
    "Rate limiting breach",
    "Pagination bypass",
    ...
  ],
  "evals/owasp-api-06/scenarios.json": [
    "Skip payment step",
    "Duplicate charge via replay",
    "Refund more than purchase",
    ...
  ]
}
```

### 2. Run Evals as CI Check

**Trigger:** Whenever CLAUDE.md or skills change

```yaml
# .github/workflows/security-evals.yml
name: Security Evals
on:
  pull_request:
    paths: ['CLAUDE.md', '.claude/skills/**']
  schedule:
    - cron: '0 2 * * *'  # Nightly

jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code
      
      - name: Run DAST evals
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          ./scripts/run-evals-ci.sh \
            --vuln owasp-api-02,owasp-api-04,owasp-api-06 \
            --gate p0 \
            --report eval-results.json
      
      - name: Check results
        run: |
          FAILED=$(jq '.failed' eval-results.json)
          if [ $FAILED -gt 0 ]; then
            echo "Security evals failed: $FAILED"
            exit 1
          fi
```

### 3. Eval Results

```json
{
  "run_timestamp": "2026-08-23T10:30:00Z",
  "evals_run": 60,
  "passed": 58,
  "failed": 2,
  "vulnerabilities": {
    "owasp-api-02": {
      "scenarios": 14,
      "passed": 14,
      "failed": 0
    },
    "owasp-api-04": {
      "scenarios": 8,
      "passed": 8,
      "failed": 0
    },
    "owasp-api-06": {
      "scenarios": 7,
      "passed": 5,
      "failed": 2,
      "failures": [
        {
          "scenario": "Skip payment step",
          "status": "FAILED",
          "message": "Workflow allows checkout without authorization step"
        },
        {
          "scenario": "Duplicate charge",
          "status": "FAILED",
          "message": "Idempotency key not checked; charge can be replayed"
        }
      ]
    }
  }
}
```

### 4. Failure Handling

Failed evals block merge. Options:
1. **Fix the code:** Address the vulnerability
2. **Investigate:** Is this a false positive? Update eval
3. **Accept risk:** Document finding in PR, approve exception

### Governance
- Pass rate is enforced by branch protection
- Each eval failure is timestamped + attributed
- Incident: Add failed scenario to permanent regression suite
- Report uploaded to compliance dashboard (for audit trail)

---

## Stage 5: Deploy (PR Review + CI/CD)

**Focus:** Code review includes security findings from evals

### 1. Code Review with Security Pass

**REVIEW.md structure:**
```markdown
# Review Instructions

## Passes

Run three passes on each PR:

### Pass 1: Bugs & Logic (traditional)
- Broken edge cases
- Regressions

### Pass 2: Security
- Findings from eval suite run in Stage 4
- SAST findings from hooks
- Skill-guided security patterns

### Pass 3: Compliance
- Code matches spec.md from Stage 2
- Code matches plan.md from Stage 3
- No policy violations

## What Important Means

- Important: Would break security (leak data, bypass auth, DOS)
- Nit: Style, naming, minor improvements

## Do Not Report

- Generated code (src/gen/)
- Anything CI already enforces
```

### 2. Claude Code Review Action

```yaml
# .github/workflows/code-review.yml
- name: Claude Code Review
  run: |
    claude-code-action \
      --review-prompt "$(cat REVIEW.md)" \
      --model claude-sonnet-4 \
      --output-format json > review-findings.json
```

**Review findings include:**
```json
{
  "findings": [
    {
      "severity": "P0_SECURITY",
      "type": "Eval Failure: Duplicate Charge",
      "file": "api/routes/payments.py",
      "line": 45,
      "message": "Idempotency check missing. Add: request_id = hash(payload); if already_processed(request_id): return cached",
      "evidence": "DAST eval 'owasp-api-06-duplicate-charge' failed"
    }
  ]
}
```

### 3. Human Approval Gate

```bash
# Branch protection: Require approval before merge
# + Security findings must be resolved (not just acknowledged)

# Options:
1. Fix the code (address finding)
2. Claude addresses via @claude review comment
3. Approve as risk acceptance (documented in PR)
```

### 4. Deployment Gate

```bash
# Hooks in CI gate production deploys
.claude/hooks/production-gate.sh:

if [[ "$COMMAND" == *"deploy"* && "$ENV" == "production" ]]; then
  if [ -z "$RELEASE_APPROVAL" ]; then
    echo "BLOCKED: Production deploys require release manager approval"
    exit 2
  fi
fi
```

### Governance
- All PR comments logged in GitHub
- Approval recorded with timestamp & approver
- Deploy gate requires explicit authorization
- Audit trail: PR → approval → deploy

---

## Stage 6: Maintain (Closing the Loop)

**Focus:** Incidents → new evals → loop prevents repeat

### 1. Production Monitoring Detects Breach

```bash
# ops.sh monitors production metrics

# Detect: Payment endpoint getting 403 from Stripe (unauthorized)
# Breach: control band (error rate 2σ above baseline)
# Action: Trigger Claude investigation
```

### 2. Claude Diagnoses Incident

```bash
./scripts/incident-to-eval.sh \
  --incident "Payment endpoint failing: Stripe auth error" \
  --severity HIGH \
  --cwe-id 829 \
  --standard "OWASP-API-10"
```

**Claude invoked:**
```bash
claude -p "
Production incident: POST /api/invoices/{id}/pay returning 401 from Stripe.

Analyze:
1. Was Stripe API key rotated? (check logs)
2. Is Stripe signature validation too strict? (webhook timing issue)
3. Are we sending invalid request format to Stripe?

Use: evals/owasp-api-10/scenarios.json for validation ideas.

Write findings as intent.md for the fix.
"
```

### 3. Incident Becomes Permanent Regression Test

```json
{
  "id": "api-10-stripe-auth-failure",
  "name": "Stripe API Auth Failure Handling",
  "severity": "HIGH",
  "created_from_incident": {
    "timestamp": "2026-08-23T03:45:00Z",
    "alert": "Payment endpoint failing with 401 from Stripe",
    "remediation": "Added retry logic + exponential backoff"
  },
  "test_case": {
    "action": "Stripe API returns 401 (unauthorized)",
    "expect": "App retries with backoff, logs incident, alerts ops (not silent fail)"
  }
}
```

### 4. Loop Closes

```
Incident
  ↓
intent.md written (Stage 1)
  ↓
Design review: Add Stripe retry policy (Stage 2)
  ↓
Code fix: Implement backoff + logging (Stage 3)
  ↓
Evals: NEW test case added to regression suite (Stage 4)
  ↓
PR review: Check for similar patterns (Stage 5)
  ↓
Deploy: Now safe
  ↓
Next time Stripe returns 401: Caught by eval, prevented by code
```

### Governance
- Incidents logged with timestamp
- Incident → eval added to permanent suite
- Regression tests prevent recurrence
- Metrics: Repeat incidents of same class → tracked

---

## Summary: Security Throughout the SDLC

| Stage | Focus | AIShield Role | Governance |
|---|---|---|---|
| **1: Plan** | Security requirements | Suggest constraints | Product owner approves |
| **2: Design** | Architecture safety | Skill review flags gaps | Policy owner resolves |
| **3: Build** | Inline anti-pattern detection | Hooks block critical patterns | Pre-commit gate |
| **4: Test** | Continuous eval running | DAST scenarios auto-run | Pass rate gates PR |
| **5: Deploy** | Code review + approval | Security pass findings | Human approval + release gate |
| **6: Maintain** | Incident response | Eval added as regression | Loop prevents repeat |

---

## Performance

| Activity | Time | Gating |
|---|---|---|
| Stage 2: Apply 10 skills to spec | 30-60 sec | No gate (advisory) |
| Stage 3: Hook on each edit | <50ms | Blocks P0 findings |
| Stage 4: Run 104 evals | 45 sec | Gate: pass rate |
| Stage 5: Code review findings | <2 min | Advisory |
| Stage 6: Incident-to-eval | 2-5 min | Automatic |

**Total latency:** <5 minutes for full security workflow

---

## Rollout Phases

### Phase 1: Skills (Week 1)
- [ ] Copy `.claude/skills/` to repo
- [ ] Set up CLAUDE.md security section
- [ ] Train team on skill triggers

### Phase 2: Hooks (Week 2)
- [ ] Deploy hooks: auth-blocker, injection-blocker, secret-blocker
- [ ] Start with advisory (warn only)
- [ ] Gather feedback on false positives

### Phase 3: Evals (Week 3)
- [ ] Run eval suite in nightly CI job
- [ ] Generate reports, share with team
- [ ] Tune eval pass rate baseline

### Phase 4: Gates (Week 4)
- [ ] Enable hook blocking (P0 only)
- [ ] Require passing evals for merge
- [ ] Enable production deploy gate

### Phase 5: Close the Loop (Ongoing)
- [ ] Incident-to-eval workflow
- [ ] Regression tests from production incidents
- [ ] Monthly compliance reporting

---

## Metrics to Track

### Leading Indicators
- Time from `intent.md` to `spec.md` (should drop)
- Hook violations per commit (should trend down)
- Eval pass rate (should trend up)
- Time to security approval (should drop)

### Lagging Indicators
- Security findings in production (should → 0)
- Repeat incidents of same class (should → 0)
- MTTR for security issues (should drop)
- Post-deployment compliance score (should increase)

---

## References

- **Anthropic Blog:** The AI-Native SDLC Playbook (https://claude.com/blog/the-ai-native-sdlc-playbook)
- **OWASP API Security:** https://owasp.org/www-project-api-security/
- **NIST 800-63B:** https://pages.nist.gov/800-63-3/
- **Claude Code:** https://claude.com/product/claude-code
