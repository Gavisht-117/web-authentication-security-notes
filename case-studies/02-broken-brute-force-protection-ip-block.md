# Broken Brute-Force Protection, IP Block

> **Lab:** Broken brute-force protection, IP block
>
> **Category:** Authentication
>
> **Tools:** Burp Suite Community Edition, browser

## Authorized scope

This work was performed only in a PortSwigger Web Security Academy training lab. No real-world system was tested.

## Objective

I evaluated whether the application's IP-based failed-login protection reliably detected and limited repeated password-guessing attempts.

## Observation

I observed that several failed login attempts triggered a temporary IP-based block. However, a successful login reset the failure counter, even though it was unrelated to the account being assessed.

Using Burp Suite to inspect the application's response behavior, I found that the protection was tied primarily to the source IP and that the reset condition made the failed-attempt threshold unreliable. The control did not consistently limit repeated password-guessing attempts against an account.

## Security impact

An attacker could potentially evade the intended IP-based threshold and make more password guesses than the application allows. Where users have weak passwords, this could increase the risk of unauthorized account access.


## Recommended remediation

- Apply rate limits and failed-attempt controls to the targeted account as well as the source IP; do not rely on IP address alone.
- Maintain failure counters within a rolling time window and ensure that a successful login only affects the relevant account's counter.
- Use progressive delays, temporary account protections, and risk-based detection rather than a short, fixed IP block.
- Require MFA for sensitive accounts and monitor repeated failed attempts across accounts and network sources.

## Lesson learned

I learned that a security control can appear effective in a simple test while still failing because of its state-management logic. Brute-force protections need to be tested across login outcomes, accounts, and request patterns—not only by checking whether a single IP block appears.

