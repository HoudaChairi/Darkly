# Sensitive Data Exposure — `/api/grades` Leaks a Hidden `flag` Field

- **OWASP:** A01:2021 – Broken Access Control
- **CWE:** CWE-200 – Exposure of Sensitive Information to an Unauthorized Actor
- **Flag:** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`
- **Authentication:** Required (`jdoe`'s account).

## The bug

The `/api/grades` endpoint returns the authenticated user's grade records. Access is correctly scoped to the logged-in account.

However, the API includes an internal `flag` field in every grade object, even though the web interface never uses or displays it. For most records, this field contains an empty string (`""`). In `jdoe`'s `Darkly` grade record, it contains the actual flag.

The issue is unnecessary exposure of internal data through the API response. The field should never have been included in the client-facing response.

## How I found it

1. Visited `/robots.txt` and noticed that `/api/grades` was listed under `Disallow`:

   ```text
   User-agent: *
   Disallow: /admin
   Disallow: /staff
   Disallow: /internal
   Disallow: /backup
   Disallow: /api/grades
   Disallow: /_/
   Disallow: /static/uploads/
   ```

2. Logged in as the student `jdoe`.

3. Navigated to `/api/grades` and inspected the raw JSON response.

   ![Grades API response](Resources/api_grades.png)

4. Found a `flag` field in every grade record. Most records contained an empty value (`""`), but `jdoe`'s grade record contained the flag.

## Exploit

The following Bash script automates the login and retrieves the flag from `/api/grades`.

- **Login:** Sends a POST request to `/login` using `jdoe`'s email and password.
- **Session:** Saves the authenticated session cookie in a temporary cookie jar.
- **Request:** Uses the saved cookie to send a GET request to `/api/grades`.
- **Extraction:** Uses `grep` to search the JSON response for the `FLAG{...}` pattern.

**Execution:**

```bash
./exploit.sh
```

**Result:**

```text
* Reading robots.txt...
* Logging in as jdoe@student.42.tech...
* Login response: HTTP 200
* Requesting grades through /api/grades...
* Grades response received.
Flag found: FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}
```

The flag was retrieved directly from the API response without being displayed anywhere in the web interface.

## Why it's dangerous

- **Information disclosure:** Internal fields are exposed to clients even when they are not required by the application.
- **Hidden exposure:** Sensitive data can remain unnoticed when developers inspect only the rendered interface instead of the underlying API responses.
- **Over-serialization:** Returning complete database objects instead of explicitly selecting permitted fields can expose sensitive information such as tokens, hashes, internal identifiers, or personal data.

## Fix

- Use explicit response schemas / DTOs with a field allowlist.
- Exclude internal and sensitive fields (`flag`, hashes, tokens) from client-facing responses.
- Review raw API responses during security testing, not just the rendered interface.
- Never rely on `robots.txt` to protect endpoints; enforce authorization and access controls on the server.
