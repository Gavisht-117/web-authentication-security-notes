# Password Brute Force via Password Change

> **Lab:** Password brute-forcing via password change
>
> **Category:** Authentication
>
> **Tools:** Burp Suite Community Edition, browser

## Authorized scope

This work was performed only in a PortSwigger Web Security Academy training lab. No real-world system was tested.

## Objective

I evaluated whether the password-change functionality enforced controls that prevent password guessing and protect sensitive account changes.

## Observation

While testing the password-change flow, I observed that the application returned different error messages depending on whether the submitted current password was valid. When the current password was valid but the new-password fields did not match, the application returned a different response than when the current password was invalid.

Using Burp Suite, I compared the application responses and found that this difference disclosed password-validation information through the password-change endpoint.

## Security impact

This response difference could allow an attacker to validate password guesses through a sensitive account-management function. If password-change controls do not provide the same protections as the login flow, the weakness could contribute to unauthorized account access.

## Recommended remediation

- Use consistent, generic error responses for password-change failures so responses do not disclose whether the current password was valid.
- Apply rate limiting and account-level protections consistently to password-change flows as well as login flows.
- Require reauthentication and MFA for sensitive account changes where appropriate.
- Monitor and alert on repeated failed password-change attempts; securely invalidate suspicious sessions.

## Lesson learned

Authentication protections must be applied consistently across all account-management features, not only the login page. Small differences in server responses can reveal sensitive validation information, so testing should include both normal authentication and password-management flows.


