# Weak Password Reset Token — Account Takeover

- **OWASP:** A07:2021 – Identification and Authentication Failures
- **Related:** A04:2021 – Insecure Design
- **Flag:** `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}`
- **Authentication Required:** No — only the victim's public email address is needed to calculate the reset token and change the password.

## The Bug

Darkly generates password-reset tokens using the MD5 hash of the user's email:

```text
token = md5(email)
```

Because email addresses are public, anyone can calculate another user's reset token.

The token is predictable, and the application does not require email verification before accepting the password reset. This allows an attacker to change another user's password and take over their account.

## How I Found It

1. I found a public forum post by `benjamin` explaining that the reset token was simply the MD5 hash of his email address. He also revealed that the account recovery code was available in profile settings.

   ![Forum post revealing the vulnerability](Resources/forum.png)

2. The reset page asks for an email address to initiate the password reset process.

   ![Reset password page](Resources/reset-password.png)

3. Benjamin's public profile reveals his email address: `benjamin@student.42.tech`.

   ![Benjamin's profile showing his email](Resources/profile-email.png)

4. I calculated the MD5 hash of his email and submitted it as the reset token with a new password.

5. After successfully changing the password, I logged in using Benjamin's email and the new password.

6. I accessed the profile settings page and found the flag under **Account recovery code**.

   ![Profile settings showing the recovered flag](Resources/settings-flag.png)

## Exploit

The reset token can be calculated locally using the victim's public email address:

```bash
printf '%s' "benjamin@student.42.tech" | md5sum
```

The result is:

```text
f1640a02eeccb971463836da7300b3ba
```

My `exploit.sh` script reproduces the attack:

1. Calculates the predictable MD5 token from the victim's email address.
2. Creates a temporary cookie jar to maintain the HTTP session.
3. Submits the victim's email, calculated token, and new password to `/reset-password/confirm`.
4. Logs in using the victim's email address and the new password, saving the authenticated session cookies.
5. Visits `/profile/me/settings` using the authenticated session.
6. Uses `grep` to extract the flag from the returned HTML page.

**Result:** The application accepts the predictable reset token, allowing the password to be changed without access to the victim's mailbox. After logging in as the victim, the script retrieves the account recovery flag.

```text
FLAG{r3s3t_t0k3n_w4s_just_md5_lol}
```

## Why It's Dangerous

An attacker who knows a user's email address can calculate their reset token and change their password without accessing their mailbox.

This can lead to complete account takeover, exposing private information and allowing access to functionality available to the compromised user.

## Fix

- Generate reset tokens using a cryptographically secure random number generator (CSPRNG).
- Never derive tokens from public information such as email addresses or usernames.
- Store reset tokens securely on the server and associate them with the correct account.
- Make tokens single-use and time-limited.
- Send reset links only to the user's verified email address.
- Rate-limit password reset requests.
- Notify users when their passwords are changed.