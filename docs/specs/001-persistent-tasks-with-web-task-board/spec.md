---
spec_id: 001-persistent-tasks-with-web-task-board
title: Persistent tasks with web task board
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks with web task board

## Problem

The Task API keeps tasks in memory, so every restart or redeploy loses them and two running instances each show a different list. The only way to create or see tasks is to call the API directly; the freshly created website shows nothing about tasks. People who want to use taskboard34 as a task board need tasks that stay put and a page where they can see and add them.

## Stories

As a task board user, I want the tasks I create to still be there after the system restarts or is redeployed, so that I can rely on the board as my record of what needs doing.
**Repos:** taskboard34-api, taskboard34-gitops

As a task board user, I want to open the website and see all tasks with their due dates, so that I know what needs doing without calling an API.
**Repos:** taskboard34-web, taskboard34-api

As a task board user, I want to add a task with a title and an optional due date on the website, so that I can record work without a technical tool.
**Repos:** taskboard34-web, taskboard34-api

## Acceptance criteria

- **AC-001.1** Given a task created with `POST /tasks` on the Task API, when every Task API instance of that environment is restarted or replaced by a redeploy, then `GET /tasks` still returns the task with the same `id`, `title` and `due_date`, in the same position of the creation order.
- **AC-001.2** Given the Task API running with 2 instances in one environment, when a task is created through one instance, then a `GET /tasks` answered by either instance contains that task.
- **AC-001.3** Given the Task API cannot reach its database, when a client sends `POST /tasks` or `GET /tasks`, then the response is `503` with a JSON error body, no task is created, and the API's readiness endpoint answers `503` until the database is reachable again; once it is, both endpoints answer as before with no task lost.
- **AC-001.4** Given tasks A (due `2027-01-15`), B (no due date) and C created in that order, when a visitor opens the website's start page, then the page lists the titles A, B, C in that order, shows `2027-01-15` next to A and no date next to B.
- **AC-001.5** Given no tasks exist in the environment, when a visitor opens the website's start page, then the page shows the text "No tasks yet" and the create form.
- **AC-001.6** Given the start page, when a visitor enters the title "Buy milk" and the due date 2027-01-15 in the create form and submits it, then the task appears in the page's list without a manual reload, the form is cleared, and `GET /tasks` on the Task API returns a task with `title` `"Buy milk"` and `due_date` `"2027-01-15"`; submitting with an empty due date creates a task with `due_date` `null`.
- **AC-001.7** Given the create form, when a visitor submits a title that is empty, only whitespace or longer than 200 characters, then the page shows the message "Title must be 1 to 200 characters" at the title field, no task is created, and the entered values stay in the form.
- **AC-001.8** Given the website cannot reach the Task API or the API answers with an error, when a visitor opens the start page, then the page still loads and shows "Tasks could not be loaded. Please try again later." instead of the list; when a visitor submits the create form in that state, then the page shows "The task could not be saved. Please try again." and the entered values stay in the form.

## Non-goals

- Editing, completing, deleting or reordering tasks, in the API or the website.
- Filtering, search, sorting options and pagination of the list.
- Authentication, users and per-user task lists: as decided for the Task API (taskboard34-api spec 001), anyone who can reach the system may see and create tasks, in every environment it is deployed to.
- Carrying over tasks held in memory by the running Task API at the switch to the database.
- Database backup and restore (a possible follow-up via the resource's `backup:` setting).
- Live updates of the page when someone else creates a task (a reload shows them).
- Due times and time zones.

## Assumptions

- **A1** The Task API keeps its existing contract unchanged (`POST /tasks`, `GET /tasks`, fields `id`, `title`, `due_date`, title 1 to 200 trimmed characters, `422` on invalid input); only the "since it started" scope of an empty list becomes "ever created in this environment" (other option: extend the contract, e.g. `created_at`; affects AC-001.1, AC-001.4, AC-001.6).
- **A2** Each environment (dev, staging, prod) has its own database; tasks never cross environments (other option: one shared database; affects AC-001.1, AC-001.2).
- **A3** Tasks in memory at the switch are not migrated; the database starts empty, which loses only data a restart would lose anyway (other option: a one-off export and import; affects AC-001.5).
- **A4** A database outage is answered with `503` and a JSON error body, and the API reports itself not ready meanwhile (other option: `500`, or staying ready; affects AC-001.3).
- **A5** The task board is the website's start page `/`, list and create form on one page (other option: a separate `/tasks` page; affects AC-001.4 to AC-001.8).
- **A6** The website lists tasks in creation order, oldest first, as the API returns them, and shows a due date as `YYYY-MM-DD` (other option: newest first, or a localized date format; affects AC-001.4).
- **A7** The website checks the title rule itself before sending, using the same 1 to 200 characters after trimming as the API, with the messages worded as in AC-001.7 and AC-001.8 (other option: rely on the API's `422` only; affects AC-001.7, AC-001.8).
- **A8** No database backup is configured in this spec (other option: enable backups now, which needs backup storage; affects none).

## Open questions

<!-- Only what may not be decided by default (spec 149): security or access, money, destroying or migrating data, or a request too ambiguous to build. Approval is refused while any is open. Strike answered ones (~~…~~) and fold the answer into the criteria. -->

None.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-03 created
- 2026-12-03 priority P1 proposed: P1: normal bug or feature
- 2026-12-03 approved
- 2026-12-03 building
- 2026-12-03 done
