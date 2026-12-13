# Unrestricted File Upload — Avatar Accepts `.php`

- **OWASP:** A04:2021 – Insecure Design
- **CWE:** CWE-434 – Unrestricted Upload of File with Dangerous Type
- **Flag:** `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`
- **Authentication:** Required (any logged-in student account — here, `Dorian`)

## The bug

The profile settings page provides an **Avatar → Upload image** field intended to accept image files only.

However, the server does not properly validate uploaded file types. It accepts files with non-image extensions, such as `.php`, instead of restricting uploads to legitimate image formats.

The application trusts the client to submit an image without enforcing that restriction server-side.

## How I found it

1. Signed in as the student `Dorian` and opened **Profile settings → Avatar**.

   ![Avatar settings](Resources/Pasted_image.png)

2. Created a file named `script.php` containing a simple PHP script that prints `Hello World`:

   ```php
   <?php
   echo "Hello World";
   ?>
   ```

3. Selected `script.php` instead of an image and clicked **UPLOAD**.

   ![PHP file selected](Resources/Screenshot%20From%202026-12-12%2015-23-53.png)

4. The server accepted the file and displayed a confirmation containing the flag.

   ![Upload accepted](Resources/flag.png)

## Exploit

The following PHP file was used as a proof of concept to test the upload restrictions:

```php
<?php
echo "Hello World";
?>
```

Despite not being an image, the file was accepted by the avatar upload functionality.

**Server response:**

```text
Unrestricted upload accepted: FLAG{unr3str1ct3d_upl0ad_g0_brrr}
```

This confirms that the server does not properly restrict the file types it accepts.

## Why it's dangerous

Unrestricted file uploads can lead to several security issues:

- **Remote Code Execution (RCE):** If uploaded PHP files are stored in a web-accessible directory where PHP execution is enabled, an attacker may be able to execute server-side code.
- **Stored XSS:** Malicious HTML or SVG files could be served to other users and potentially execute client-side scripts.
- **Storage Abuse:** Attackers could upload unwanted or excessively large files, consuming server storage.

PHP execution was not independently verified, so RCE remains a potential impact rather than a confirmed finding.

## Fix

- Validate file extensions and actual content server-side using an allowlist.
- Verify MIME types and magic bytes instead of trusting client-provided values.
- Re-encode uploaded images to remove potentially embedded content.
- Store uploads outside the web root or disable script execution in the upload directory.
- Generate random server-side filenames instead of retaining user-supplied filenames.
- Enforce file-size limits.
- Serve uploaded files with appropriate `Content-Type` and `Content-Disposition` headers.
