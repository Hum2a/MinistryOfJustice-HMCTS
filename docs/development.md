# Development

Local development needs the React app and the Express API running together, plus a Firebase project you control.

## Prerequisites

- Node.js 18 or later and npm
- A Firebase project

In the Firebase console, for that project:

1. Enable **Authentication → Email/Password**.
2. Enable **Authentication → Google** if you want the Google button.
3. Create a **Cloud Firestore** database.
4. Generate an Admin SDK private key (Project settings → Service accounts → Generate new private key). Store it outside the repository.

Firestore rules have to allow the signed-in client to read and write `users`, and to read `tasks` if you use the client-side stat fallback in `userService.getUserTaskStats`. Task create, update, and delete go through the Admin SDK, which bypasses security rules. Tighten the rules so browsers cannot write `tasks` directly.

## Install and configure

From a clone of [Hum2a/MinistryOfJustice-HMCTS](https://github.com/Hum2a/MinistryOfJustice-HMCTS):

```bash
cd client && npm install
cd ../server && npm install
```

**`client/.env`** — values come from the Firebase web app config. Leave them empty in git.

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Create React App only exposes variables that start with `REACT_APP_`. Changing them requires a restart of `npm start`.

`client/.env.example` also lists monitoring endpoints, encryption keys, cookie flags, and rate limits. The pages do not read those. `security.js` references `process.env.COOKIE_DOMAIN`, which Create React App will not inject unless it is renamed to `REACT_APP_COOKIE_DOMAIN`. Treat that example file as a leftover checklist, not as the contract for the app.

**`server/.env`**

```bash
PORT=5000
NODE_ENV=development
FIREBASE_DATABASE_URL=https://your-project-id.firebaseio.com
FIREBASE_SERVICE_ACCOUNT=
```

Two ways to give the API a credential:

- Put the service-account JSON on one line in `FIREBASE_SERVICE_ACCOUNT`, or
- Leave that variable unset and place the JSON file where `server/server.js` requires it.

`server/.gitignore` ignores every `*.json` file in that directory, which covers the key and also means you cannot commit a `package-lock.json` for the server. The server directory has no lockfile today.

Do not put the private key, `FIREBASE_SERVICE_ACCOUNT`, or the client API key into issues, pull requests, or docs.

## Run

```bash
# terminal 1
cd server
node server.js

# terminal 2
cd client
npm start
```

The client is at [http://localhost:3000](http://localhost:3000). The API is at [http://localhost:5000](http://localhost:5000).

`npm start` and `npm run dev` in `server/` both target `src/server.js`. The implementation is `server.js` in the server directory. Until that script is updated, use `node server.js`.

The client calls `http://localhost:5000/api` only when `NODE_ENV` is not `production`. `npm start` sets that for you. A production build (`npm run build`) calls `https://moj-ifz0.onrender.com/api` instead, which is hardcoded in `client/src/services/taskService.js`.

## Day-to-day checks

| Check | Command | Expectation today |
| --- | --- | --- |
| Client unit tests | `cd client && npm test` | Jest starts. There are no `*.test.js` files in the repo |
| API tests | `cd server && npm test` | Jest starts and reports no tests |
| Lint | — | ESLint is the Create React App default. There is no `npm run lint` |
| Format | — | Prettier is not configured |

`client/.gitignore` ignores `.eslintrc.js` and `.prettierrc`, so local style config would not be shared.

## Working on a change

The default branch is `master`. Branch from that, keep secrets out of the diff, and open a pull request using the template in `.github/PULL_REQUEST_TEMPLATE.md`.

When you change a route or a Firestore field, update [api.md](api.md) and, if the setup steps change, this file and the root [README](../README.md).

## Branding files

Icons and the Ministry of Justice logo live in `client/public/`. `client/public/index.html` already links the favicon set. Screenshots used by the README are the real captures in that folder:

| File | What it shows |
| --- | --- |
| `landingpage.png` | Landing page |
| `TaskPage.png` | Task board |
| `TaskCreation.png` | Create-task form |
| `Profile.png` | Profile panel |

`manifest.json` also references `screenshot1.png` and `add-task.png`. Those files are not in `public/`.

The logo is a Ministry of Justice mark. Keep it for this interface, and do not treat it as an asset you can relicense.
