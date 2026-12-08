# HMCTS Task Manager

**Casework tasks, with an owner, a due date, and a record of who changed them.**

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)

HMCTS Task Manager is a small web app for creating and tracking casework tasks. A React client handles sign-in and the task board. An Express API stores tasks in Cloud Firestore and checks a Firebase ID token on every request. Profiles, including task counts, live in Firestore and are read directly by the client.

Humza Butt ([Hum2a](https://github.com/Hum2a)) maintains this repository. The interface uses Ministry of Justice branding. It is not an official HM Courts & Tribunals Service product.

There is no public demo at the moment. The hosts named in the client and in `humans.txt` (`hmcts.onrender.com` and `moj-ifz0.onrender.com`) respond with `Not Found`. Screenshots below are from the app itself.

## Contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Further reading](#further-reading)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Screenshots

| Landing page | Task board |
|:---:|:---:|
| ![Landing page with Ministry of Justice branding, feature cards, and Get Started](client/public/landingpage.png) | ![Task board with search, status filter, and two task cards](client/public/TaskPage.png) |

| New task | Profile |
|:---:|:---:|
| ![Task creation form](client/public/TaskCreation.png) | ![User profile with task statistics](client/public/Profile.png) |

## Features

- Email and password registration and sign-in, plus Google sign-in, through Firebase Authentication.
- A landing page at `/` and a task board at `/tasks`. The board is wrapped in a route guard and sends signed-out visitors back to `/`.
- Create, edit, and delete tasks. Each task has a title, description, due date, optional due time, and a status of Pending, In Progress, or Completed.
- Assign a task to one or more people from the `users` collection.
- Search titles, descriptions, and statuses. Filter by status. Sort by due date or status.
- An activity log on each task for create, update, status change, and delete.
- A profile panel with name, email, a role label (User, Manager, or Admin), and counts of tasks created, assigned, and completed.
- Sign out from the task board.

A few things in the UI are not wired through:

- The sign-in form can show a multi-factor step, and `otpauth` is imported, but `authService.login` never asks for a second factor and `authService.verifyMFA` is not defined. `securityConfig.auth.mfa.enabled` is `false`.
- The profile stores a role. Nothing on the API checks that role.
- `client/src/services/apiService.js` and `monitoringService.js` are not used by the pages. Task calls go through `taskService.js` and `fetch`.

## Tech stack

| Layer | What it uses |
| --- | --- |
| Client | React 18, React Router 6, Create React App 5 (`react-scripts`) |
| Sign-in and profiles | Firebase Authentication and Cloud Firestore (client SDK 9) |
| API | Express 4, `firebase-admin` 11, Firestore |
| Styling | Plain CSS (`LandingPage.css`, `TaskManager.css`) and Inter from Google Fonts |

`mongoose` is listed in `server/package.json` and is not used. `styled-components` and `axios` are client dependencies. The pages do not import them. `axios` is only referenced by the unused `apiService`.

## Getting started

### Prerequisites

- Node.js 18 or later, and npm
- A Firebase project with Email/Password and Google sign-in enabled, and Cloud Firestore
- A Firebase Admin SDK service account for the API (keep the JSON out of git)

### Install

```bash
git clone https://github.com/Hum2a/MinistryOfJustice-HMCTS.git
cd MinistryOfJustice-HMCTS

cd client && npm install
cd ../server && npm install
```

### Environment variables

Create `client/.env` and `server/.env`. Use placeholders. Do not commit either file, and do not paste a real service-account key into the repository.

**Client** (`client/.env`). `client/src/firebase/firebase.js` reads these. A commented template is in `client/.env.example`. Most of the keys in that example (monitoring, encryption, rate limits) are not read by the running pages.

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

`taskService.js` does not read `REACT_APP_API_URL`. In development it calls `http://localhost:5000/api`. A production build calls `https://moj-ifz0.onrender.com/api`.

**Server** (`server/.env`). See `server/.env.example`.

```bash
PORT=5000
NODE_ENV=development
FIREBASE_DATABASE_URL=https://your-project-id.firebaseio.com
# Production: the whole service-account JSON on one line.
# Leave empty in development if you use the local file described below.
FIREBASE_SERVICE_ACCOUNT=
```

`CLIENT_URL` is in the example file. `server.js` does not read it. Allowed browser origins are hardcoded as `http://localhost:3000` and `https://hmcts.onrender.com`.

If `FIREBASE_SERVICE_ACCOUNT` is empty, the process loads a local Admin SDK JSON file. The filename is hardcoded in `server/server.js`. `server/.gitignore` ignores `*.json`, so that key stays on your machine. The process exits if neither the variable nor the file can be loaded.

### Run

Use two terminals, from the repository root.

```bash
# API
cd server
node server.js

# Client
cd client
npm start
```

Open [http://localhost:3000](http://localhost:3000). Register an account, then open the task board.

`npm start` inside `server/` runs `node src/server.js`. That path is not the API entry point. The file that listens is `server/server.js`, so start it with `node server.js`. `npm run dev` has the same mismatch (`nodemon src/server.js`).

## Scripts

| Where | Command | What it does |
| --- | --- | --- |
| `client/` | `npm start` | Development server on port 3000 |
| `client/` | `npm run build` | Production build in `client/build` |
| `client/` | `npm test` | Create React App's Jest runner. No test files are checked in |
| `client/` | `npm run eject` | Ejects Create React App. One way, and not required |
| `server/` | `node server.js` | Starts the API on `PORT` or 5000 |
| `server/` | `npm start` | Points at `src/server.js`, which is not in this repo |
| `server/` | `npm run dev` | Nodemon against that same missing path |
| `server/` | `npm test` | Jest. No test files are checked in |

There is no root `package.json`, and no `lint` or `format` script in either package.

## Project structure

```
.
├── client
│   ├── public            Static files, icons, and screenshots
│   └── src
│       ├── components    Profile modal, route guard, login and register
│       ├── config        Password rules and sanitising helpers
│       ├── context       Auth context
│       ├── firebase      Client Firebase init
│       ├── pages         Landing page and task board
│       ├── services      Auth, users, tasks (plus unused API and monitoring helpers)
│       └── styles
├── server
│   ├── server.js         Express app, auth middleware, task routes
│   └── src/firebase      Unused client-style Firebase init
├── docs                  Architecture, development, deployment, API
├── CONTRIBUTING.md
├── SECURITY.md
└── SUPPORT.md
```

## Deployment

The app is set up as two Render services: a static site for `client/` and a Node web service whose root is `server/`. Full steps, including the environment variables each service needs and the CORS allow-list, are in [docs/deployment.md](docs/deployment.md).

Shorter notes live in [client/README.md](client/README.md) and [server/README.md](server/README.md).

Bind the API to the platform port. `server.js` uses `process.env.PORT || 5000`. Render sets `PORT` for you. The filesystem on Render is ephemeral, so the Admin SDK key has to arrive through `FIREBASE_SERVICE_ACCOUNT`, not as a file copied onto the instance.

## Further reading

- [Architecture](docs/architecture.md) — how a task moves from the form to Firestore
- [Development](docs/development.md) — local setup, Firebase console, and the script mismatch
- [Deployment](docs/deployment.md) — Render static site and web service
- [API](docs/api.md) — the six task routes and the token they expect
- [Security baseline notes](docs/security-baseline.md) — an older draft of controls this codebase does not implement

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). The default branch is `master`.

Security reports go through [SECURITY.md](SECURITY.md), not a public issue.

## Licence

This repository does not include a licence file. `server/package.json` contains `"license": "ISC"`, which is package metadata only and is not a grant of rights to the rest of the project.

Until Humza Butt adds a licence, do not assume you can copy, modify, or redistribute this code. The Ministry of Justice logo in `client/public` is a third-party mark and is not covered by any licence you might add later for the source.

## Contact

Humza Butt — GitHub [@Hum2a](https://github.com/Hum2a)

Questions about running the app: [SUPPORT.md](SUPPORT.md).
