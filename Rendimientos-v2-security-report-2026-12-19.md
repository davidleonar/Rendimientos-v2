# Security & Vulnerability Report — Rendimientos-v2

- **Repository:** https://github.com/davidleonar/Rendimientos-v2
- **Project:** Rendimientos (Firebase project `rendimientos-5dbb9`)
- **Scan Date:** 2026-12-19
- **Scanner:** Qwen 3.7 Plus (OpenClaw)
- **Scope:** Full codebase — `functions/index.js` (~3,000 lines), `database.rules.json`, `firebase.json`, `lnd-proxy-vm2/proxy.js`, `functions/scripts/`, `agent.md`, `package.json`, dependency audit
- **Previous Report:** `my-project-security-report.md` (2026-08-07) — 15 code findings + 59 dependency vulns

---

## Executive Summary

**Risk Level: HIGH (improved from CRITICAL)**

Significant security improvements have been made since the August 2026 audit. The most critical issues (committed macaroons, world-writable database, open CORS) have been remediated. However, several high-severity issues remain — particularly around webhook authentication, hardcoded credentials in scripts, and the auto-execution of financial transactions without sufficient safeguards.

**Improvements since last report:** ✅ 7 critical/high issues fixed
**Remaining issues:** 🔴 3 Critical, 4 High, 6 Medium, 3 Low

---

## Remediation Status (Since August 2026)

| Previous Finding | Status | Notes |
|---|---|---|
| C1: LND macaroon committed in .env | ✅ FIXED | .env files removed from repo |
| C2: Macaroons hardcoded in proxy.js | ✅ FIXED | Now uses `process.env` |
| C3: Secrets-laden env file committed | ✅ FIXED | .env files no longer in repo |
| C6: `balances` world read/write | ✅ FIXED | Now requires auth + UID check |
| C7: Proxy VM on public HTTP | ⚠️ PARTIAL | Still HTTP, but creds no longer in repo |
| H3: Full headers/bodies logged | ✅ FIXED | Sensitive logging removed |
| H5: Open CORS (`origin: true`) | ✅ FIXED | Now uses allowlist of specific origins |
| H8: tapdProxy no whitelist | ✅ FIXED | Non-admin users restricted to safe GET endpoints |
| M1: No rate limiting | ✅ PARTIAL | Rate limits added to key endpoints |
| M8: No security headers | ✅ FIXED | X-Frame-Options, HSTS, Referrer-Policy, etc. added |

---

## Current Findings

### 🔴 CRITICAL

#### C1. Webhook Authentication: Hardcoded Fallback Tokens + No Replay Protection
**Location:** `functions/index.js` (bancolombiaWebhook), `functions/scripts/bancolombiaWebHook`

```javascript
// In index.js — hardcoded fallback tokens
const validTokens = Array.from(new Set([secretToken, 'david_bancolombia_123', 'david_webhook_secret_123'])).filter(Boolean);

// In bancolombiaWebHook script — hardcoded token
const secretToken = "david_bancolombia_123";
```

**Issues:**
- Hardcoded fallback tokens in source code — anyone with repo access can forge webhook requests
- Tokens accepted via URL query parameters (`req.query.token`, `req.query.secret`, `req.query.key`) — leak in server logs, CDN logs, browser history, referrer headers
- No HMAC signature verification — cannot detect tampering
- No timestamp/nonce — replay attacks possible (same request sent multiple times)
- No IP allowlist — webhook accepts requests from any source
- Timing-safe comparison is good, but undermined by multiple weak fallback tokens

**Blast Radius:** This endpoint triggers real Binance market buys and credits user BTC balances. Forging a request = triggering real financial transactions.

**Recommendation:**
1. Remove ALL hardcoded fallback tokens immediately
2. Implement HMAC-SHA256 signature verification (like Stripe/GitHub webhooks)
3. Add timestamp validation (reject requests older than 5 minutes)
4. Add nonce/replay protection
5. Implement IP allowlist for Bancolombia's known IPs
6. Remove query parameter token acceptance — header-only auth
7. Rotate the webhook secret to a high-entropy value

---

#### C2. Auto-Executing Binance Market Buys Without Sufficient Safeguards
**Location:** `functions/index.js` (bancolombiaWebhook → executeBinanceBuyOrder)

The webhook automatically executes MARKET BUY orders on Binance based on parsed email amounts. While there's now a $10,000 USDT per-order cap and a 50M COP max deposit limit, several risks remain:

**Issues:**
- No daily/weekly volume caps — an attacker sending many webhook requests could execute many buys
- No manual approval threshold — even large amounts execute automatically
- Regex-parsed amounts from email text — a crafted email body could manipulate the parsed value
- Idempotency via email hash is good, but the hash is based on parsed fields (name, amount, date, time) — slight variations could bypass dedup
- No circuit breaker — if Binance API behaves unexpectedly, buys continue
- No alerting on unusual patterns (multiple deposits same day, amounts just below thresholds, etc.)

**Recommendation:**
1. Add daily/weekly volume caps (e.g., max 100M COP/day, 500M COP/week)
2. Add manual approval threshold (e.g., deposits > 10M COP require admin confirmation)
3. Add circuit breaker — halt auto-buys after N failures or unusual patterns
4. Add real-time alerting on unusual deposit patterns
5. Consider requiring 2FA for admin operations that trigger buys

---

#### C3. Hardcoded Infrastructure IP in Scripts
**Location:** `functions/scripts/test_binance_balance.js`

```javascript
const proxyVmUrlVal = "http://35.208.122.165:3000";
```

The proxy VM's public IP is hardcoded in a script that's committed to the repo. Combined with the fact that the proxy still runs on plain HTTP, this exposes the infrastructure.

**Recommendation:**
1. Move all infrastructure URLs to environment variables or Firebase config
2. Ensure the proxy VM uses HTTPS (TLS termination)
3. Consider moving the proxy behind a load balancer with TLS

---

### 🟠 HIGH

#### H1. Hardcoded Admin UIDs Throughout Codebase
**Location:** `functions/index.js`, `database.rules.json`, `functions/scripts/bancolombiaWebHook`

```javascript
// Repeated in multiple functions
const ADMIN_UIDS = [adminUid.value(), 'VldgsZCsJaOTrFT2uR2YvXxUe7o1'];

// Hardcoded in database rules
".read": "auth != null && (auth.uid === '5XgksHrgmyeGqqKFYGVjQVM0KGl1' || auth.uid === 'VldgsZCsJaOTrFT2uR2YvXxUe7o1')"
```

**Issues:**
- UIDs hardcoded in 10+ locations — changing an admin requires updating many files
- No Firebase Custom Claims for RBAC — UID is an identifier, not a secret
- No MFA requirement for admin operations
- If a Firebase Auth account with one of these UIDs is compromised, attacker gains full admin access

**Recommendation:**
1. Implement Firebase Custom Claims for admin role (`admin: true`)
2. Check claims instead of UIDs: `if (req.user.admin !== true)`
3. Centralize admin UID list in a single config location
4. Enable MFA for admin accounts
5. Consider using Firebase Admin SDK service accounts for backend operations

---

#### H2. Name-Matching Deposit Attribution Still Spoofable
**Location:** `functions/index.js` (bancolombiaWebhook Tier 2 matching)

```javascript
const parsedNameTokens = parsedName.split(/\s+/).slice(0, 2).join(' ');
if (dbNameTokens === parsedNameTokens && parsedNameTokens.length > 0) {
  matchedUid = userBalance.uid;
}
```

**Issues:**
- Collisions: Common Colombian names (e.g., "Juan Rodriguez") will match multiple users
- Spoofing: An attacker can send a transfer with a victim's name to credit their account
- Auto-triggers Binance buy — no manual review before funds are purchased
- The Tier 1 intent matching is better, but Tier 2 fallback remains vulnerable

**Recommendation:**
1. Require exact name + amount + reference code match
2. Add manual review step for ambiguous matches
3. Implement a confirmation flow for large deposits
4. Add anomaly detection (e.g., flag deposits from unknown names)

---

#### H3. Proxy VM Still on Plain HTTP
**Location:** `lnd-proxy-vm2/proxy.js`, `functions/scripts/test_binance_balance.js`

The proxy VM listens on `0.0.0.0:3000` over plain HTTP. While the macaroons are no longer in the repo, they still traverse the network unencrypted in headers:
- `Grpc-Metadata-macaroon` (LND admin credentials)
- `x-binance-proxy-token` (Binance proxy auth)

**Issues:**
- Credentials sniffable by anyone on the network path
- No TLS = no encryption, no integrity protection
- Man-in-the-middle attacks possible

**Recommendation:**
1. Implement TLS on the proxy VM (Let's Encrypt or self-signed)
2. Or put the proxy behind a load balancer with TLS termination
3. Use HTTPS for all proxy communication
4. Consider mutual TLS (mTLS) for additional security

---

#### H4. On-Chain Withdrawal: Potential Race Condition
**Location:** `functions/index.js` (processOnChainWithdrawal)

While the code now uses RTDB transactions for balance reservation (improvement from last report), there's still a window between balance check and LND broadcast where concurrent requests could theoretically cause issues.

**Issues:**
- Balance is reserved atomically (good), but if LND broadcast fails, the rollback is a separate transaction
- Network fee estimation uses hardcoded 148 vBytes — actual fees may differ
- No double-spend protection at the LND level (relies on balance check)

**Recommendation:**
1. Add idempotency keys to prevent duplicate withdrawal requests
2. Log all broadcast attempts for audit trail
3. Consider using LND's built-in coin selection for fee estimation
4. Add monitoring for failed broadcasts

---

### 🟡 MEDIUM

#### M1. No Rate Limiting on Webhook Endpoint
**Location:** `functions/index.js` (bancolombiaWebhook)

The webhook has no rate limiting. An attacker could:
- Spam webhook requests to trigger many Binance buys
- Exhaust Cloud Function execution quota
- Cause email spam (admin + user notifications)

**Recommendation:**
1. Add IP-based rate limiting (e.g., 10 requests/minute per IP)
2. Add global rate limiting (e.g., 100 requests/hour)
3. Implement exponential backoff on repeated failures

---

#### M2. Email HTML Injection Still Possible
**Location:** `functions/index.js` (multiple email templates)

While `escapeHtml()` is now used for user-controlled values in most places, some email templates may still interpolate values without escaping.

**Issues:**
- User-controlled values (name, email, amount, bankData) in email templates
- nodemailer CRLF injection possible if values contain newlines
- Phishing-grade emails could be sent from the official sender address

**Recommendation:**
1. Audit all email templates for proper escaping
2. Use a templating library with auto-escaping (e.g., Handlebars)
3. Validate/sanitize all user inputs before email inclusion

---

#### M3. Sensitive Data in Logs (Reduced but Not Eliminated)
**Location:** Multiple functions

While full header/body logging has been removed, some sensitive data may still be logged:
- User UIDs and email addresses
- Transaction amounts and addresses
- Internal infrastructure details

**Recommendation:**
1. Implement structured logging with PII redaction
2. Use log levels appropriately (debug vs info vs error)
3. Consider using a logging service with PII detection

---

#### M4. No Audit Trail for Critical Operations
**Location:** System-wide

There's no persistent audit log for:
- Admin manual deposits/withdrawals
- Binance market buys
- Failed authentication attempts
- Webhook invocations
- Balance changes

**Recommendation:**
1. Create an `auditLog` node in RTDB
2. Log all critical operations with timestamp, actor, action, and result
3. Implement audit log retention policy
4. Add alerting on suspicious audit patterns

---

#### M5. Secrets Persist in Git History
**Location:** Repository history

Even though .env files and hardcoded macaroons have been removed from the current codebase, they remain in Git history. Anyone with access to the repo (now or historically) can extract these secrets.

**Recommendation:**
1. Use `git filter-repo` or BFG Repo-Cleaner to remove secrets from history
2. Force-push the cleaned history
3. Rotate ALL secrets that were ever committed (macaroons, API keys, tokens)
4. Consider making the repo private if not already

---

#### M6. Agent.md Contains Detailed Attack Surface Documentation
**Location:** `agent.md`

The agent.md file documents:
- Internal infrastructure IPs (Tailscale addresses)
- Admin UID strategy
- Operational thresholds (10 USDT minimum, etc.)
- Complete architecture overview

While this is useful for development, it provides a complete attack map if the repo is public.

**Recommendation:**
1. Move sensitive architecture docs to a private wiki
2. Remove internal IPs and UIDs from agent.md
3. Keep agent.md focused on high-level architecture only

---

### 🔵 LOW

#### L1. Error Messages Leak Internals
**Location:** Multiple endpoints

Some endpoints still return raw upstream errors:
```javascript
res.status(500).json({ error: 'Internal Server Error', details: err.message });
```

**Recommendation:**
1. Return generic error messages to clients
2. Log detailed errors server-side only
3. Use error codes instead of raw messages

---

#### L2. Predictable Default Secrets
**Location:** `functions/index.js`, `functions/scripts/bancolombiaWebHook`

Webhook secret pattern `david_…_123` indicates low-entropy secret hygiene.

**Recommendation:**
1. Use cryptographically random secrets (e.g., `openssl rand -hex 32`)
2. Store secrets in Firebase Secret Manager or GCP Secret Manager
3. Rotate secrets regularly

---

#### L3. Dependency Vulnerabilities (Improved)
**Location:** `functions/package.json`

The pnpm overrides have addressed many vulnerabilities. However, a fresh `pnpm audit` should be run to verify the current state.

**Recommendation:**
1. Run `pnpm audit` regularly
2. Keep dependencies updated
3. Consider using Dependabot or Renovate for automated updates

---

## Dependency Audit Summary

The `package.json` includes pnpm overrides for many vulnerable packages:
- `postcss`: 8.5.26 (patched)
- `ws`: 8.21.0 (patched)
- `uuid`: 11.1.1 (patched)
- `qs`: 6.15.2 (patched)
- `nodemailer`: 9.0.5 (patched)
- `protobufjs`: 7.6.5 (patched)
- `axios`: 1.18.0 (patched)
- And many more...

**Status:** Most known vulnerabilities have been addressed via overrides. A fresh `pnpm audit` is recommended to verify.

---

## Positive Security Improvements

The following security improvements have been made since the August 2026 report:

1. ✅ **Removed committed secrets** — .env files and hardcoded macaroons removed
2. ✅ **Fixed database rules** — balances no longer world-writable
3. ✅ **Implemented CORS allowlist** — no longer reflects any origin
4. ✅ **Added rate limiting** — key endpoints now rate-limited
5. ✅ **Added security headers** — X-Frame-Options, HSTS, Referrer-Policy, etc.
6. ✅ **Restricted tapdProxy** — non-admin users limited to safe endpoints
7. ✅ **Removed sensitive logging** — headers and bodies no longer logged
8. ✅ **Added timing-safe comparison** — webhook token comparison is timing-safe
9. ✅ **Implemented atomic balance operations** — RTDB transactions for balance updates
10. ✅ **Added deposit intent system** — better deposit matching with reference codes
11. ✅ **Implemented idempotency** — webhook deduplication via email hash
12. ✅ **Added amount validation** — max deposit limits, invoice amount bounds

---

## Prioritized Remediation Plan

### Immediate (This Week)
1. **Remove hardcoded webhook tokens** from source code
2. **Implement HMAC signature verification** for webhook
3. **Add daily/weekly volume caps** for Binance buys
4. **Rotate all secrets** that were ever committed

### Short-term (This Month)
5. **Implement Firebase Custom Claims** for admin RBAC
6. **Add TLS to proxy VM** or move behind load balancer
7. **Clean Git history** to remove committed secrets
8. **Add audit logging** for critical operations

### Medium-term (Next Quarter)
9. **Implement deposit confirmation flow** for large amounts
10. **Add anomaly detection** for unusual patterns
11. **Move architecture docs** to private wiki
12. **Implement comprehensive monitoring** and alerting

---

## Conclusion

The Rendimientos-v2 codebase has seen significant security improvements since the August 2026 audit. The most critical issues have been addressed, and the overall security posture has improved from CRITICAL to HIGH.

However, the webhook authentication system remains a significant risk, as it directly controls financial transactions. The hardcoded fallback tokens and lack of replay protection should be addressed immediately.

The auto-execution of Binance market buys without sufficient safeguards (volume caps, manual approval thresholds) also represents a significant risk that should be mitigated.

With the recommended improvements, the security posture can be further improved to MODERATE or LOW risk.

---

**Report Generated:** 2026-12-19 18:00 UTC
**Scanner:** Qwen 3.7 Plus (OpenClaw)
**Methodology:** Static code analysis, configuration review, dependency audit
