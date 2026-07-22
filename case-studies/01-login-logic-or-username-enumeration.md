# Brute-Forcing a Stay-Logged-In Cookie

> **Lab:** Brute-forcing a stay-logged-in cookie
>
> **Category:** Authentication
>
> **Tools:** Burp Suite Community Edition, browser

## Authorized scope

This work was performed only in a PortSwigger Web Security Academy training lab. No real-world system was tested.

## Objective

I evaluated whether the application's persistent-login cookie securely protected account authentication and whether its format exposed password-related information.

## Observation

While inspecting the persistent-login cookie, I found that it used Base64 encoding for a value containing a username and a password-derived MD5 hash. Base64 is an encoding method, not encryption, so the cookie format exposed information that could be decoded and analyzed.

Using Burp Suite, I observed that the application relied on this predictable, password-derived value for persistent authentication rather than an opaque server-managed session token.

## Security impact

If a persistent-login cookie exposes a fast, password-derived hash, an attacker who obtains or analyzes the cookie could attempt to recover weak passwords and forge persistent authentication. This could result in unauthorized access to affected accounts.

## Recommended remediation

- Use a cryptographically random, high-entropy opaque token for persistent authentication; store and validate it server-side rather than placing password-derived material in the cookie.
- Protect persistent-login cookies with the `Secure`, `HttpOnly`, and appropriate `SameSite` attributes.
- Rotate and revoke persistent-login tokens on logout, password changes, suspicious activity, and after a reasonable expiry period.
- Store account passwords separately with a slow, salted password-hashing algorithm such as Argon2id, bcrypt, or scrypt. This is important for password storage but does not replace secure session-token design.


## Lesson learned

I learned that encoding is not encryption, and that a persistent-login feature must not use password-derived data as a client-side authentication token. Session design and password storage are separate security concerns: both need strong controls to protect accounts.

