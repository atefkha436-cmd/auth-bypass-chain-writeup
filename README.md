# Security Research Write-ups — Atef Khaled

A collection of sanitized case studies from authorized security testing and bug bounty work. Target names, domains, and any real identifiers are redacted or replaced with placeholders; each write-up focuses on the vulnerability class and the reasoning behind it, not on reproducing the issue against a live system.

## Case studies

- **[Authentication Bypass Chain in a Web-Based Sales Platform](#authentication-bypass-chain-in-a-web-based-sales-platform--case-study)** (below) — four chained critical/high findings, all remediated.
- **[JWT Signature Verification Bypass](case-studies/jwt-signature-verification-bypass.md)** — algorithm-confusion / signature-bypass finding, reported and currently under re-review with the vendor.

---

# Authentication Bypass Chain in a Web-Based Sales Platform — Case Study

**Author:** Atef Khaled
**Type:** Authorized security testing / bug bounty engagement
**Disclosure status:** Reported to the vendor and remediated. Target name, domains, and test account identifiers have been redacted or replaced with placeholders at the vendor's request / per responsible-disclosure practice.

## Summary

During an authorized assessment of a web-based sales/CRM platform's registration, login, forgot-password, and user-invitation flows, four related authentication and authorization weaknesses were identified. The most severe allowed any registered user — with no prior relationship to the victim — to take over any other account on the platform simply by knowing the victim's email address. A second finding allowed full account takeover through the user-invitation feature, completely bypassing an active account lockout. A third finding showed that phone-number ownership was not actually verified during registration. A fourth, lower-confidence finding suggested the login endpoint could leak whether submitted credentials were valid through inconsistent error responses.

Combined, these findings substantially undermined the reliability of the application's authentication controls and placed every account on the platform at risk of takeover. All findings were reported through the vendor's program and have since been remediated.

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | Full Account Takeover via Forgot-Password OTP Misrouting | Critical | Remediated |
| 2 | Account Takeover via User-Invite Flow (Bypasses Account Lockout) | Critical | Remediated |
| 3 | OTP Verification Bypass in Registration Flow | High | Remediated |
| 4 | Authentication Response Discrepancy (Credential Oracle) in Login Flow | Medium | Reported |

---

## Finding 1: Full Account Takeover via Forgot-Password OTP Misrouting

**Vulnerability class:** Broken Authentication — Improper Authorization in Password Reset / OTP Misrouting (CWE-640, CWE-287, CWE-306)
**Severity:** Critical

### Summary
The "Forgot Password" flow allowed any authenticated user, with no prior relationship to the victim account, to take over that victim account. When an attacker entered the victim's email address into the forgot-password form, the password-reset OTP was delivered to the **attacker's own** inbox instead of the victim's — yet the password change still applied to the **victim's** account. Using that OTP, the attacker could set a new password for the victim's account and log in as the victim.

### Root cause (suspected)
The server-side password-reset handler did not consistently bind the OTP/reset token to the account identified in the initial request. It appeared to resolve "who receives the OTP" using the currently authenticated/requesting session rather than strictly scoping delivery and the final password write to the single target account named in the request.

### Impact
- Complete takeover of any account on the platform by any other registered user, requiring only the victim's email address.
- At scale, this allowed systematic takeover of every account in the system.
- No notification was sent to the victim, making the takeover silent and undetectable by the account owner.

### Related observation
A variant of the same confusion was observed between two accounts previously linked via the user-invitation flow (Finding 2): even after that invitation link was "cancelled," submitting one linked account's email in the forgot-password form caused the **other** linked account's password to change.

### Recommendations
- Resolve a single, unambiguous target account ID from the submitted email at the start of the request, and use that same ID — never an email or session-derived value — for OTP delivery, OTP validation, and the password write.
- Add a server-side check immediately before the password write that the account being updated still matches the account for which the OTP was issued and verified.
- Send an immediate notification to the account's registered address whenever its password changes via this flow.
- Add rate limiting and anomaly monitoring on the endpoint, logging both the requesting and target account identities.

---

## Finding 2: Account Takeover via User-Invite Flow (Bypasses Account Lockout)

**Vulnerability class:** Broken Authentication / Improper Access Control — Account Takeover via Alternate Channel (CWE-287, CWE-640, CWE-863)
**Severity:** Critical

### Summary
An account that was locked/blocked and could not log in through the normal login form could still be fully recovered — including setting a brand-new password — by sending a "user invitation" to that account's own email address from a separate, authenticated account, and accepting the invitation link. The invitation-acceptance flow did not check whether the target account was currently locked, and required no knowledge of the account's existing password or any other proof of ownership beyond access to the invited email inbox.

### Root cause (suspected)
The invitation-acceptance handler likely did not check account lock/block status before allowing a password change, treating "possession of the invitation link" as sufficient proof of identity rather than re-validating against the same authentication and lockout rules enforced elsewhere.

### Impact
- Completely defeated the purpose of account lockout/rate-limiting on the login page.
- If the invitation feature was available to regular authenticated users, any user able to send invitations could potentially take over any other existing account.
- Chained directly with Finding 3 (OTP bypass): an attacker who merely learned or guessed a valid email address could gain full, persistent access.

### Recommendations
- Check the target account's lock/block status before allowing any password change via invitation acceptance.
- Restrict invitations to already-registered email addresses behind re-authentication, admin approval, or a dedicated audited recovery process.
- Apply the same rigor (short-lived single-use tokens, audit logging, owner notification) as a standard forgot-password flow.
- Add server-side authorization checks confirming the inviter has the right to invite a given address.

---

## Finding 3: OTP Verification Bypass in Registration Flow

**Vulnerability class:** Broken Authentication – OTP Verification Bypass (CWE-287 / CWE-804)
**Severity:** High

### Summary
The OTP step used to confirm ownership of a submitted phone number during registration did not actually validate the code entered by the user. Submitting an arbitrary, incorrect value in place of the real OTP still allowed registration to complete successfully.

### Root cause (suspected)
The OTP comparison was likely missing or flawed server-side — the backend may not have compared the submitted code against the stored/generated one at all, or the verification result may have been trusted from the client rather than authoritative on the server.

### Impact
- Account registration using phone numbers not owned by the registrant (impersonation/identity spoofing).
- Any downstream logic trusting a verified phone number (recovery, notifications, fraud checks, SMS actions) became unreliable.
- Potential for mass/automated account creation, since no real OTP was required.

### Recommendations
- Enforce OTP validation strictly server-side against the generated/stored code; never trust a client-side "verified" flag.
- Implement OTP expiry (5–10 minutes) and invalidate the code after first use.
- Add rate limiting/lockout on OTP verification attempts.

---

## Finding 4: Authentication Response Discrepancy (Credential Oracle) in Login Flow

**Vulnerability class:** Observable Behavioral Discrepancy in Authentication Response / Credential Oracle (CWE-203)
**Severity:** Medium (tentative)

### Summary
Submitting a login request with a valid username/password pair returned a distinct error message ("the service is unreachable right now...") compared to the generic "invalid username or password" message returned for any incorrect username or password. Only known-correct credential pairs triggered the distinct response.

### Impact
- Could allow an attacker who already has a valid username to distinguish correct from incorrect password guesses during a brute-force/credential-stuffing attempt.
- Combined with lockout that appeared to be applied per-account rather than per-source (IP), an attacker was not significantly slowed down while probing across many accounts.

### Caveats
Lower confidence than Findings 1–2: the distinct response could, in principle, reflect a transient backend issue on the success path rather than a deliberate behavioral difference. Recommended re-testing across multiple time windows and accounts before relying on it.

### Recommendations
- Return an identical, generic response for all authentication outcomes that should not reveal information.
- Apply rate limiting at the IP/source level in addition to per-account lockout.

---

## Methodology notes

- All testing was performed against test/sandbox accounts created by the tester, with no access to real user data.
- No destructive actions, mass account creation at scale, or denial-of-service techniques were used beyond what was necessary to demonstrate each finding once.
- Findings were reported through the vendor's bug bounty / responsible-disclosure program prior to any public write-up.

## Disclaimer

This write-up is for educational purposes — to document a real-world authentication bypass chain and the reasoning used to identify it. It intentionally omits the target's identity, live endpoints, and any identifiers that would let a reader reproduce these issues against the original system. All issues described here have been remediated by the vendor.
