# Contributing to HMCTS Task Manager

Thanks for helping with this project. It is maintained by Humza Butt ([Hum2a](https://github.com/Hum2a)).

## Contents

- [Code of Conduct](#code-of-conduct)
- [Getting started](#getting-started)
- [Branches and commits](#branches-and-commits)
- [Pull requests](#pull-requests)
- [Coding style](#coding-style)
- [Tests](#tests)
- [Documentation](#documentation)
- [Issues](#issues)
- [Security](#security)

## Code of Conduct

This project uses the [Contributor Covenant](CODE_OF_CONDUCT.md). Report behaviour that breaks it to Humza Butt via GitHub: [Hum2a](https://github.com/Hum2a).

## Getting started

1. Fork [Hum2a/MinistryOfJustice-HMCTS](https://github.com/Hum2a/MinistryOfJustice-HMCTS).
2. Clone your fork and follow [docs/development.md](docs/development.md).
3. Branch from `master`.

You need your own Firebase project. Do not ask for, and do not commit, the maintainer's service account or `.env` files.

## Branches and commits

`master` is the default branch and the branch pull requests target. There is no long-lived `develop` branch.

Use a short branch name such as `fix/due-date-parse` or `feat/task-search`.

Commit messages in this repository are plain sentences. New commits should stay in that style, with a type prefix when it makes the history easier to scan:

```text
feat: add a due-date warning on the task card
fix: reject an empty task title before calling the API
docs: correct the API start command
```

## Pull requests

1. Rebase or merge `master` into your branch.
2. Say what changed and how you checked it. The pull request template prompts for this.
3. Link a related issue when there is one (`Fixes #12`).
4. Open the pull request against `master`.

Humza Butt ([@Hum2a](https://github.com/Hum2a)) is the code owner for the whole tree (`.github/CODEOWNERS`).

## Coding style

- JavaScript uses the style already in the file you are editing. Components are function components. React component files use PascalCase. Other modules use camelCase.
- Styles are plain CSS files, not CSS modules.
- Do not add a new way to call the API. Task HTTP calls belong in `client/src/services/taskService.js`.
- Keep secrets, tokens, and service-account JSON out of source, fixtures, and logs you commit.

Create React App's ESLint config runs during `npm start`. There is no `npm run lint`, `npm run lint:fix`, or `npm run format` script, and Prettier is not set up. Please do not document those commands as if they exist.

## Tests

| Package | Command | What is there now |
| --- | --- | --- |
| `client/` | `npm test` | Jest through `react-scripts`. No test files are checked in |
| `server/` | `npm test` | Jest. No test files are checked in |

A behaviour change should include a test when you can run one. Do not claim a coverage percentage this repo does not measure. If you cannot run the app because you have no Firebase project, say so in the pull request.

## Documentation

Update the root [README](README.md) and the relevant guide under [docs/](docs/README.md) when you change setup, routes, environment variables, or behaviour a user can see. The API reference is [docs/api.md](docs/api.md).

## Issues

Look through open issues first. Use the bug or feature template, and leave out screenshots that show real case data or credentials.

## Security

Do not file a public issue for a vulnerability. Follow [SECURITY.md](SECURITY.md).
