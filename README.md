# Darkly

> 42 security project — Web penetration testing and vulnerability assessment.

A hands-on web penetration testing project focused on identifying, exploiting, and documenting security vulnerabilities in the **Darkly** platform. The assessment covers common web application security weaknesses based on the **OWASP Top 10**, using manual testing techniques, HTTP request analysis, and custom-written exploit scripts. The platform hides **19 vulnerabilities** and **10 flags**; this repository documents **15 security breaches** and recovers **all 10 flags**, covering both the mandatory and bonus parts.

## Target & scope

- **In scope:** the web application served at `http://localhost:4942` **only** (the FastAPI front end + its PocketBase backend on `:8090`).
- **Out of scope:** the `.ova` appliance, its OS, and anything that is not the web app. No decompiling, mounting or breaking into the VM.
- **Tools:** manual browsing, `curl`, dev-tools / Burp, view-source, `base64`/`md5sum`. **No turn-key tools** (`sqlmap`, scanners). Every exploit script is hand-written.

## How to run

Import the provided `.ova` into VirtualBox and start it. Once booted, open `http://localhost:4942` (default NAT) in your browser.

Each breach ships a self-contained script. By default it targets `localhost`; override with an env var:

```bash
cd 01-Broken-Access-Control-\(IDOR\)
./exploit.sh                    # uses http://localhost:4942
TARGET_URL=http://<vm-ip>:4942 ./exploit.sh
```

## Layout

- [`walkthrough.md`](walkthrough.md) — the combined audit: reconnaissance and how every breach chains together.
- **One folder per breach**, each with `exploit.sh` (reproduces the exploit), `explanation.md` (how it works, impact, remediation), a `flag` file when the breach yields one, and `Resources/` (evidence).

## Breaches & flags

| # | Breach | OWASP | Flag |
|---|--------|-------|------|
| 01 | Broken Access Control — IDOR on `/profile/<id>` | A01 | `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}` |
| 02 | Insecure Reset Password (token = `md5(email)`) | A07 | `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}` |
| 03 | Unrestricted File Upload (avatar accepts `.php`) | A04 | `FLAG{unr3str1ct3d_upl0ad_g0_brrr}` |
| 04 | Open Redirect (`/redirect?next=`) | A01 | — |
| 05 | Excessive Data Exposure (hidden `flag` in `/api/grades`) | A01 | `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}` |
| 06 | XXE → SSRF (agenda importer) | A05 / A10 | `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}` |
| 07 | Security Misconfiguration (leaky headers, no `HttpOnly`) | A05 | — |
| 08 | JWT Weak Secret Forgery (`42network`, HS256) | A02 | — |
| 09 | Mass Assignment (`PATCH /api/profile` trusts `role`) | A01 | `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}` |
| 10 | Privilege Escalation via PocketBase admin | A01 / A05 | `FLAG{th3_und3rsc0re_sl4sh_kn0ws_th3_w4y}` |
| 11 | Path Traversal (`/projects/download?file=`) | A01 | `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}` |
| 12 | Stored XSS (forum comments → cookie theft) | A03 | `FLAG{xss_st0r3d_1s_n0t_4_f34tur3_w1l}` |
| 13 | Forum Search Injection (PocketBase filter) | A03 | — |
| 14 | CSRF (state-changing profile update) | A01 | `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}` |
| 15 | Weak Passwords / exposed MD5 `pw_hint` | A02 / A07 | — |

## Privilege-escalation ladder

Four flags come from climbing from guest to the app's top role, one per rung:

```text
guest ──(02 reset / 08 JWT forge)──▶ user
user  ──(09 PATCH role=cadet)──────▶ cadet / staff
any   ──(06 XXE leaks admin creds)─▶ PocketBase admin
admin ──(10 set own role=god)──────▶ god (top of the app)
```
