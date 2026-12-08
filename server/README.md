# HMCTS Task Manager server

Express API for [HMCTS Task Manager](../README.md). It verifies a Firebase ID token and reads and writes the Firestore `tasks` collection. User profiles are not served from here.

- [API reference](../docs/api.md)
- [Deployment](../docs/deployment.md)
- [Architecture](../docs/architecture.md)

## Run locally

```bash
npm install
node server.js
```

The process listens on `PORT` or `5000`. It will exit if it cannot load Firebase Admin credentials.

`npm start` and `npm run dev` run `node src/server.js` and `nodemon src/server.js`. That file is not the API. Use `node server.js` until the package scripts are pointed at it.

`npm test` runs Jest. There are no test files.

## Environment

See `.env.example`.

```bash
PORT=5000
NODE_ENV=development
FIREBASE_DATABASE_URL=https://your-project-id.firebaseio.com
FIREBASE_SERVICE_ACCOUNT=
```

If `FIREBASE_SERVICE_ACCOUNT` is unset, `server.js` loads a local service-account JSON file. The filename is the path in that file's `require(...)`. `*.json` is gitignored in this directory. Do not commit the key.

`CLIENT_URL` is not read. Browsers allowed by CORS are `http://localhost:3000` and `https://hmcts.onrender.com`.

## Routes

Every route needs `Authorization: Bearer <Firebase ID token>`.

| Method | Path |
| --- | --- |
| `GET` | `/api/tasks` |
| `GET` | `/api/tasks/:id` |
| `POST` | `/api/tasks` |
| `PUT` | `/api/tasks/:id` |
| `PATCH` | `/api/tasks/:id/status` |
| `DELETE` | `/api/tasks/:id` |

Request and response shapes are in [docs/api.md](../docs/api.md).

## Render web service

| Setting | Value |
| --- | --- |
| Root directory | `server` |
| Build command | `npm install` |
| Start command | `node server.js` |

Set `NODE_ENV=production`, `FIREBASE_DATABASE_URL`, and `FIREBASE_SERVICE_ACCOUNT` (the service-account JSON on one line). Render sets `PORT`. The disk is ephemeral, so the local JSON fallback will not be there after deploy.

A static site on any origin other than the two listed above needs a matching change in the CORS options in `server.js`.
