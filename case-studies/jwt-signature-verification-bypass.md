# Case Study: JWT Signature Verification Bypass (alg:none / Tampered Claims)

**Author:** Atef Khaled
**Type:** Bug bounty submission (public program)
**Disclosure status:** Reported to the vendor. Vendor stated they could not reproduce the described write-scenario in their initial review and closed the report as **Informative**, inviting a cache-busted re-test with full request/response pairs. The underlying behavior has not been independently confirmed as fixed at the time of this write-up. Target identity, hostnames, issuer names, and real token values have been redacted — this is a conceptual write-up of the vulnerability class, not a reproduction guide for any live system.

## Summary

An API backend accepted JSON Web Tokens without properly validating their cryptographic signature. Tokens signed with an asymmetric algorithm (ES512) could reportedly be tampered with — corrupting the signature bytes, changing the `sub` (subject/user ID) claim, or stripping the signature entirely via an `alg: none` attack — while the server still returned a success response and processed the request as authenticated.

## Vulnerability class

Broken Authentication — JWT Signature Verification Bypass / Algorithm Confusion (CWE-347: Improper Verification of Cryptographic Signature).

This is a well-documented class of API vulnerability: a JWT consumer that decodes a token's claims without first verifying the signature against the expected key and algorithm effectively trusts client-supplied data. Common root causes include:
- The `alg` header being read from the token itself and dispatched to a verifier that honors `none`.
- A verification library configured to "decode only" rather than "verify," with signature checking silently skipped.
- Algorithm-confusion between symmetric and asymmetric verification paths (e.g., treating an RS/ES public key as an HMAC secret).

## Testing methodology (conceptual)

1. Capture a normally-issued, valid JWT from an authenticated session.
2. Decode the token (e.g., with a JWT debugger or Burp Suite's token editor) to inspect header and payload.
3. **Test A — corrupted signature:** truncate or alter a few bytes of the signature segment while leaving the header's declared algorithm unchanged, then replay the request.
4. **Test B — tampered claim, unsigned:** modify a claim such as the subject/user identifier without re-signing, then replay the request.
5. **Test C — `alg: none`:** set the header's algorithm to `none` and remove the signature segment entirely, then replay the request.

If any of these variants is accepted and processed as a valid authenticated request, signature verification is not being enforced server-side.

## Reported impact

- An attacker able to forge a structurally valid JWT (without the server's private signing key) can potentially impersonate arbitrary user identities on any endpoint that trusts claims from that issuer.
- Expiry claims can be set arbitrarily far in the future, creating effectively non-expiring forged sessions.
- Full compromise could not be directly demonstrated in testing: the specific endpoint exercised returned only empty data, so no real user data was accessed, and testing was deliberately scoped to avoid touching another user's account without authorization. Direct account takeover remains unconfirmed; the finding is limited to a conclusively reproducible signature-bypass.

## Why the vendor's response is still "open," not a dead end

A "could not reproduce" response in a bug bounty program commonly means one of:
- The behavior is **conditional** (e.g., depends on a cached response, a specific token age, or a code path only hit under certain conditions) — which is exactly what the vendor's request for a "cache-busted" request suggests.
- The triager tested a different request shape than the one that actually exercised the bug.
- The behavior was genuinely transient and is not present in the current build.

None of these confirms the issue is fixed. The correct next step in a real engagement is exactly what was requested: capture a fresh, cache-busted request/response pair and resubmit, rather than treating "Informative" as equivalent to "Resolved."

## Recommendations (general, for any JWT-consuming backend)

- Verify the signature against the expected public key / shared secret **before** trusting any claim in the payload — decoding and verifying must not be separated into a "decode first, maybe verify later" flow.
- Explicitly pin the expected algorithm per key (`kid`) and reject any token whose header algorithm doesn't match, rather than trusting the algorithm the token itself declares.
- Explicitly reject `alg: none` and any algorithm not on an allow-list.
- Add automated regression tests asserting that corrupted, tampered, and unsigned tokens are rejected with 401 across every endpoint that consumes the same issuer.
- Disable or bypass caching layers when evaluating authentication-sensitive requests during triage, to rule out cache-related false negatives.

## Takeaway

A triage reply of "could not reproduce" is a prompt to refine the proof-of-concept, not a verdict on the vulnerability. Precisely isolating the conditions that trigger a bug (here, cache state) is as much a part of the work as finding it in the first place.
