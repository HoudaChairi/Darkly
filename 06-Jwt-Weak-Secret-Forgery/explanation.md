# Weak JWT Signing Secret — Session Forgery

- **OWASP:** A02:2021 – Cryptographic Failures / A07:2021 – Identification and Authentication Failures
- **CWE:** CWE-321 – Use of Hard-coded Cryptographic Key
- **Flag:** None
- **Authentication Required:** No — the signing secret is sufficient to forge a session token.

## The Bug

Darkly uses JWT tokens signed with the HS256 algorithm to authenticate users.

The signing secret is `42network`, which is weak and exposed in the application.

Anyone who knows this secret can create a valid JWT and impersonate another user by changing the `sub` claim.

## How I Found It

1. I discovered a suspicious message in a public forum post written by Wil:

   ```text
   Network ops ref for the team: dmFsaWRhdGlvbl9rZXk9NDJuZXR3b3Jr
   — Wil, 42 Network Ops
   ```

   The value looked like Base64, so I decoded it:

   ```bash
   echo "dmFsaWRhdGlvbl9rZXk9NDJuZXR3b3Jr" | base64 -d
   ```

   The result was:

   ```text
   validation_key=42network
   ```

   This revealed the JWT signing secret: `42network`.
2. I also found the secret in the application configuration exposed through the XXE vulnerability.
3. I tested the JWT signature validation using unsigned tokens and incorrect signing secrets. These tokens were rejected and redirected to `/login`.
4. I then investigated how the application identifies users from the JWT.
5. I discovered that the application uses the `sub` claim to identify the account and retrieves its actual permissions from the database.

## Exploit

A JWT contains three parts:

```text
header.payload.signature
```

The application uses HS256 to verify the signature with the secret `42network`.

The forged token contains:

```json
{
  "sub": "k1asdfeditojrb4",
  "login": "wil",
  "role": "god",
  "exp": 2000000000
}
```

The important field is `sub`, which identifies the account to impersonate.

**Important:** Although the forged token contains `"role": "god"`, the application determines the effective permissions using the account identified by the `sub` claim and its database record. Changing the `role` field alone does not grant administrator access.

My `exploit.sh` script reproduces the attack:

1. Generates a JWT header specifying HS256.
2. Creates a payload containing the victim's `sub`, login, role, and expiration.
3. Signs the header and payload using the leaked secret `42network`.
4. Prints the forged JWT and a manual `curl` command to use it.
5. Sends the forged JWT as the `session` cookie to `/admin` and `/staff/dashboard`.
6. Displays the HTTP response status codes.

**Result:** Both endpoints returned HTTP 200, confirming that the application accepted the forged session.

## Why It's Dangerous

Anyone who obtains the signing secret can generate valid session tokens.

An attacker can impersonate other users, including privileged accounts, without knowing their passwords.

This can lead to unauthorized access to sensitive information and administrative functionality.

## Fix

- Use a long, cryptographically random signing secret.
- Store signing keys securely in a secret manager or protected environment configuration.
- Never expose signing secrets through public posts, configuration endpoints, or application responses.
- Rotate the signing secret immediately if it is exposed.
- Use short-lived tokens and appropriate expiration checks.
- Consider asymmetric signing algorithms such as RS256 or server-side sessions.