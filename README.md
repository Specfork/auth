---
specfork: 1
name: "@specfork/auth"
summary: Email/password, OIDC and magic-link sign-in, TOTP 2FA, password reset, sessions, API keys.
license: CC-BY-4.0
tags: [base, accounts]
derived_from:
  repo: https://github.com/calcom/cal.com
  commit: 0f19cc46ef6b6426ee398c670575b3c96be7af9e
  url: https://cal.com
  license: MIT
---

# Auth

Accounts and sign-in for a multi-user web app. Partly derived from Cal.com's auth; password and rate-limit rules follow NIST 800-63B instead.
Not affiliated with or endorsed by Cal.com, Inc. The name is used only to credit the source.

| Area | Prefix | Covers |
|---|---|---|
| [auth.md](specs/auth.md) | AUTH | Users, sign-up, sign-in, 2FA, reset, sessions, API keys, rate limits, lockout, email change, security notices, first admin, deletion |

Four options choose what is built: how people sign in (password, email link, Google or Microsoft), who can create an account, whether a phone code can be added, and whether API keys exist. Invariants and the scenarios that attack them are in [specs/auth.md](specs/auth.md) and [checks/auth.yaml](checks/auth.yaml).
