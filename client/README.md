# HMCTS Task Manager client

React frontend for [HMCTS Task Manager](../README.md). Sign-in, the landing page, and the task board live here. Tasks are loaded from the Express API. Profiles are read and written in Cloud Firestore from the browser.

The repository guides are the source of truth:

- [Getting started](../README.md#getting-started)
- [Development](../docs/development.md)
- [Deployment](../docs/deployment.md)

## Scripts

From this directory:

| Command | What it does |
| --- | --- |
| `npm start` | Development server at [http://localhost:3000](http://localhost:3000). API calls go to `http://localhost:5000/api` |
| `npm run build` | Writes `build/`. That bundle calls `https://moj-ifz0.onrender.com/api` |
| `npm test` | Jest via Create React App. No test files are checked in |

`taskService.js` chooses the API host from `NODE_ENV`. It does not read `REACT_APP_API_URL`.

## Environment

Copy the Firebase web config into `.env`. Do not commit it.

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

`.env.example` lists extra security and monitoring keys. The pages do not read them. Details are in [docs/development.md](../docs/development.md).

## Render static site

| Setting | Value |
| --- | --- |
| Root directory | `client` |
| Build command | `npm install && npm run build` |
| Publish directory | `build` |

Set the `REACT_APP_FIREBASE_*` variables in Render before the build. Create React App inlines them. Changing one later means rebuilding.

The production API host is hardcoded. Update `src/services/taskService.js` if the API is not `https://moj-ifz0.onrender.com`, then rebuild. Add the site's origin to Firebase Authentication authorized domains, and to the CORS list in `server/server.js` if it is not `https://hmcts.onrender.com`.

## What the UI includes

- Landing page with email/password registration, email/password sign-in, and Google sign-in
- Task list with search, status filter, and sort
- Create, edit, delete, assign, and change status
- Activity log and profile (name, role label, task counts)

The MFA fields on the login form are not connected to Firebase. See the root README.
