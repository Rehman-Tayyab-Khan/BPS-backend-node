# BPS Backend (Node.js)

Express service used by the BPS application for authentication/user-management endpoints and PDF generation. It uses MySQL through Sequelize and launches a headless Playwright Chromium browser for document rendering.

## Stack

- Node.js with ES modules
- Express 5
- MySQL and Sequelize
- Playwright
- EJS templates

## Requirements

- Node.js and npm
- MySQL, with the BPS database schema available (the Laravel backend contains the migrations)
- Playwright's Chromium browser installed for PDF generation
- The Laravel API running locally for invoice/NF2 document data and persistence

## Getting started

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Create a local `.env` file and configure the variables below. Set a strong, private `JWT_SECRET`.

3. Ensure MySQL is running and the configured database exists. The default database name is `bps_db`.

4. Install Playwright's Chromium browser if it is not already available:

   ```bash
   npx playwright install chromium
   ```

5. Start the service:

   ```bash
   npm start
   ```

   The service listens on port `3000` by default.

## Environment variables

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | HTTP port | `3000` |
| `ORIGIN` | Allowed browser origin for CORS | `http://localhost:4200` |
| `CONFIG_HOST` | MySQL host | `localhost` |
| `CONFIG_PORT` | MySQL port | `3306` |
| `CONFIG_DATABASE` | MySQL database | `bps_db` |
| `CONFIG_USER` | MySQL user | `root` |
| `CONFIG_PASSWORD` | MySQL password | empty |
| `JWT_SECRET` | Secret used to sign and verify JWTs | Required |
| `LARAVEL_URL` | Laravel base URL used when saving generated invoice documents | Not set |

The NF2 data service currently requests the Laravel API at `http://localhost:8000`; run Laravel there when using that workflow.

## Main endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Authenticate a user |
| `GET` | `/api/auth/me` | Get the authenticated user |
| `GET` | `/api/users` | List users (Admin) |
| `POST` | `/api/users` | Create a user (Admin) |
| `PUT` | `/api/users/:id` | Update a user (Admin) |
| `DELETE` | `/api/users/:id` | Delete a user (Admin) |
| `POST` | `/pdf/document` | Generate an invoice PDF |
| `POST` | `/pdf/document/nf2` | Generate an NF2 PDF |

## Development

`npm start` runs `nodemon server.js`. A test script is not configured in `package.json` yet.

Do not commit `.env` or production credentials. Review CORS origins, cookie settings, and service URLs for your deployment environment before exposing the service publicly.
