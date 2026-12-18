# Breach 07 — XXE Leading to SSRF

- **OWASP:** A05:2021 – Security Misconfiguration / A10:2021 – Server-Side Request Forgery
- **Flag:** `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}`
- **Authentication Required:** Yes — a valid session is required to use the agenda importer.

## The bug

XXE (XML External Entity) is a vulnerability that occurs when an XML parser processes external entities without proper restrictions.

An attacker can create a malicious XML document that instructs the server to retrieve content from a URL.

This can lead to SSRF because the request is made from the server's network position rather than the attacker's browser.

## How I Found It

1. I logged in as Benjamin using the password obtained through Breach 02 — Insecure Password Reset.
2. I discovered that the application provides an XML agenda importer at `/agenda`.
3. The agenda page contained a hint stating that external entities are supported for advanced calendar integrations.

   **Screenshot — XML agenda importer:**

   ![XML agenda importer](Resources/agenda-importer.png)

4. By inspecting the page source, I found comments mentioning the internal endpoint `/internal/config` and indicating that `defusedxml` had been temporarily disabled.
5. I tried accessing `/internal/config` directly, but the application returned `403 Forbidden`.
6. I created a malicious XML document containing an external entity pointing to the internal configuration endpoint.
7. I uploaded the XML document through the agenda importer. The server resolved the external entity and reflected the internal configuration in the imported event title.

   **Screenshot — Successful XXE import:**

   ![Successful XXE import](Resources/xxe-successful-import.png)

## Exploit

The XML document defines an external entity called `xxe`:

```xml
<!DOCTYPE agenda [
    <!ENTITY xxe SYSTEM "http://127.0.0.1:4942/internal/config">
]>
```

I then reference that entity inside the event title:

```xml
<agenda>
    <event>
        <title>&xxe;</title>
        <date>2042-01-15</date>
    </event>
</agenda>
```

When the server processes the XML, it resolves the external entity and requests the internal endpoint.

The response is then reflected in the import result, exposing information that should not be accessible to an external user.

**Leaked information included:**

- JWT signing secret: `42network`
- PocketBase administrator credentials
- Internal application configuration
- Darkly flag

**Flag recovered:**

```text
FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}
```

My `exploit.sh` script automates this process by creating the malicious XML document and uploading it to `/agenda/import`.

## Why it's dangerous

This vulnerability allows an attacker to make the server access internal resources that are normally inaccessible from outside.

In this case, the attack exposed sensitive application configuration, authentication secrets, and administrator credentials.

The vulnerability therefore compromises the separation between externally accessible application functionality and internal services.

## Fix

- Disable external entity processing and DTD (Document Type Definition) declarations in the XML parser.
- Use a secure XML parser such as `defusedxml`.
- Restrict server-side network requests to trusted destinations.
- Prevent application processes from accessing unnecessary internal services.
- Never expose sensitive credentials or secrets through application configuration endpoints.
- Rotate any credentials that have been exposed.