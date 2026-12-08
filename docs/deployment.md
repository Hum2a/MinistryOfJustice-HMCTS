# Deployment

The intended layout is two [Render](https://render.com) services from this repository, plus the Firebase project used in development.

| Service | Render type | Root directory | Result |
| --- | --- | --- | --- |
| Client | Static site | `client` | The Create React App build |
| API | Web service | `server` | `node server.js` |

As of December 2026, `https://hmcts.onrender.com` and `https://moj-ifz0.onrender.com` both return `Not Found`. The names are still what the source expects. Treat them as configuration, not as a live demo, until a deploy is actually serving them.

Render's filesystem is ephemeral. Do not rely on a service-account file surviving a restart. Put secrets in environment variables.

## API web service

1. New **Web Service**, connected to `Hum2a/MinistryOfJustice-HMCTS`.
2. Root directory: `server`.
3. Runtime: Node.
4. Build command: `npm install`.
5. Start command: `node server.js`.

   `npm start` runs `node src/server.js`, and that file is not the server. Do not use the package script as the start command until it points at `server.js`.

6. Environment:

   | Variable | Value |
   | --- | --- |
   | `NODE_ENV` | `production` |
   | `FIREBASE_DATABASE_URL` | Your Realtime Database URL if you have one. The code still sets this on the Admin app when talking to Firestore. Example shape: `https://your-project-id.firebaseio.com` |
   | `FIREBASE_SERVICE_ACCOUNT` | The service-account JSON on a single line |

   Render sets `PORT`. `server.js` reads it.

`FIREBASE_SERVICE_ACCOUNT` must be valid JSON. A trailing comma or a pretty-printed value with raw newlines will make `JSON.parse` fail and the process will exit. Compact it first, for example `jq -c . < service-account.json`, and paste the one line into the Render environment. Do not commit that output.

`CLIENT_URL` in `server/.env.example` is unused. Browsers the API accepts are fixed in `server.js`:

- `http://localhost:3000`
- `https://hmcts.onrender.com`

A static site on any other host will be blocked by CORS until that array is updated and the service is redeployed.

There is no health route. A successful boot logs `Server is running on port <PORT>`.

## Client static site

1. New **Static Site**, same repository.
2. Root directory: `client`.
3. Build command: `npm install && npm run build`.
4. Publish directory: `build`.
5. Environment, all available at **build** time (Create React App inlines them):

   | Variable | Value |
   | --- | --- |
   | `REACT_APP_FIREBASE_API_KEY` | Web API key |
   | `REACT_APP_FIREBASE_AUTH_DOMAIN` | `<project>.firebaseapp.com` |
   | `REACT_APP_FIREBASE_PROJECT_ID` | Project id |
   | `REACT_APP_FIREBASE_STORAGE_BUCKET` | Default bucket |
   | `REACT_APP_FIREBASE_MESSAGING_SENDER_ID` | Sender id |
   | `REACT_APP_FIREBASE_APP_ID` | Web app id |
   | `REACT_APP_FIREBASE_MEASUREMENT_ID` | Analytics id, if you use Analytics |

`npm run build` sets `NODE_ENV=production`, so the task board calls `https://moj-ifz0.onrender.com/api`. That string is in `client/src/services/taskService.js`. Point it at the API you actually deployed, then rebuild. `REACT_APP_API_URL` does not change this. Only the unused `apiService` reads that variable.

Add the static site origin to Firebase **Authentication → Settings → Authorized domains**, including `localhost` for development.

Google sign-in uses a popup. The domain has to be authorized or the popup fails closed.

## After the first deploy

1. Confirm the API process stays up after Firebase init. A bad `FIREBASE_SERVICE_ACCOUNT` exits immediately.
2. Open the static site, register, and create a task.
3. In Firestore, confirm a `users` document and a `tasks` document.
4. If the browser reports a CORS error, the site's origin is not in the allow-list in `server.js`.

## Local production-style check

You can still run both halves on your machine. The client production bundle will ignore localhost and call the hardcoded API host, so the useful local check is the development pair in [development.md](development.md): `node server.js` and `npm start`.
