# Reconnaissance — Mapping the Attack Surface

- **Phase:** Information gathering (performed before any exploitation)
- **Target (in scope):** the web application served at `http://localhost:4942` **only**

> Screenshots below are reused from the individual breach folders, where each is documented in full.

## Goal

Before attacking anything, I built a picture of what the application *is* and what it *exposes*: its technology stack, its endpoints, its authentication model, the accounts that exist, and the hints the developers left behind. Every vulnerability documented in the numbered breach folders was first located during this phase. This document is the bridge between "here is the site" and "here is how each breach works".

## Method & tools

All of the reconnaissance was done with ordinary, non-automated tools — no `sqlmap`, no vulnerability scanner:

- **Browser** — manual navigation of every linked page (home, forum, profiles, projects, staff area, settings).
- **`curl`** — reading raw HTTP responses, response headers, `robots.txt`, and the JSON APIs.
- **Browser dev-tools / an intercepting proxy (Burp)** — inspecting requests, cookies, and form bodies.
- **View-source** — reading HTML comments the developers left in the pages.
- **`base64` / `md5sum`** — decoding and testing the small secrets found along the way.

## 1. Technology fingerprint (HTTP response headers)

A single request to the homepage already leaks the whole stack:

```bash
curl -s -D - -o /dev/null http://localhost:4942/
```

```http
x-powered-by: Python/3.11 FastAPI/0.104
x-pocketbase: http://localhost:8090
x-42-internal: campus=paris
server: uvicorn/0.24.0 Linux
```

What this tells me before I touch anything else:

| Header | What it reveals |
| --- | --- |
| `x-powered-by: Python/3.11 FastAPI/0.104` | Backend is **FastAPI on Python 3.11**, served by **uvicorn**. |
| `x-pocketbase: http://localhost:8090` | There is a **PocketBase** backend, and its address. |
| `x-42-internal: campus=paris` | Internal campus metadata — confirms custom, non-hardened config. |
| `x-backup-exclude: ../private_notes.txt` (on `/backup`) | Names a sensitive file **and** hints it lives one directory *up*. |

The session cookie, inspected after logging in, is **missing `HttpOnly`** — a fact I noted here and weaponised later.

→ Fully documented in **[07 — Security Misconfiguration](07-Security-Misconfiguration/explanation.md)**.

## 2. `robots.txt` — a free list of the interesting paths

```bash
curl -s http://localhost:4942/robots.txt
```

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

`robots.txt` is meant to keep crawlers out, but to an attacker it is a **curated index of the paths the owner considers sensitive**. Every entry became a lead:

- `/api/grades` → **[05 — Excessive Data Exposure](05-Broken-Access-Control-(Excessive-Data-Exposure)/explanation.md)**
- `/_/` → the PocketBase admin UI → **[10 — Privilege Escalation](10-Privilege-Escalation-Pocketbase/explanation.md)**
- `/internal` → the SSRF target → **[06 — XXE/SSRF](06-XXE-SSRF/explanation.md)**
- `/backup`, `/static/uploads/`, `/admin`, `/staff` → further surface explored below.

The `/api/grades` endpoint, for example, turned out to return a hidden `flag` field never shown in the UI:

![Raw /api/grades JSON exposing a hidden flag field](05-Broken-Access-Control-(Excessive-Data-Exposure)/Resources/api_grades.png)

## 3. Endpoint / attack-surface map

Walking the app by hand and following the `robots.txt` leads, I mapped the reachable endpoints and, for each, the weakness it turned out to hide:

| Endpoint | Method | Auth | Observed behaviour | Breach |
| --- | --- | --- | --- | --- |
| `/forum` | GET | guest | Public threads; staff posts carry hints and a `View profile →` link; a `search` parameter | 02, 08, **13** |
| `/forum?search=` | GET | guest | Search term built into a PocketBase filter | **13 — Search Injection** |
| `/profile/<id>` | GET | guest | Returns any user's profile + "private note" by raw ID | **01 — IDOR** |
| `/profile/me/settings` | GET/POST | user | Edit profile; no CSRF token, no Origin check | **14 — CSRF**, 02 |
| `/reset-password/confirm` | POST | guest | Accepts a token = `md5(email)` | **02 — Insecure Reset** |
| `/login` | POST | guest | Session issued as a JWT cookie | 08 |
| `/api/grades` | GET | user | JSON grades carrying a hidden `flag` field | **05 — Data Exposure** |
| `/api/profile` | PATCH | user | Updates own profile; trusts a client `role` field | **09 — Mass Assignment** |
| `/api/users/<id>` | GET | user | User record exposes an unsalted `pw_hint` MD5 | **15 — Weak Passwords** |
| `/agenda`, `/agenda/import` | POST | user | XML importer; DTD/external entities enabled | **06 — XXE/SSRF** |
| `/internal/config` | GET | — | `403` directly; reachable server-side via SSRF | 06 |
| `/projects`, `/projects/download?file=` | GET | user | Joins `file` onto a base dir without sanitising | **11 — Path Traversal** |
| `/redirect?next=` | GET | guest | `307` to any URL, including external/protocol-relative | **04 — Open Redirect** |
| `/admin`, `/staff`, `/staff/dashboard` | GET | role-gated | Privileged areas gated by account role | 08, 09 |
| `/backup` | GET | — | Leaks `x-backup-exclude: ../private_notes.txt` | 07, 11 |
| Avatar upload (settings) | POST | user | Accepts non-image types (e.g. `.php`) | **03 — File Upload** |
| `/_/` → `http://localhost:8090/_/` | — | — | PocketBase admin UI reachable | **10 — Priv. Esc.** |

## 4. Authentication & session model

- Sessions are **JWTs** signed with **HS256**, carried in a `session` cookie.
- The JWT's **`sub` claim** is what the server uses to identify the account; it then reads the *real* role from the database (so forging `"role":"god"` alone is not enough — the `sub` is what matters).
- The signing secret turned out to be the weak, hard-coded string **`42network`**, found two ways: Base64-encoded in a forum post, and again in the config leaked by XXE.

→ **[08 — JWT Weak Secret Forgery](08-Jwt-Weak-Secret-Forgery/explanation.md)**.

## 5. Accounts & identities discovered

Reconnaissance surfaced a full cast of accounts and three sets of credentials/secrets:

| Identity | Detail found | Where |
| --- | --- | --- |
| `wil` | staff/`god`, `sub=k1asdfeditojrb4`, `wil@42network.fr` | forum post + profile (01) |
| `benjamin` | `benjamin@student.42.tech`; reset token = `md5(email)` | forum post + profile (02) |
| `jdoe` | `jdoe@student.42.tech`; password `abc123` from `pw_hint` MD5 | API (15) |
| `dorian`, `emilie` | students named in HTML comments | view-source (11) |
| PocketBase admin | `admin@42network.local` / `Darkly42Admin!` | leaked config via XXE (06 → 10) |
| JWT secret | `42network` | forum Base64 + XXE config (08) |

A user record pulled straight from the API even exposes an unsalted MD5 `pw_hint`:

![User record exposing the pw_hint field](15-Weak-Passwords-MD5-Hints/Resources/pw_hint.png)

## 6. Developer breadcrumbs (hints left in plain sight)

A recurring theme of the platform is that the developers **admit the bugs in comments and posts**. Collecting these was part of recon.

The forum alone hands over a profile link, the MD5 reset-token design, and the JWT secret:

![Forum post with a View profile link](01-Broken-Access-Control-(IDOR)/Resources/Screenshot%20From%202026-12-12%2011-42-27.png)

![Forum post revealing the MD5 reset token](02-Insecure-Reset-Password/Resources/forum.png)

![Forum post leaking the Base64-wrapped JWT secret](08-Jwt-Weak-Secret-Forgery/Resources/forum-secret.png)

- **HTML comments** on `/projects` state outright that `/projects/download` "serves any file you ask for" and "joins paths without sanitizing" (11).
- The **`/agenda` page source** mentions `/internal/config` and that `defusedxml` was "temporarily disabled" (06).

These are not vulnerabilities themselves, but they are the signposts that turned a blind walk into a targeted audit.

## 7. Backend surface — PocketBase

The `x-pocketbase` header and the `/_/` entry in `robots.txt` revealed a **second application** behind the FastAPI front end:

- Admin UI at `http://localhost:8090/_/`.
- A REST API: `POST /api/admins/auth-with-password`, `GET /api/collections/<name>/records`.
- A hidden `internal_audit` collection.

![PocketBase admin UI showing every user and collection](10-Privilege-Escalation-Pocketbase/Resources/users-pocketbase.png)

Because the admin credentials leak through the XXE config (06), this backend becomes the top of the privilege ladder (10).

## 8. Privilege-escalation path (how the pieces chain)

The reconnaissance above lays out the exact ladder the mandatory part asks for — each rung is one breach, and each gives a flag:

```text
guest ──(02 reset / 08 JWT forge)──▶ user
  user ──(09 PATCH role=cadet)──────▶ cadet / staff
  any  ──(06 XXE leaks admin creds)─▶ PocketBase admin
  admin ─(10 set own role=god)──────▶ god  (top of the app)
```

Reconnaissance did not exploit any of these — it only proved they were *there*. The numbered breach folders carry the exploitation scripts, evidence, and flags.

## Why reconnaissance matters

Mapping the surface first is what makes the rest of the audit *targeted* instead of random. The headers named the stack and the second backend; `robots.txt` handed over the sensitive paths; the forum and HTML comments named the accounts, the secret, and several of the bugs outright. Every one of the 15 breaches was reached by following a thread pulled during this phase.

## How it could have been avoided

The reconnaissance was only this easy because the application leaks information it never needed to:

- Strip identifying and internal headers (`x-powered-by`, `x-pocketbase`, `x-42-internal`, `x-backup-exclude`).
- Never ship internal service addresses, file paths, or secrets to the client — not in headers, posts, comments, or config endpoints.
- Treat `robots.txt` as public and enforce real authorization on every listed path instead of relying on it to hide them.
- Remove developer debug comments and "temporary" weakenings before production.
