# Privilege Escalation via the PocketBase Admin Account 

- **OWASP:** A01:2021 – Broken Access Control / A05:2021 – Security Misconfiguration
- **Flag:** `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`
- **Authentication Required:** No — the leaked admin credentials are enough; no normal user session is needed.

## The bug

Privilege escalation happens when a user gains a level of access that they were never supposed to have.

In this case the backend admin account was reachable, and valid admin credentials had already been leaked.

Once you log into that account you bypass the application's entire role system, because you are no longer acting as a user — you are acting as the database administrator.

## How I Found It

1. Breach 06 — XXE Leading to SSRF leaked the PocketBase administrator credentials along with the rest of the internal configuration.
2. Breach 07 — Exposed the `x-pocketbase` header, which pointed to the admin account at `http://localhost:8090/_/`.
3. I opened the admin account and logged in with the leaked credentials. Every user and every collection was immediately visible.

   ![admin data](Resources/users-pocketbase.png)

4. I confirmed the records were editable, not just readable, by opening my own user account.
   ![user record](Resources/user-edit.png)

5. I changed my own role to `god` and saved the record.

   ![edit role](Resources/edit-role.png)
   ![done](Resources/admin-login.png)

6. I enumerated the remaining collections and found one named `internal_audit` holding the flag.

   ![flag](Resources/internal-audit-flag.png)

## Exploit

The attack relies on two mistakes lining up: the admin password was leaked, and the admin account was reachable.

First I authenticate to the admin API with the leaked credentials, which returns an admin token:

```http
POST /api/admins/auth-with-password
Content-Type: application/json

{"identity":"admin@42network.local","password":"Darkly42Admin!"}
```

The response contains a token that grants full control over every collection:

```json
{"token":"<admin-token>","admin":{...}}
```

I then use that token to read any collection I want, including the one holding the flag:

```http
GET /api/collections/internal_audit/records
Authorization: <admin-token>
```

Because the token is an admin token, the application's role checks never apply — the backend trusts it completely.

**Access gained included:**

- Read and write on every user record
- The ability to set any user's role (I set my own to `god`)
- Full read access to every collection, including `internal_audit`
- Darkly flag

**Flag recovered:**

```text
FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}
```

My `exploit.sh` script automates this process by authenticating to the admin API with the leaked credentials and reading the `internal_audit` collection.

## Why it's dangerous

This vulnerability gives an attacker complete control of the database.

Every user, role, and record can be read or rewritten, which means the application's access control model no longer protects anything.

This is the highest level of access in the application, so there is no further privilege left to escalate to.

## Fix

- Never expose the backend admin account to untrusted networks; bind it to localhost and reach it only through a VPN or bastion host.
- Use a strong, unique admin password pulled from a secrets manager, and rotate it regularly.
- Keep admin credentials out of any endpoint or configuration that the application could leak (see Breach 06).
- Rotate any credentials that have already been exposed.
- Apply the principle of least privilege so that a single leaked account cannot compromise the entire system.