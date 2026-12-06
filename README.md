# KalgoTodos

A simple, open-source task manager. Users pick a username, then manage their own
tasks: add, complete, and delete.

## Features

- Username-only sign-in — no password or account creation
- Two-column board: **New Todos** and **Done**
- Add tasks through a modal with a description
- Mark a task as done (one-way) or delete it
- Completed count, timestamps, empty states, and loading placeholders
- Toast feedback, light/dark theme, and subtle animations

## How it works

- `/auth` asks for a username and stores it in the browser
- `/tasks` is private; visiting it without a username redirects to `/auth`
- Tasks are scoped to the username, so each user sees only their own list
- The avatar menu offers Home and Log out (clears the username)

## Routes

| Route   | Purpose                          |
| ------- | -------------------------------- |
| `/`     | Landing page                     |
| `/auth` | Enter a username                 |
| `/tasks`| Personal task board (protected)  |

## Layout

- `backend/` — task API: list open/done tasks, create, complete, delete
- `client/` — web app: landing, sign-in, and task board
