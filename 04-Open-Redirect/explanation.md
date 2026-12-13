# Open Redirect — Unvalidated Redirect URL

- **OWASP:** A01:2021 – Broken Access Control (related category)
- **CWE:** CWE-601 – URL Redirection to Untrusted Site
- **Flag:** None
- **Authentication Required:** No

## The Bug

Darkly has a redirect endpoint that uses the `next` parameter to determine where users should be redirected.

The application does not validate the destination URL, allowing users to redirect visitors to external websites.

For example:

```text
/redirect?next=https://evil.example.com
```

## How I Found It

1. During reconnaissance, I discovered the `/redirect` endpoint.
2. I noticed that it accepts a `next` parameter.
3. I tested it with an external URL: `https://evil.example.com`.
4. The server returned `307 Temporary Redirect` with the external URL in the `Location` header.
5. I also tested a protocol-relative URL (`//evil.example.com`), which was accepted as well.

## Exploit

I tested the vulnerability using:

```bash
curl -sS -D - -o /dev/null \
"http://localhost:4942/redirect?next=https://evil.example.com"
```

The server returned:

```http
HTTP/1.1 307 Temporary Redirect
Location: https://evil.example.com
```

My `exploit.sh` script reproduces both tests:

1. Sends a request with an absolute external URL.
2. Displays the HTTP response headers.
3. Sends another request with a protocol-relative URL.
4. Displays the second response to confirm that it is also accepted.

**Result:** Both external URLs are accepted, and the application responds with a `307 Temporary Redirect`.

## Why It's Dangerous

An attacker can create a link using the trusted Darkly domain that redirects users to a malicious website.

This can be used for:
- **Phishing:** Making malicious links appear trustworthy.
- **Credential theft:** Redirecting users to fake login pages.
- **Token leakage:** Potentially exposing authentication tokens in poorly secured authentication flows.

## Fix

- Allow-list trusted internal paths only.
- Reject absolute external URLs such as `https://evil.example.com`.
- Reject protocol-relative URLs such as `//evil.example.com`.
- Validate redirect destinations on the server side.
- If external redirects are necessary, display a warning before redirecting users.