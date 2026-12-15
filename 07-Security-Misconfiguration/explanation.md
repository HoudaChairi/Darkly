# Security Misconfiguration — Multiple Hardening Failures

- **OWASP:** A05:2021 – Security Misconfiguration
- **CWE:** CWE-16 – Configuration
- **Flag:** None.
- **Authentication:** Not required for the exposed HTTP headers; authentication required for some related findings.

## The bug

The application contains multiple security configuration weaknesses that expose internal information and weaken the protection of user sessions.

The HTTP responses disclose implementation details through custom headers, including the backend framework, an internal PocketBase address, and campus metadata.

Additional configuration issues include a session cookie without the `HttpOnly` attribute and an exposed PocketBase administration interface.

Individually, these weaknesses reveal information or reduce security protections. Together, they make the application easier to investigate and can increase the impact of other vulnerabilities.

## How I found it

1. Inspected the HTTP response headers of the homepage:

   ```bash
   curl -s -D - -o /dev/null http://localhost:4942/
   ```

2. Found several unnecessary headers disclosing internal information:

   ```http
   x-powered-by: Python/3.11 FastAPI/0.104
   x-pocketbase: http://localhost:8090
   x-42-internal: campus=paris
   ```

3. Inspected the response headers of the backup endpoint:

   ```bash
   curl -s -D - -o /dev/null http://localhost:4942/backup
   ```

   The response disclosed additional backup-related metadata:

   ```http
   x-backup-exclude: data/private_notes.txt
   ```

4. Inspected the session cookie after authenticating.

   Found that the cookie containing the JWT was missing the `HttpOnly` attribute.

5. Investigated the PocketBase administration interface and found that the administration UI was reachable at:

   ```text
   http://localhost:8090/_/
   ```

   This exposes the existence and location of an internal administration interface.

## Evidence

The following observations demonstrate the configuration weaknesses:

- **Stack disclosure:** The `X-Powered-By` header reveals the Python, FastAPI, and application version information.
- **Internal service disclosure:** The `X-PocketBase` header reveals the address of the backend service.
- **Internal metadata disclosure:** The `X-42-Internal` header exposes campus-related information.
- **Backup metadata disclosure:** The `X-Backup-Exclude` header reveals an internal file path.
- **Missing cookie protection:** The session cookie does not have the `HttpOnly` attribute.
- **Exposed administration interface:** The PocketBase administration UI is reachable through its internal service address.

## Why it's dangerous

- **Information disclosure:** Framework versions, internal service addresses, and filesystem paths provide unnecessary information about the application's infrastructure.
- **Session exposure:** Without `HttpOnly`, JavaScript running in the application's origin can access the session cookie through `document.cookie`. An XSS vulnerability could therefore expose the JWT.
- **Attack surface discovery:** Revealing internal services makes it easier to identify additional components that require security assessment.
- **Chained vulnerabilities:** Configuration weaknesses can increase the impact of other vulnerabilities, such as XSS, information disclosure, and exposed administrative interfaces.

## Fix

- Remove unnecessary server-identification and custom internal headers from production responses.
- Configure session cookies with `HttpOnly`, `Secure`, and an appropriate `SameSite` policy.
- Restrict access to administrative interfaces using network-level controls and proper authentication.
- Avoid exposing internal service addresses and backup-related filesystem metadata.
- Review production configuration to disable unnecessary debugging and information disclosure.
- Perform regular security configuration reviews and verify the resulting HTTP responses.
