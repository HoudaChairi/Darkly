# Path Traversal — Arbitrary File Read via `/projects/download`

- **OWASP:** A01:2021 – Broken Access Control (Path Traversal)
- **CWE:** CWE-22 – Improper Limitation of a Pathname to a Restricted Directory
- **Flag:** `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`
- **Authentication:** Required (any logged-in student account)

## The Bug

Darkly exposes a file-download endpoint that takes the target file from a `file` query parameter:

```text
/projects/download?file=<name>
```

The server joins the requested name onto a base directory and returns the file, **without sanitizing the path**. By prefixing the name with `../`, the request climbs out of the intended directory and reads a file that is not meant to be served:

```text
/projects/download?file=../private_notes.txt
```

The application itself admits this in the leaked note: *"emilie keeps saying `/projects/download` joins paths without sanitizing. it's fine."*

## Related Finding — Breach 7: Security Misconfiguration

The file `private_notes.txt` was already exposed through a separate vulnerability documented in **Breach 7 — Security Misconfiguration: Multiple Hardening Failures**.

See [Breach 7 — Security Misconfiguration](../07-Security-Misconfiguration/explanation.md) for the details.

This is an important distinction: Breach 7 documents the information disclosure, while this breach demonstrates that the `/projects/download` endpoint allows access to files outside its intended directory through path traversal.

## How I Found It

1. The `/projects` page contains HTML comments left by the developers that point straight at the endpoint:

   ```html
   <!-- hey if you're reading source: faq_darkly.pdf has a note at the bottom. not a bug. — dorian -->
   <!-- dorian: /projects/download serves any file you ask for. wil: it's a feature, not a directory listing. -->
   <!-- emilie: half these XP values are made up. wil: ALL software is made up if you think about it. -->
   ```

   The second comment — *"`/projects/download` serves any file you ask for"* — is the lead.

2. I targeted a file I was not supposed to reach, `private_notes.txt`, and first asked for it directly inside the data directory. The server returned **404 Not Found**.

   ```text
   GET /projects/download?file=data/private_notes.txt
   ```

   ![First request — data/private_notes.txt returns 404](Resources/first_req.png)

3. I tried an explicit current-directory prefix. The server again returned **404 Not Found**, confirming the file is not located where the endpoint serves from.

   ```text
   GET /projects/download?file=./private_notes.txt
   ```

   ![Second request — ./private_notes.txt returns 404](Resources/Screenshot%20From%202026-12-15%2016-40-23.png)

4. I climbed one directory up with `../`. The server returned **200 OK** and the full contents of the file — the path traversal succeeded.

   ```text
   GET /projects/download?file=../private_notes.txt
   ```

   ![Third request — ../private_notes.txt returns 200 and the flag](Resources/Screenshot%20From%202026-12-15%2016-41-04.png)

## Exploit

The vulnerability is reproduced with a single GET request carrying a `../` prefix:

```bash
curl -sS "http://localhost:4942/projects/download?file=../private_notes.txt"
```

My `exploit.sh` script reproduces the exact sequence captured in `Resources/`:

1. Establishes a session (see the authentication note below).
2. Requests `file=data/private_notes.txt` — expected **404 Not Found**.
3. Requests `file=./private_notes.txt` — expected **404 Not Found**.
4. Requests `file=../private_notes.txt` — expected **200 OK**, which returns the file.
5. Extracts the flag from the final response with `grep`.

## Why It's Dangerous

An attacker who controls the `file` parameter can step outside the intended directory with `../` and read files the application never meant to serve. Depending on the serving directory's position in the filesystem, this can expose internal notes, configuration, credentials, or source code.

The following impact is **theoretical** and was **not tested here** — only `../private_notes.txt` was verified:

- Reading application configuration or secrets by traversing further up the tree.
- Reading arbitrary files outside the web root (e.g. deeper `../../` chains).

## Fix

- Never build filesystem paths directly from user input.
- Resolve the requested path (e.g. `realpath`) and verify it stays **inside** an allow-listed base directory before serving it; deny by default.
- Reject any input containing `..`, absolute paths, or path separators.
- Prefer mapping user input to an internal allow-list of known file identifiers instead of accepting raw filenames.
- Serve downloadable files from a dedicated directory that contains nothing sensitive.
