# ExpenseTracker

![CI](https://github.com/hemanth0banka/ExpenseTracker/actions/workflows/ci.yml/badge.svg)

A web-based expense management application with account authentication, expense operations, progress and ranking views, AI-assisted queries, and a premium feature area.

## Overview

The Express application serves browser pages and exposes routes for account access, expense management, AI queries, ranking, progress, premium functionality, and data downloads. Authenticated middleware is applied before the protected feature routes.

## Technology Stack

- Node.js and Express 5
- MySQL with Sequelize
- JSON Web Tokens and bcrypt
- Google GenAI SDK
- Cashfree payment SDK dependency
- Nodemailer and Brevo SDK dependencies
- Helmet, compression, CORS, and Morgan middleware

## Repository Structure

- `route/` — application route modules
- `control/` — request handlers
- `model/` — Sequelize models
- `middlewares/` — token validation and error handling
- `service/` and `util/` — supporting services and database setup
- `public/` and `views/` — frontend pages and assets
- `app.js` — Express application entry point

## Features visible in the application

- Account registration, login, and password recovery routes
- Expense operations
- AI-assisted query route
- Ranking and progress views
- Premium feature route
- Data download route

## Local Setup

1. Install Node.js and MySQL.
2. Clone this repository.
3. Install dependencies using `npm install`.
4. Configure the database and any external-service credentials required by the enabled features.

> **TODO: confirm** exact environment-variable names, database creation/migration steps, and the required credentials for AI, payment, and email integrations. The repository does not currently include a complete environment-variable template. Never commit credentials.

5. Start the application using `npm run start-dev` for the configured nodemon development script.

The server synchronizes Sequelize models before listening on its configured application port.

## Route Groups

| Route | Purpose |
|---|---|
| `/login`, `/signup`, `/forgot` | Account access and recovery |
| `/expenses` | Expense operations (authenticated) |
| `/pro` | Premium feature area (authenticated) |
| `/ask` | AI-assisted query route (authenticated) |
| `/rank` | Ranking view (authenticated) |
| `/progress` | Progress view (authenticated) |
| `/download` | Data download route (authenticated) |

## Notes

- The repository currently contains an `access.log` file. Review it for sensitive request data before keeping it in a public repository; this documentation change does not alter or expose its contents.
- No automated test suite is configured in the package scripts.
- **TODO: confirm** the exact expense schema, AI request/response format, premium/payment workflow, and download format.

## Author

Hemanth Kumar Banka — [GitHub](https://github.com/hemanth0banka)
