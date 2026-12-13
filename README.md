# Userbase

A server-rendered CRUD application built with **Express 5** and **EJS**. Manage a simple user directory: list, create, edit, and delete users, with server-side form validation.

Data is held in memory (a singleton storage class that simulates a database), so it resets whenever the server restarts.

## Features

- List all users with avatar initials and IDs
- Create, update, and delete users
- Server-side validation with `express-validator` (letters only, 1–10 characters)
- Validation errors re-rendered inline on the form
- Delete confirmation prompt
- MVC-style structure (routes → controllers → storage)
- Responsive, custom-styled UI

## Tech Stack

| Layer      | Technology                |
| ---------- | ------------------------- |
| Runtime    | Node.js                   |
| Framework  | Express `^5.3.0`          |
| Templating | EJS `^7.0.2`              |
| Validation | express-validator `^7.3.2` |
| Storage    | In-memory (JS object)     |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

```bash
git clone <your-repo-url>
cd expressjs
npm install
```

### Run

```bash
node app.js
```

The app runs at <http://localhost:3000>. To use a different port:

```bash
PORT=8080 node app.js          # macOS / Linux
$env:PORT=8080; node app.js    # Windows PowerShell
```

## Project Structure

```
expressjs/
├── app.js                       # App setup, middleware, server start
├── routes/
│   └── usersRouter.js           # Route definitions
├── controllers/
│   └── usersController.js       # Request handlers and validation rules
├── storages/
│   └── usersStorage.js          # In-memory user store (singleton)
├── views/
│   ├── index.ejs                # User list
│   ├── createUser.ejs           # Create form
│   ├── updateUser.ejs           # Edit form
│   └── partials/
│       └── errors.ejs           # Validation error box
├── public/
│   └── styles.css               # Static styles
└── package.json
```

## Routes

| Method | Path            | Description                     |
| ------ | --------------- | ------------------------------- |
| GET    | `/`             | List all users                  |
| GET    | `/create`       | Show the create user form       |
| POST   | `/create`       | Validate and create a user      |
| GET    | `/:id/update`   | Show the edit form for a user   |
| POST   | `/:id/update`   | Validate and update a user      |
| POST   | `/:id/delete`   | Delete a user                   |

## Validation Rules

| Field       | Rules                                  |
| ----------- | -------------------------------------- |
| `firstName` | Trimmed, letters only, 1–10 characters |
| `lastName`  | Trimmed, letters only, 1–10 characters |

Invalid submissions return a `400` response and re-render the form with error messages.

## How It Works

1. `app.js` configures EJS, static file serving, and URL-encoded body parsing, then mounts the users router at `/`.
2. `usersRouter` maps each route to a controller function.
3. `usersController` validates input, calls `usersStorage`, and either renders a view or redirects to `/`.
4. `usersStorage` keeps users in an object keyed by an auto-incrementing ID.

## Limitations

- **No persistence:** all data is lost on restart. Swap `usersStorage.js` for a real database (PostgreSQL, MongoDB, etc.) to persist data.
- The edit route does not handle a non-existent user ID gracefully.
- No authentication, CSRF protection, or automated tests.

## Possible Improvements

- Add a database layer (e.g. PostgreSQL with `pg` or Prisma)
- Handle 404 and error pages
- Add search and extra user fields (email, age, bio)
- Add CSRF protection and automated tests
- Add an `npm start` script and a `.gitignore` excluding `node_modules`

## License

ISC
