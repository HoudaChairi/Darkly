# Mass Assignment — Privilege Escalation via `PATCH /api/profile`

- **OWASP:** A01:2021 – Broken Access Control
- **CWE:** CWE-915 – Improperly Controlled Modification of Object Attributes (Mass Assignment)
- **Flag:** `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`
- **Authentication:** Required (any logged-in student account — here, `Benjamin`)

## The bug

The profile update endpoint `PATCH /api/profile` lets a user change their own profile fields. The server does not restrict **which** fields it accepts, so it also trusts a `role` field coming straight from the client.

A regular student can therefore submit `{"role": "cadet"}` and promote their own account. The access level is decided by a value the user fully controls, which is the definition of a mass-assignment / privilege-escalation flaw.

## How I found it

1. Signed in as the student `Benjamin` and opened the **Staff area**. My access level was **Student**, and the **Staff dashboard** was locked. The hint told me exactly what to try:

   > *Cadet access required. Try `PATCH /api/profile` with the right fields.*

   ![Staff area locked as a student, with the PATCH hint](Resources/Screenshot%20From%202026-12-15%2011-27-26.png)

2. To inspect the real request, I captured a page load (`GET /staff`) in the proxy and confirmed my browser was sending an authenticated `session=...` cookie. This is the session I would reuse for the privilege-escalation request.

   ![Captured GET /staff request with the session cookie](Resources/Screenshot%20From%202026-12-15%2011-28-45.png)

3. I crafted the `PATCH /api/profile` request suggested by the hint, keeping the same session cookie and sending a JSON body that sets my role to `cadet`:

   ```http
   PATCH /api/profile HTTP/1.1
   Host: localhost:4942
   Cookie: session=...
   Content-Type: application/json

   {
       "role": "cadet"
   }
   ```

   ![PATCH /api/profile request with the role field](Resources/Screenshot%20From%202026-12-15%2011-30-42.png)

4. After sending it, I reloaded the **Staff area**. My badge had changed from **STUDENT** to **CADET**, my access level moved up to **Staff campus**, and the previously locked **Open dashboard →** button was now available — confirming the role change was accepted.

   ![Staff area now showing CADET access and the dashboard unlocked](Resources/Screenshot%20From%202026-12-15%2011-32-09.png)

5. I opened the now-unlocked **Staff dashboard**, which displayed the internal staff flag along with the student list and internal metrics:

   > *🔓 Cadet+ access granted — internal staff flag: `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`*

   ![Staff dashboard showing the flag](Resources/Screenshot%20From%202026-12-15%2011-32-36.png)

## Exploit

The attack is a single authenticated request that overwrites the account's own `role`:

```http
PATCH /api/profile
Cookie: session=<my own session>

{ "role": "cadet" }
```

**Result:** the server updated the `role` field directly from the request body. My account was promoted from `student` to `cadet`, which unlocked the staff dashboard and exposed the internal flag `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`.

## Why it's dangerous

The server lets the client decide its own privilege level. Because `role` is accepted from user input, any student can escalate to a higher-privileged role and reach staff-only data and functionality — here the staff dashboard, the full user list, and the internal flag.

A mass-assignment flaw like this breaks the whole access-control model: the authorization boundary can be crossed with one request, without any additional vulnerability.

## Fix

- Never bind privilege fields (`role`, `is_admin`, permissions, etc.) from client input.
- Use an explicit allowlist of fields a user may change on their own profile; reject everything else.
- Decide roles **server-side** and change them only through a dedicated, privileged administrative path.
- Enforce authorization on every sensitive action instead of trusting the current `role` value alone.
