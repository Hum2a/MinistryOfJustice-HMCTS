# Architecture

HMCTS Task Manager is two processes and one Firebase project.

```mermaid
flowchart LR
  subgraph browser [Browser]
    Landing[Landing page /]
    Board[Task board /tasks]
    AuthCtx[AuthContext]
    TaskSvc[taskService]
    UserSvc[userService]
  end
  subgraph firebase [Firebase]
    Auth[Authentication]
    Users[(Firestore users)]
    Tasks[(Firestore tasks)]
  end
  subgraph api [Express API]
    Guard[verifyIdToken]
    Routes[Task routes]
  end

  Landing --> AuthCtx
  Board --> AuthCtx
  AuthCtx --> Auth
  AuthCtx --> UserSvc
  UserSvc --> Users
  Board --> TaskSvc
  TaskSvc -->|Bearer ID token| Guard
  Guard --> Routes
  Routes --> Tasks
  Routes --> Users
```

## Client

`client/src/App.js` wraps the tree in `AuthProvider` and React Router. Routes live in `client/src/misc/navigation.js`:

| Path | Screen | Who can open it |
| --- | --- | --- |
| `/` | Landing page, with login and register forms | Anyone |
| `/tasks` | Task board | Signed-in users. `ProtectedRoute` sends others to `/` and keeps the attempted path in location state |

Sign-in is entirely in the browser. `authService` calls the Firebase Auth SDK for email/password and Google (popup, with a redirect fallback if the popup is blocked). On success, `userService.createUserProfile` writes `users/{uid}` if that document is missing, or refreshes `lastLogin` if it exists.

The task board loads every task with `GET /api/tasks`, then filters and sorts in the browser. Search matches title, description, and status. Status options are All, Pending, In Progress, and Completed. Sort options are due date (earliest or latest) and status in either direction.

Profiles, the assignee list, and the fallback task-count calculation read Firestore from the client. The Express app does not expose user routes.

`apiService.js` (axios) and `monitoringService.js` (page-load and `fetch` wrapping) are not imported by the pages or by `taskService`.

## API

`server/server.js` is the whole backend: Firebase Admin init, CORS, one auth middleware, task routes, and a generic error handler. There is no `controllers/` or `routes/` split.

Startup:

1. If `FIREBASE_SERVICE_ACCOUNT` is set, parse it as the Admin credential.
2. Otherwise load the local service-account JSON named in `server.js`.
3. Initialise the Admin app. `databaseURL` is `FIREBASE_DATABASE_URL`, or `https://ministryofjustice-c0344.firebaseio.com` when that variable is unset.
4. Listen on `process.env.PORT` or `5000`.

`authenticateUser` requires `Authorization: Bearer <Firebase ID token>` and rejects anything `verifyIdToken` will not accept. The decoded token is `req.user` and is copied onto activity-log entries.

CORS allows `http://localhost:3000` and `https://hmcts.onrender.com`, methods `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, and `OPTIONS`, and headers `Content-Type` and `Authorization`.

## Data

**`tasks/{id}`** (written by the API)

| Field | Notes |
| --- | --- |
| `title` | Required |
| `description` | Defaults to an empty string |
| `status` | `Pending`, `In Progress`, or `Completed`. New tasks default to `Pending` |
| `dueDate` | ISO string built from `YYYY-MM-DD` plus an optional `HH:mm` time. With no time, midnight local is used |
| `hasTime` | Whether the client sent a time |
| `assignedUsers` | Array of Firebase uids |
| `createdBy`, `lastUpdatedBy` | `uid`, `email`, and `name` from the ID token |
| `activityLog` | Array of `{ action, timestamp, user, ...details }` |
| `createdAt`, `updatedAt` | ISO timestamps |

Activity actions written by the API are `created`, `updated`, `status_updated`, and `deleted`. A delete appends a log entry and then deletes the document, so that last entry is not visible afterwards.

**`users/{uid}`** (written by the client, stats also updated by the API)

| Field | Notes |
| --- | --- |
| `uid`, `email`, `name` | From the Firebase user |
| `role` | Stored label. New profiles use `user`. The profile form offers User, Manager, and Admin. The API does not read this field |
| `stats.tasksCreated` | Incremented when that user creates a task |
| `stats.tasksAssigned` | Incremented when that uid is newly assigned |
| `stats.tasksCompleted` | Incremented when an assigned task becomes Completed, decremented when it leaves Completed |
| `stats.lastTaskCompletedAt` | Set when a completion is counted |
| `createdAt`, `lastLogin`, `updatedAt` | ISO timestamps |

The API only updates stats when the user document already exists. Creating a task before the profile document exists skips the stat update.

## What is not in this design

- No server-side user, login, or register routes. The older README listed those. They are not in `server.js`.
- No role checks, rate limiting, CSRF tokens, or security-header middleware on the API.
- No MongoDB, despite `mongoose` being installed.
- `server/src/firebase/firebase.js` initialises the client Firebase SDK with `REACT_APP_*` variables. Nothing imports it.
