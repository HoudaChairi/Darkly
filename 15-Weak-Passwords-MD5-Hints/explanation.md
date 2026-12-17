# Weak Passwords and Exposed MD5 Password Hints

- **OWASP:** A02:2021 – Cryptographic Failures / A07:2021 – Identification and Authentication Failures
- **CWE:** CWE-759 – Use of a One-Way Hash without a Salt
- **Flag:** No flag for this breach.

## The Bug

The user record returned by the API contains a field named `pw_hint`.

In the record shown below, the value is:

```text
e99a18c428cb38d5f260853678922e03
```

This value is the unsalted MD5 hash of the user's password. Since MD5 is fast and the hash is exposed, password guesses can be checked offline without sending each guess to the website.

![User record exposing the pw_hint field](Resources/pw_hint.png)

## How I Found It

1. I opened the user record through the API:

   ```http
   GET /api/users/z4p1cnx47mfy50f
   ```

2. The JSON response included the `pw_hint` field alongside the user's other information.
3. I copied the hash and used `exploit.sh` to compare it with MD5 hashes calculated from passwords in `rockyou.txt`.
4. The matching password candidate was:

   ```text
   jdoe => abc123
   ```

## Exploit

The script reads the exposed hash, calculates the MD5 hash of each password in the wordlist, and checks for a match.

It performs the cracking locally. It does not attempt to log in or change the account password.

## Why it's dangerous

- A weak password can be recovered from its exposed hash.
- The recovered password may allow account access if it is still valid.
- If the password is reused elsewhere, other accounts may also be at risk.

## Fix

- Do not expose password-derived fields such as `pw_hint`.
- Never use MD5 to store passwords.
- Store passwords using a password-hashing algorithm designed to be slow and salted, such as **Argon2id** or **bcrypt**.
- Apply appropriate access controls to user records and sensitive fields.
- Encourage strong, unique passwords.