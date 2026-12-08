# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately to Humza Butt ([Hum2a](https://github.com/Hum2a)).

Use GitHub private vulnerability reporting:

[https://github.com/Hum2a/MinistryOfJustice-HMCTS/security/advisories/new](https://github.com/Hum2a/MinistryOfJustice-HMCTS/security/advisories/new)

If that form is unavailable, open a private GitHub contact with [Hum2a](https://github.com/Hum2a). Do not open a public issue, and do not include live tokens, service-account JSON, or `.env` contents in the report. Describe the affected path, the impact, and enough detail to reproduce it.

`client/public/.well-known/security.txt` lists `security@hmcts.onrender.com`. That mailbox is not a confirmed contact for this repository. Use the GitHub link above.

## What this app actually does

These are properties of the code in this repository, not a promise about a hosted environment.

- Sign-in is Firebase Authentication (email/password and Google). The API does not issue its own passwords or sessions.
- Task routes require `Authorization: Bearer <Firebase ID token>` and check it with `firebase-admin` `verifyIdToken`.
- Registration checks password length (at least 8 characters) and `securityUtils.validatePassword` (upper case, lower case, a number, and a symbol).
- `securityUtils.sanitizeInput` strips `<` and `>` from strings it is asked to clean. Task fields are stored as submitted by the API.
- CORS allows `http://localhost:3000` and `https://hmcts.onrender.com`.

## What it does not do

An earlier `SECURITY.md` described rate limits, JWT refresh tokens, bcrypt, helmet, CSRF enforcement, account lockout, encrypted backups, a WAF, and mandatory MFA. Those controls are not implemented here. The draft is kept, with that warning, in [docs/security-baseline.md](docs/security-baseline.md).

In particular:

- Multi-factor authentication is not active. The login form has an MFA step, `otpauth` is imported and unused, and `securityConfig.auth.mfa.enabled` is `false`.
- Profile roles (User, Manager, Admin) are labels in Firestore. The API does not check them.
- The API has no rate limiting and no security-header middleware.
- `taskService` logs request bodies in the browser console.

## Supported versions

There are no versioned releases. Security fixes land on `master`.

| Branch | Receives fixes |
| --- | --- |
| `master` | Yes |
| anything else | No |
