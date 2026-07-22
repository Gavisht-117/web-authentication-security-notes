# Web Authentication Security Notes

Portfolio case studies from 14 completed authentication labs in PortSwigger Web Security Academy.

## Overview

This repository presents three representative, defensive case studies from authorized web-security training. Each note explains the observed authentication weakness, its potential security impact, and practical remediation.

The purpose is to demonstrate security reasoning and responsible technical documentation not to publish attack instructions or test real-world systems.

## Case studies

| Case study | Focus | Key defensive takeaway |
| --- | --- | --- |
| [Brute-forcing a stay-logged-in cookie](case-studies/01-login-logic-or-username-enumeration.md) | Persistent authentication | Use opaque, server-managed session tokens rather than password-derived cookie values. |
| [Broken brute-force protection, IP block](case-studies/02-broken-brute-force-protection-ip-block.md) | Login rate limiting | Apply consistent, account-aware controls instead of relying only on temporary IP blocks. |
| [Password brute force via password change](case-studies/03-password-brute-force-via-password-change.md) | Password-change flows | Apply authentication protections consistently across all account-management endpoints. |

## Skills demonstrated

- Inspecting HTTP requests and responses with Burp Suite
- Evaluating authentication, session, and account-management behavior
- Identifying how implementation details can create security risk
- Mapping observations to realistic impact and defense-in-depth remediation
- Writing concise, responsible security documentation

## Scope and responsible use

- All work was completed exclusively in PortSwigger Web Security Academy's authorized training labs.
- These notes omit credentials, exploit payloads, copied lab content, and reproducible attack walkthroughs.
- Do not test systems without explicit authorization.
