# API

Base URL in development: `http://localhost:5000/api`.

The production client uses `https://moj-ifz0.onrender.com/api`. That host was not serving this API when the docs were last checked.

All routes below require a Firebase ID token:

```http
Authorization: Bearer <firebase-id-token>
Content-Type: application/json
```

Missing or invalid tokens get `401` with `{ "error": "No token provided" }` or `{ "error": "Invalid token" }`.

There are no `/api/login`, `/api/register`, `/api/logout`, `/api/verify-token`, or `/api/users` routes. Sign-in and profiles use the Firebase client SDKs. See [architecture.md](architecture.md).

## Tasks

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/tasks` | Every task, newest `createdAt` first |
| `GET` | `/api/tasks/:id` | One task, or `404` |
| `POST` | `/api/tasks` | Create a task |
| `PUT` | `/api/tasks/:id` | Replace the editable fields |
| `PATCH` | `/api/tasks/:id/status` | Change status only |
| `DELETE` | `/api/tasks/:id` | Delete a task |

### Create — `POST /api/tasks`

```json
{
  "title": "Prepare bundle",
  "description": "Index and paginate",
  "status": "Pending",
  "dueDate": "2026-04-17",
  "dueTime": "09:30",
  "assignedUsers": ["uid-1", "uid-2"]
}
```

`title` and `dueDate` are required (`400` if either is missing). `dueDate` is `YYYY-MM-DD`. `dueTime` is optional; when present it must be a time the `Date` parser accepts, typically `HH:mm`. `status` defaults to `Pending`. `assignedUsers` defaults to `[]`.

`201` returns the stored task, including its Firestore `id`.

On success the API increments `stats.tasksCreated` for the caller and `stats.tasksAssigned` for each assigned uid, when those user documents exist.

### Update — `PUT /api/tasks/:id`

Same body as create. `title` and `dueDate` are required. The handler writes an `updated` activity entry describing changed title, description, status, due date, time flag, and assignee adds or removes.

Status changes on this route also adjust `stats.tasksCompleted` for the **new** assignee list. Newly added assignees get `tasksAssigned` incremented, and also `tasksCompleted` if the task is already Completed.

`404` if the id does not exist. `400` if the date or time cannot be parsed.

### Status — `PATCH /api/tasks/:id/status`

```json
{ "status": "In Progress" }
```

`status` must be `Pending`, `In Progress`, or `Completed`. Anything else is `400`. Moving to or from `Completed` updates `stats.tasksCompleted` for the current assignees. The activity action is `status_updated`.

### Delete — `DELETE /api/tasks/:id`

Appends a `deleted` activity entry, then deletes the document. Response: `{ "message": "Task deleted successfully" }`. `404` if it is already gone. Completion stats are not adjusted.

### Read

`GET /api/tasks` returns a JSON array. `GET /api/tasks/:id` returns one object. Both include `activityLog` when the field exists. List order is `createdAt` descending, which needs a Firestore index only if you add more `orderBy` or `where` clauses. A single `orderBy` on `createdAt` uses the automatic single-field index.

Unexpected failures use `500` and `{ "error": "Failed to …" }`. The error middleware answers `{ "error": "Something went wrong!" }`.

## Client calls

`client/src/services/taskService.js` is the only caller of these routes. It attaches the current user's ID token and logs the method, path, and body to the browser console, including task titles and descriptions. That logging is useful locally and noisy in production.
