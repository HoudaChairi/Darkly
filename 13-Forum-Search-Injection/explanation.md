# PocketBase Filter Injection via Forum Search

- **OWASP:** A03:2021 – Injection
- **CWE:** CWE-943 – Improper Neutralization of Special Elements in Data Query Logic
- **Flag:** No flag for this breach.
- **Authentication:** Not required.

## The Bug

The forum search feature uses user input to build a PocketBase filter.

The problem is that the search input is inserted into the filter without being safely handled. This allows special filter syntax to change the original query.

Instead of searching only for matching posts, an attacker can inject a condition that is always true and retrieve posts that should not match the search.

## How I Found It

1. I tested the forum search using the term `hello`:

   ```http
   GET /forum?search=hello
   ```

2. Next, I tried a filter injection payload using the same search term:

   ```text
   hello" || "1"="1
   ```

   The payload closes the original string and adds an OR condition that is always true.

3. The difference in the returned forum posts showed that the search filter could be manipulated.

## Exploit

I used `exploit.sh` to compare two searches:

1. A normal search using `hello`.
2. An injected search using `hello" || "1"="1`.

The script counts the returned forum post links in both responses.

The injected search returns posts that do not match the original search term, confirming the filter injection.

## Why It's Dangerous

- **Filter bypass:** An attacker can manipulate the original search conditions.
- **Unauthorised data exposure:** Posts that should not appear in the original search results may become accessible.
- **Privacy risk:** Other users' forum content may be exposed.

## Fix

- Use parameterised PocketBase filters instead of concatenating user input.
- Never insert raw user input directly into a filter expression.
- Enforce collection API rules on the server.
- Validate and safely handle search input before building database queries.