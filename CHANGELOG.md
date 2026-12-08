# Changelog

Notable changes to HMCTS Task Manager, taken from the history of `master`. This project is not versioned with tags. Dates are the days the commits landed.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Documentation

- Rewrote the README so it matches the client and the Express API, and replaced placeholder names and the MIT licence claim.
- Added guides for architecture, development, deployment, and the task API.
- Added a code of conduct, support notes, changelog, issue and pull request templates, code owners, and EditorConfig.
- Moved the previous security write-up to `docs/security-baseline.md` and replaced `SECURITY.md` with a reporting policy.

## [2025-04-08]

### Added

- Ministry of Justice logo, favicon set, and screenshots of the landing page, task board, task form, and profile.
- Server `.env.example`, a server README for Render, and the first root README and `CONTRIBUTING.md`.

### Changed

- Production task requests target `https://moj-ifz0.onrender.com/api`. CORS allows `http://localhost:3000` and `https://hmcts.onrender.com`.
- The API reads `FIREBASE_SERVICE_ACCOUNT` when it is set, and falls back to a local service-account file in development.
- Public files (`humans.txt`, `robots.txt`, `sitemap.xml`, `security.txt`) point at `hmcts.onrender.com`.
- New tasks send the due date as `YYYY-MM-DD` rather than a full ISO string.
- Client `security.js` gained `sanitizeData`, shared by the unused API and monitoring helpers.

## [2025-04-07]

### Added

- Create React App client (`task-manager-client`) with React Router, a landing page, and the task board.
- Express API (`task-manager-api`) with Firestore task create, read, update, status patch, and delete.
- Firebase Authentication: email/password registration and sign-in, then Google sign-in.
- Signed-in route guard, logout, and user profiles in Firestore (`users`), including an editable name and role label.
- Assignee picker, due time on create and edit, and per-user counts for tasks created, assigned, and completed.
- Per-task activity log for create, update, status change, and delete.
- Client security helpers, an axios API wrapper, and a browser monitoring helper. The task board calls `taskService` rather than those wrappers.

[Unreleased]: https://github.com/Hum2a/MinistryOfJustice-HMCTS/compare/master...HEAD
[2025-04-08]: https://github.com/Hum2a/MinistryOfJustice-HMCTS/commits/master/?since=2025-04-08&until=2025-04-09
[2025-04-07]: https://github.com/Hum2a/MinistryOfJustice-HMCTS/commits/master/?since=2025-04-07&until=2025-04-08
