---
plan_id: 001-persistent-tasks-with-web-task-board
spec: 001-persistent-tasks-with-web-task-board
feature: Tasks stored in a per-environment Postgres database and a web task board at / to list and add them
gitops_app: ika100-demo/taskboard34-gitops
status: draft
repos:
  - id: taskboard34-gitops
    shape: gitops-app
    summary: Postgres database for the Task API and two API instances in dev
    acs: [AC-001.1, AC-001.2]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard34-api}
      - {replicas: 2, component: taskboard34-api, instance: dev}
    depends_on: []
    done: false
  - id: taskboard34-api
    shape: service-python
    summary: Persist tasks in Postgres and report database outages
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.7]
    criteria:
      - "Given tasks A (due `2027-01-15`), B (no due date) and C created with `POST /tasks` against the database named by `DATABASE_URL`, when the service process is stopped and a new one is started on the same database, then `GET /tasks` returns `200` with A, B, C in that order, each with the `id`, `title` and `due_date` returned at creation (system AC-001.1)"
      - "Given a database in which no task was ever created, when a client sends `GET /tasks`, then the response is `200` with an empty JSON array `[]`, also after the service restarts (system AC-001.1) (replaces AC-001.4)"
      - "Given two service instances using the same database, when a task is created with `POST /tasks` on the first, then `GET /tasks` on the second returns that task with the same `id`, `title` and `due_date` (system AC-001.2)"
      - "Given the database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response arrives within 6 seconds with status `503` and the JSON body `{\"errors\": [{\"field\": null, \"rule\": \"database-unavailable\", \"message\": \"Tasks are unavailable. Please try again later.\"}]}`, and once the database is reachable again the attempted task is not in `GET /tasks` (system AC-001.3)"
      - "Given the database is unreachable, when `GET /ready` is called, then it answers `503` while `GET /health` answers `200`; when the database is reachable again, then `GET /ready` answers `200` and `POST /tasks` and `GET /tasks` answer `201` and `200` with every task created before the outage still listed (system AC-001.3)"
      - "Given a `POST /tasks` whose `title` is missing, not a string, empty, only whitespace or longer than 200 characters after trimming, when the service handles it, then the response is `422` with the body `{\"errors\": [{\"field\": \"title\", \"rule\": \"<rule id of the contract>\", \"message\": \"Title must be 1 to 200 characters\"}]}` and no task is stored (system AC-001.7)"
      - "Given a `POST /tasks` whose `due_date` is present but not a `YYYY-MM-DD` calendar date, or whose body is not a JSON object, when the service handles it, then the response is `422` with an `errors` list whose entry has `field` `due_date` (rule `due-date-format`) or `body` (rule `body-json`) and a non-empty `message`, and no task is stored (system AC-001.7)"
    arguments: |
      The service creates its table at startup if missing (idempotent, safe with two instances starting at once); a
      sequence column keeps creation order. Connection from `DATABASE_URL` (injected by the gitops `uses: postgres`).
      Local tests run against a real Postgres (testcontainers or a devbox service), not a mock, for the restart and
      two-instance criteria. The 422 body moves from FastAPI's default `detail` list to the contract's `errors` list.
    depends_on: []
    done: false
  - id: taskboard34-web
    shape: web-nextjs
    summary: Task board start page listing tasks and creating them
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given `GET /tasks` on the Task API returns A (`due_date` `2027-01-15`), B (`due_date` null) and C in that order, when a visitor opens `/`, then the page lists the titles A, B, C in that order, shows `2027-01-15` next to A and no date next to B or C (system AC-001.4)"
      - "Given `GET /tasks` returns `[]`, when a visitor opens `/`, then the page shows the text \"No tasks yet\" and the create form with a title field and a due date field (system AC-001.5)"
      - "Given the start page, when a visitor enters the title \"Buy milk\" and the due date 2027-01-15 and submits, then `POST /tasks` is sent with `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}`, and after the `201` the new task appears at the end of the list without a page reload and both fields are empty (system AC-001.6)"
      - "Given the start page, when a visitor submits a title with the due date field left empty, then `POST /tasks` is sent with `due_date` `null` and the returned task is listed with no date (system AC-001.6)"
      - "Given the create form, when a visitor submits a title that is empty, only whitespace or longer than 200 characters after trimming, then the page shows \"Title must be 1 to 200 characters\" at the title field, sends no `POST /tasks`, and both fields keep their values (system AC-001.7)"
      - "Given `POST /tasks` answers `422` with an `errors` entry whose `field` is `title` or `due_date`, when the visitor submitted the form, then the page shows that entry's `message` at that field and both fields keep their values (system AC-001.7)"
      - "Given `GET /tasks` is unreachable, takes longer than 5 seconds, or answers any status other than `200`, when a visitor opens `/`, then the page loads with status `200` and shows \"Tasks could not be loaded. Please try again later.\" in place of the list, and the create form (system AC-001.8)"
      - "Given `POST /tasks` is unreachable, takes longer than 5 seconds, or answers a status other than `201` that is not a `422` with a `title` or `due_date` entry, when the visitor submits the form, then the page shows \"The task could not be saved. Please try again.\" and both fields keep their values (system AC-001.8)"
    arguments: |
      `API_URL` (already wired, http://taskboard34-api) is cluster-internal: the page reads the list on the server, and
      the form submits through a Next.js server action or route handler that calls the Task API; the browser never
      calls the API directly. Due dates are shown exactly as the API returns them (`YYYY-MM-DD`).
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard34-api
    overlay: dev
    apply_after: taskboard34-api
    note: the database and DATABASE_URL exist from the gitops entry; the new image starts using them on its own merge
  - service: taskboard34-web
    overlay: dev
    apply_after: merge_of_all
    note: the board needs the persistent API live in dev to show and keep tasks
---

## taskboard34-gitops — Postgres database for the Task API and two API instances in dev

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2 · **Depends on:** []

The system declares no resource yet. AC-001.1 and AC-001.2 need state that outlives a pod and is shared by all API
instances of an environment, so the entry adds a `postgres` database resource (one per environment, assumption A2), wires
it to `taskboard34-api` (`DATABASE_URL` and `PG*` variables from its connection Secret) and runs the API with 2 replicas
in dev, the only environment with instances, so AC-001.2 is observable in the deployed system. No backup (A8). The entry
lands before the components merge; the current in-memory API ignores the new variables until its new image is pinned.

## taskboard34-api — Persist tasks in Postgres and report database outages

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.7 · **Depends on:** []

The API replaces its in-memory store with the database: creation order and fields survive restarts and are shared by
both instances (AC-001.1, AC-001.2). It owns the outage behaviour: `503` on the task endpoints and an unready `/ready`
while the database is unreachable (AC-001.3). It is the provider of the title rule and the error body the board shows at
the field (AC-001.7). Its existing spec criterion AC-001.4 ("no tasks created since it started") is replaced by "no task
ever created in this environment" (A1); the request and task fields stay as they are.

## taskboard34-web — Task board start page listing tasks and creating them

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The fresh Next.js site gets the board at `/` (A5): list in API order (A6), empty state, create form with its own title
check (A7), and the load and save failure messages. It consumes the contract below and needs no API build first: its
tests run against the contract, so both repos build in parallel.

Decomposition: three repos, one level. The API and the board share only the HTTP contract below, so neither depends on
the other's build; the database is data in this repo's entry, applied before both merge.

## Contract

Provider: `taskboard34-api`. Consumer: `taskboard34-web` (server side, base URL from `API_URL`). JSON over HTTP, UTF-8,
no authentication (spec non-goal).

**Task object**

| Field | Type | Notes |
|---|---|---|
| `id` | string | opaque, server-assigned, non-empty, unique within the environment |
| `title` | string | 1 to 200 characters, stored and returned trimmed |
| `due_date` | string or null | calendar date `YYYY-MM-DD`, or `null` |

**`GET /tasks`**

- `200`: JSON array of task objects, every task ever created in the environment, creation order, oldest first,
  unpaginated. `[]` when none exist.
- `503`: the database is unreachable; error body below.

**`POST /tasks`**

- Request: `{"title": string, "due_date": string | null}`; `due_date` may be omitted (same as `null`); unknown fields
  are ignored.
- `201`: the created task object.
- `422`: invalid input; error body below; no task stored.
- `503`: the database is unreachable; error body below; no task stored.

**Probes:** `GET /health` answers `200` while the process runs. `GET /ready` answers `200` when the database answers a
trivial query, otherwise `503`.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard34-api
    consumers: [taskboard34-web]
  - id: title-min-length
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard34-api
    consumers: [taskboard34-web]
  - id: title-max-length
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard34-api
    consumers: [taskboard34-web]
```

- Title lengths count characters after trimming surrounding whitespace; a title of only whitespace violates
  `title-min-length`. The board applies the same check before sending (A7) and shows "Title must be 1 to 200
  characters" at the title field; the API sends that same text as `message` for all three title rules.
- `due_date`, when present and not null, is a calendar date `YYYY-MM-DD` (rule id `due-date-format`; `2027-02-30` is
  invalid). The board's date input produces this form or an empty value, which it sends as `null`.

### Errors

```yaml
errors:
  status: 422
  body:
    list: errors
    field: field
    rule: rule
    message: message
  unlisted:
    message: "The task could not be saved. Please try again."
```

Every error response of the API (`422` and `503`) has the body `{"errors": [{"field": ..., "rule": ..., "message": ...}]}`.

| Status | `field` | `rule` | `message` |
|---|---|---|---|
| 422 | `title` | `title-required`, `title-min-length`, `title-max-length` | `Title must be 1 to 200 characters` |
| 422 | `due_date` | `due-date-format` | `Due date must be a date in the form YYYY-MM-DD` |
| 422 | `body` | `body-json` | `Request body must be a JSON object` |
| 503 | `null` | `database-unavailable` | `Tasks are unavailable. Please try again later.` |

The board shows the `message` of each `422` entry whose `field` is `title` or `due_date` at that form field. Anything
else on `POST /tasks` (a `422` without such an entry, `503`, any other status, a body that does not parse, no answer, a
timeout) is unlisted: the board shows "The task could not be saved. Please try again." above the form and keeps the
entered values. On `GET /tasks`, anything but `200` with a JSON array, including no answer and a timeout, shows "Tasks
could not be loaded. Please try again later." where the list would be; the page itself still renders with `200`.

### Timeouts

- Board to API, `GET /tasks`: 5 seconds, no retry (the visitor reloads). Down or slow: the load-failure message above.
- Board to API, `POST /tasks`: 5 seconds, no retry (a retry could create a duplicate). Down or slow: the save-failure
  message, values kept.
- API to database: connect timeout 3 seconds, statement timeout 3 seconds, so a task endpoint answers `503` within 6
  seconds when the database is down or hangs. `/ready` checks with a 2 second timeout. The API reconnects by itself once
  the database is back; no restart is needed.
- While every API pod is unready, the Kubernetes Service has no endpoint and the board gets a connection error, which it
  treats as "down" above.

## gitops-app PR

The entry PR (this repo, before the components merge) adds the `postgres` database resource, `uses: postgres` on
`taskboard34-api` and `replicas: 2` for its dev instance, via `cplat resource` / `cplat component set`, then
`devbox run render`. After Argo reconciles dev: the CloudNativePG cluster `taskboard34-postgres` is healthy and its
`-app` Secret exists; both API pods are ready and carry `DATABASE_URL`.

Pins, dev only (staging and prod run no instance of either component yet):

1. `taskboard34-api` in dev after its own PR merges. Verify: `POST /tasks` through `taskboard34-api.taskboard34-dev.localhost`,
   delete both API pods, `GET /tasks` still lists the task; repeated `GET /tasks` (served by either pod) always contain it.
2. `taskboard34-web` in dev after all merge. Verify: `taskboard34-web.taskboard34-dev.localhost/` lists the task created
   above, a new task added through the form appears without reload and is still there after a reload.
