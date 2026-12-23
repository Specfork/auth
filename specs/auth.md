# Auth

**Status:** Draft · **Prefix:** AUTH

## Purpose

Accounts, sign-in, second factor, recovery, sessions and API keys for a multi-user web app.

## Options

| Option | Question | Values | Default |
|---|---|---|---|
| sign-in | How do people sign in? | any of: password, email-link, provider | password, email-link, provider |
| signup | Who can create an account? | one of: anyone, owner-only | anyone |
| 2fa | Can people add a code from their phone as a second step? | one of: on, off | on |
| api-keys | Will other programs connect on a person's behalf? | one of: on, off | on |

`email-link` is a one-time sign-in link sent by email; `provider` is signing in with a Google or Microsoft account; `owner-only` is one person's own app (`single_owner` mode). The defaults keep every row, as before options existed.

## Data model

| Entity | Field | Type | Required | Limits |
|---|---|---|---|---|
| User | id, email, username, name, locale, time_zone, week_start, role, locked | id, text, text, text, text, text, enum, enum, bool | yes | email unique, lower-cased, optional only with `signup: owner-only`; username `[a-z0-9-]` 3–40, unique; name 1–100; locale default `en`; time_zone IANA; week_start `monday` (default), `sunday`, `saturday`; role `user` (default), `admin`; locked default false |
| User | email_verified_at, avatar_url, bio, password_hash | time, url, text, text | no | bio ≤ 500 chars; password_hash absent for accounts without a password |
| Session | id, user, token_hash, created_at, last_used_at, confirmed_at | id, id, text, time, time, time | yes | token ≥ 128 random bits, only its SHA-256 stored; ends 30 days after last use or 90 days after creation, whichever is first |
| Token | id, user, kind, token_hash, expires_at, used_at | id, id, enum, text, time, time | yes | kind `verify_email` 24 h, `reset` 1 h, `email_link` 10 min, `set_password` 72 h, `setup` 1 h, `change_email` 24 h; ≥ 128 random bits; single use; only a hash stored |
| SecondFactor | user, secret, enabled_at, backup_codes | id, bytes, time, list | yes | secret encrypted at rest; 10 backup codes, each single use, stored hashed |
| ApiKey | id, user, prefix, key_hash, note, scope, expires_at, last_used_at | id, id, text, text, text, enum, time, time | yes | key ≥ 128 random bits, only its SHA-256 stored; note ≤ 200 chars; scope `user` or `team`; expires_at default 90 days after creation; last_used_at empty until first use |
| Throttle | subject, kind, failures, blocked_until | text, enum, int, time | yes | subject is the lower-cased email (password) or user id (code); kind `password` or `code`; failures counts consecutive failures, reset to 0 on success |

## Requirements

| ID | Requirement | Verified by |
|---|---|---|
| AUTH-1 | User: `id`, `email` (unique, lower-cased), `email_verified_at?`, `username` (unique, `[a-z0-9-]`, 3–40, no `+`), `name`, `locale`, `locked` (default false), `role`: `user`\|`admin` (instance admin), `avatar_url?`, `bio?`, `time_zone` (IANA, required; sign-up proposes the browser's), `week_start` (`monday`\|`sunday`\|`saturday`, default `monday`). | given sign-up with email `Ann@X.com`, when the user is stored, then its email is `ann@x.com` |
| AUTH-2 | Sign up with `email`, `username`, `name` (1–100 chars), a password where `sign-in` includes `password`, and any field another spec requires at sign-up; `locale` defaults to `en`. An account created without a password is completed by its first email-link or provider sign-in. Sign-up can be turned off instance-wide, except for invite links a requiring spec defines (e.g. `@specfork/teams:TEAM-5`). Taken email or username → `taken`. | given sign-up is turned off and no invite link, when someone signs up, then the answer is `signup_closed` |
| AUTH-3 | `[sign-in: password]` Passwords: ≥ 10 chars, ≤ 128, not in the instance's breached/common list, not containing the username or email local part; no composition rules. Admins: ≥ 15 chars. | given password `password1234`, when signing up, then it is refused as `password_common`; given `Password1`, then `password_too_short` |
| AUTH-4 | `[sign-in: password]` Passwords stored with a slow adaptive hash (argon2id, or bcrypt cost ≥ 12). | inspect: given a new account, when its stored `password_hash` is read, then it is an argon2id or bcrypt cost ≥ 12 hash |
| AUTH-5 | Email verification: single-use random token (≥ 128 bits), valid 24 h; verifying sets `email_verified_at`. Unverified users can sign in but can't use actions a requiring spec marks as needing a verified email. | given a verification link sent 25 h ago, when it is opened, then the answer is `token_expired` and the email stays unverified |
| AUTH-6 | `[sign-in: password]` Sign in by email + password; unknown email, wrong password and password-less accounts all give the same `invalid_credentials`. Locked users → `locked`, only after a correct password (else `invalid_credentials`). | given no account for `no@x.com` and an account for `ann@x.com`, when each signs in with a wrong password, then both get `invalid_credentials` with the same status and body |
| AUTH-7 | `[sign-in: provider]` OIDC sign-in (at least Google, Microsoft). Provider email must be verified. An existing account with the same email is linked only if that account's email is verified. | given a local account `ann@x.com` with an unverified email, when Google signs in as `ann@x.com`, then the answer is `email_unverified` and nothing is linked |
| AUTH-8 | `[sign-in: email-link]` Email-link sign-in: single-use, valid 10 minutes, sent only to an existing account's email. The answer to a request is the same whether the email has an account or not. ≤ 3 requests per email per 15 min; a new request voids older links. | given a link requested at 12:00, when it is opened at 12:11, then the answer is `token_expired`; given requests for `ann@x.com` (exists) and `no@x.com`, then both answers are identical |
| AUTH-9 | `[2fa: on]` TOTP 2FA (RFC 6238, 30 s, accepts current and previous step): setup needs a fresh AUTH-23 confirmation and is enabled only after one valid code; 10 single-use backup codes; secret encrypted at rest; turning it off needs an AUTH-23 confirmation and a code or backup code. | given backup code `b1` used once, when `b1` is given again, then the answer is `invalid_code` |
| AUTH-10 | `[2fa: on]` A user with 2FA on must give a code after every first step, whichever it was (password, provider or email link); until then no session exists. | given 2FA on and a valid Google sign-in, when no code is given, then no session is created |
| AUTH-11 | `[sign-in: password]` Password reset: response identical whether the email exists; token single-use, valid 1 h; ≤ 3 requests per email per 15 min; a new request voids older ones; reset signs out all sessions and clears the AUTH-25 count. On an account without a password, reset sets its first one. | given session `s1` open, when the password is reset, then the next request with `s1` gets 401 |
| AUTH-12 | `[sign-in: password]` Change password needs the current one; new ≠ old; every other session of the user is signed out, the current one stays. | given sessions `s1` (current) and `s2`, when the password is changed from `s1`, then `s2` gets 401 and `s1` still works |
| AUTH-13 | Sessions: opaque token of ≥ 128 random bits, only its SHA-256 stored; HTTP-only, Secure, SameSite=Lax cookie; idle timeout 30 days, sliding; whatever its use, a session ends 90 days after it was created; list and revoke own sessions. | given a session used every day, when 91 days have passed since sign-in, then the next request gets 401 |
| AUTH-14 | `[api-keys: on]` API keys: `prefix_` + ≥ 128 random bits; only a SHA-256 hash stored; shown once; `{note, expires_at? (default 90 days), last_used_at, scope: user\|team}`; sent as `Authorization: Bearer`; expired by timestamp. Rotate = new key, old one revoked. A password reset or change does not revoke keys; the user lists and revokes them. | given a key created 91 days ago with the default expiry, when it is used, then the answer is 401 |
| AUTH-15 | Rate limits (fixed window, fail closed): sign-up, sign-in, email-link request, reset, verify: 10/min per IP and per email; second-step code endpoints 5/min per user. Over → 429 with `Retry-After`. | given 10 sign-in attempts from one IP within a minute, when the 11th arrives, then the answer is 429 with `Retry-After` |
| AUTH-16 | Delete account: needs an AUTH-23 confirmation; removes personal data, sessions and keys; owned resources follow the requiring spec's rule (e.g. `@specfork/teams:TEAM-9`), and without one they are deleted with the account. The email is free at once; the username is held for 30 days. | given a deleted account `ann@x.com`, when signing in as it, then `invalid_credentials`; when signing up again with `ann@x.com`, then it succeeds |
| AUTH-17 | State changes from cookie sessions need a non-GET request from the same origin: SameSite=Lax cookie plus an `Origin` check; cross-origin → 403. | given a POST with `Origin: https://evil.test`, when it carries a valid session cookie, then the answer is 403 and nothing changes |
| AUTH-18 | `[signup: owner-only]` The instance runs in `single_owner` mode: the first account is created through the one-time setup link of AUTH-28, becomes the owner and an instance admin, and sign-up then closes; more users exist only if an admin creates them (AUTH-22). | given the owner exists, when a second person signs up, then the answer is `signup_closed` |
| AUTH-19 | `[signup: owner-only]` `email` is optional and sign-in is by `username`; without an email, password reset is only through an operator recovery action on the server that issues a one-time reset link (valid 1 h). | given an owner with no email, when "forgot password" is opened, then it explains the operator recovery action and sends nothing |
| AUTH-20 | `[api-keys: on]` An API key acts as its creator, limited to the creator's current access to the key's scope; it stops working when the creator loses that access, is locked or is deleted. | given a team key whose creator is removed from the team, when the key is used, then the answer is 401 |
| AUTH-21 | API requests are limited to 120 per minute per key or session by default (operator-configurable); responses carry `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`; over → 429 with `Retry-After`. | given 120 calls in one minute with one session, when the 121st arrives, then the answer is 429 |
| AUTH-22 | Instance admins can create users (email or username, name, time zone) even with sign-up off; the new user gets a one-time set-password or first-sign-in link valid 72 h. Admins can lock and unlock users; locking ends the user's sessions at once. | given a user with open session `s1`, when an admin locks them, then the next request with `s1` gets 401 |
| AUTH-23 | Sensitive actions (changing email or password, second-factor changes, API keys, account deletion, and any action a requiring spec marks sensitive) need a confirmation within the last 10 minutes: any first step the account has (password, provider, or a fresh email link), followed by a second-step code where the account has one. | given a sign-in 11 minutes ago and no later confirmation, when the email is changed, then the answer is `confirmation_required` |
| AUTH-24 | `[2fa: on]` A person who lost their phone and backup codes can get back in. An instance admin removes that user's second factor after the user confirms by a link sent to their verified email (valid 1 h); the user is told by email (AUTH-27) and all their sessions end. In `single_owner` mode (`signup: owner-only`) an operator recovery action on the server does the same for the owner. No one can remove a second factor with the password alone. | given a user with 2FA and a lost phone, when an admin starts a reset and the user opens the emailed link, then the next sign-in asks for no code and old sessions get 401 |
| AUTH-25 | `[sign-in: password]` Guessing one account's password slows down, then stops. Consecutive failed password sign-ins are counted per email (existing or not): from the 5th failure on, further attempts for that email are refused with 429 for a wait that starts at 1 minute and doubles to at most 60 minutes; after 100 consecutive failures password sign-in for that email is refused until a password reset. A successful sign-in or a reset sets the count to 0. Refusals look the same for unknown emails. | given 5 wrong passwords for `ann@x.com`, when the right one is sent 30 s later, then the answer is 429; when sent 61 s later, then sign-in succeeds |
| AUTH-26 | A person can change their email without losing the account to a typo or a thief. Changing needs an AUTH-23 confirmation; a link goes to the new address (single-use, 24 h) and the email changes only when it is opened; the old address is told at once (AUTH-27). The answer is the same whether the new address is free or used by another account; if it is used, nothing changes. | given a change to `new@x.com` requested, when the link has not been opened, then sign-in and mail still use the old address |
| AUTH-27 | People hear about changes to how their account is protected. An email goes to the user within 1 minute when their password is changed or reset, their email is changed (to the old address), a second factor is turned on, off or removed, or an API key is created. These emails cannot be turned off. A user without an email sees the notice at next sign-in. | given a password change, when 1 minute has passed, then one email saying so is in the user's inbox |
| AUTH-28 | Being first to reach a fresh server never makes someone the admin. The first instance admin is created through a one-time setup link (valid 1 h) that an operator action on the server issues; without it no account can become admin. Admins grant and revoke the admin role; the last admin who is not locked cannot be demoted, locked or deleted (`last_admin`). | given one admin, when they try to delete their own account, then the answer is `last_admin` |
| AUTH-29 | `[2fa: on]` An instance admin must have 2FA on before any admin action; without it the answer is `2fa_required`. | given an admin without 2FA, when they lock a user, then the answer is `2fa_required` and the user is not locked |
| AUTH-30 | `[2fa: on]` Guessing a code slows down, then stops. From the 5th consecutive wrong code for a user, further codes are refused with 429 for a wait that starts at 1 minute and doubles to at most 60 minutes; a correct code sets the count to 0. | given 5 wrong codes, when a correct code is sent 30 s later, then the answer is 429 |

## Invariants

| ID | Always true | Attacked by |
|---|---|---|
| AUTH-I1 | Once the first admin exists, there is always at least one admin who is not locked. | last-admin-cannot-go, last-admin-cannot-go-no-2fa |
| AUTH-I2 | No session or API key works after its user is locked or deleted. | locked-user-is-out, locked-user-is-out-no-2fa |
| AUTH-I3 | Without signing in, nobody can tell whether an email has an account from sign-in, password reset or email-link requests: the answers are identical. | no-email-oracle-password, no-email-oracle-link |
| AUTH-I4 | `[2fa: on]` A user with 2FA on never holds a session that was created without a valid code or backup code. | no-session-without-code |

## Operations

Used by the scenarios in [checks/auth.yaml](../checks/auth.yaml). `advance_time` and `reset` are reserved.

| Operation | Inputs | Result | Errors |
|---|---|---|---|
| setup_admin | email, username, name, password | user_id, session | `token_expired` |
| sign_up | email, username, name, password? | user_id, session | `taken`, `signup_closed`, `password_common`, `password_too_short` |
| sign_in | email, password | session, needs_code | `invalid_credentials`, `locked` |
| give_code | session, code | session | `invalid_code` |
| request_reset | email | answer, sent_to_inbox | none |
| request_email_link | email | answer, sent_to_inbox | none |
| whoami | session | user_id | `unauthorized` |
| lock_user | user_id | none | `last_admin`, `2fa_required` |
| delete_account | none | none | `last_admin`, `confirmation_required` |
| enable_2fa | none | secret, backup_codes | `confirmation_required` |

## Examples

- sign-up with `Ann@X.com` → stored `ann@x.com`
- `password1234` → `password_common`; `Password1` → `password_too_short`
- wrong password for `ann@x.com` (exists) and `no@x.com` (doesn't) → identical `invalid_credentials`
- email link opened after 11 minutes → `token_expired`
- 5 wrong passwords, right one after 30 s → 429; after 61 s → signed in
- session used daily, day 91 → 401
- password changed from session `s1` → `s2` gets 401, `s1` works
- only admin deletes own account → `last_admin`
- 2FA on, Google sign-in, no code → no session

## Out of scope

- SAML/SCIM, passkeys (planned next), CAPTCHA.
- Hiding from a signed-out visitor that an email is taken at sign-up (AUTH-2 answers `taken`); see Decisions.

## Decisions

- NIST 800-63B password rules instead of the source's composition rules (7 chars, upper/lower/digit).
- Rate limiting fails closed; the source failed open.
- Magic link 10 minutes, as the source intended (its code said 10 hours).
- 0.2: no hard dependency on `@specfork/teams`; personal apps use `single_owner` mode. Time zone lives on the user because most requiring specs need one.
- 0.4: options. `single_owner` mode is the `signup: owner-only` choice; the defaults keep every row so specs requiring 0.3 behaviour get the same bundle.
- 0.4: per-account throttling (AUTH-25, AUTH-30). Per-IP and per-minute limits alone allowed 14,400 password guesses a day against one account; NIST 800-63B asks for at most 100 consecutive failures. The cost is that anyone can make a victim wait or reset; a reset by email always works, and refusals are the same for unknown emails so the throttle is not an account oracle.
- 0.4: second-factor setup and removal need a confirmation by whatever first step the account has, not "the current password": accounts that sign in only by provider or email link have no password, and admins must be able to turn 2FA on (AUTH-29).
- 0.4: sessions get an absolute lifetime (90 days). A sliding idle timeout alone lets a stolen session live as long as the thief keeps using it.
- 0.4: the first admin comes from an operator-issued setup link, never from being first to sign up; a fresh public deployment is otherwise a race.
- Sign-up still answers `taken` for a used email. Hiding it needs an email round trip before any account exists, which requiring specs with invite flows would have to follow; AUTH-I3 covers the entry points where an oracle is cheap to close.
- One area file holds all rows although it is over the cheap-buildable size limit (FMT-13): splitting would change IDs that other specs cite.
