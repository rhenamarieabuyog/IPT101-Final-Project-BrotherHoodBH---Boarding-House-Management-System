# IPT101-Final-Project-BrotherHoodBH---Boarding-House-Management-System

# BrotherHood BH: Boarding House Management System

BrotherHood BH is a web system for managing the rooms, tenants, rent payments, and room applications of one boarding house. The administrator (landlady) runs the boarding house with it. Tenants use it to check their room and submit their rent payment details.

**Course:** Integrative Programming and Technologies 1, Web Services Application
<br>**Category:** Hospitality
<br>**School:** College of Science, University of Eastern Philippines
<br>**Section:** BSIT – 3G
<br>**Instructor:** Ralph Micheal Parane Edralin

**Built with:** HTML, CSS, JavaScript, Node.js, Express 4, and MySQL or MariaDB (works with XAMPP)

## Group members

| Name | Contribution |
| --- | --- |
| Rhena Marie E. Abuyog | Developed the frontend, backend, and database, and prepared the project paper |
| Justine Diasy Batiles | Helped prepare the project paper |
| Jhunlie Brin | Helped with the database and the project paper |
| Sofia Yzabelle Espiritu | Helped prepare the project paper |

**Assistance used:** the code was developed with help from Claude, an AI assistant by Anthropic.

## Main features

| User | What they can do |
| --- | --- |
| Administrator | Manage rooms, tenants, payments, applications, accounts, and settings, and print a report for the current month |
| Tenant | View their room, roommates, and payments, submit a GCash reference number, and update their contact details |
| Applicant | Apply for a room without an account. Approval creates the tenant record and login together |

The system does not send or receive money. Tenants pay in the GCash app, and the landlady checks each reference number in her own GCash account.

## Install and run

You need [Node.js](https://nodejs.org) 18 or newer, and [XAMPP](https://www.apachefriends.org) (or any MySQL 5.7+ / MariaDB 10.4+).

1. Open the XAMPP Control Panel and press **Start** beside **MySQL**.
2. Open a terminal inside this folder and run:

   ```bash
   npm install
   node server.js
   ```

3. Open <http://localhost:3000> in your browser.

The first start creates the `.env` file, the `brotherhood_bh` database, its tables, and the starting records. You do not need to import an SQL file. Later starts keep your records. Press `Ctrl + C` to stop.

**Shortcut for Windows:** start MySQL, then double-click `START.bat`. It installs any missing packages, starts the system, and opens the browser.

**If your MySQL has a password:** start once so that `.env` is created. The system will say that MySQL refused the login. Set `DB_PASSWORD` in `.env`, then start again.

### Starting accounts

| Role | Username | Password |
| --- | --- | --- |
| Administrator | `admin` | `admin123` |
| Tenant | `tenant` | `tenant123` |

Change both passwords in **Settings > My login** before you enter real information.

## Commands

| Command | What it does |
| --- | --- |
| `node server.js` | Runs the system, and creates the database if it is missing |
| `npm start` | Same, and also installs missing packages |
| `npm run dev` | Runs the system and restarts it when the code changes |
| `npm run setup` | Creates the database without starting the server |
| `npm run db:reset` | **Deletes all records** and brings back the starting records |
| `npm test` | Runs the automated tests in a separate database, `brotherhood_bh_test` |

## Settings in `.env`

Restart the system after changing these.

| Setting | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Web server port |
| `NODE_ENV` | `development` | Use `production` only when online with HTTPS |
| `DB_HOST`, `DB_PORT` | `127.0.0.1`, `3306` | Database address |
| `DB_USER`, `DB_PASSWORD` | `root`, empty | Database login |
| `DB_NAME` | `brotherhood_bh` | Database name |
| `JWT_SECRET` | Random, made on first start | Signs the login sessions |
| `SESSION_HOURS` | `8` | How long a login stays valid |
| `SEED_ADMIN_PASSWORD`, `SEED_TENANT_PASSWORD` | `admin123`, `tenant123` | Starting passwords, used only when the database is first created |
| `ALLOWED_ORIGINS` | Empty | Other websites that may call the API |
| `APP_TIMEZONE` | `Asia/Manila` | Sets today's date and the billing month |
| `TRUST_PROXY` | `0` | Set to `1` only behind one reverse proxy |

Never upload or share `.env`. It holds the private signing key and the database password.

## Database

The system uses six tables. The full definition is in `data/schema.sql`, and you can view the tables in phpMyAdmin.

| Table | Holds | Linked to |
| --- | --- | --- |
| `users` | Login accounts, password hashes, roles | `tenants` |
| `tenants` | Tenant profiles, rent, move-in and move-out | `rooms` |
| `rooms` | Room number, capacity, rate, condition | None |
| `payments` | Monthly rent, reference number, receipt image | `tenants`, `rooms`, `users` (who checked it) |
| `applications` | Requests from people who want a room | `tenants`, once approved |
| `settings` | House name, rent rates, due day, GCash details | None |

## API endpoints

The API has 45 endpoints. All of them use JSON, except the two that return an image. Errors always look like this: `{ "error": "Room not found." }`

**Who can use it:** P = public, B = both roles, T = tenant, A = administrator.

These codes can happen on many routes, so the tables do not repeat them: `400` JSON that cannot be read, `401` not signed in, `403` wrong role or another website, `413` data too large, `415` not JSON, `429` too many requests, `500` server error, `503` database not available.

**Field groups**

- *person*: `name, email, phone, address, emergencyName, emergencyPhone, moveIn`
- *room*: `id, number, type, capacity, rate, status, notes`
- *tenant*: `id`, the person fields, `roomId, rent, status, moveOut, moveOutReason, inspection`
- *payment*: `id, tenantId, roomId, month, amount, dueDate, status, reference, hasProof, submittedAt, verifiedAt`
- *application*: `id`, the person fields, `username, preference, message, status, submittedAt`
- *user*: `id, name, username, email, role, status, tenantId, mustChangePassword`
- *settings*: `houseName, rate4, rate6, paymentDeadline, gcashName, gcashNumber, hasQr, version`

### General and sign-in

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/health` | P | Checks the server and database | None | `{status, database}` | 200 |
| GET | `/api/public` | P | House name and rent rates | None | `{houseName, rate4, rate6}` | 200 |
| POST | `/api/auth/login` | P | Signs in | `{identity, password}` | `{user}` and a session cookie | 200, 400, 401, 403 |
| GET | `/api/auth/me` | B | The signed-in account | None | `{user}` | 200 |
| POST | `/api/auth/logout` | B | Signs out | `{}` | `{message}` | 200 |
| POST | `/api/auth/logout-all` | B | Signs out on all devices | `{}` | `{message}` | 200 |
| PUT | `/api/auth/credentials` | B | Changes own username or password | `{current, username, next}` | `{user}` | 200, 409, 422 |
| GET | `/api/state` | B | All records the user may see | None | Lists of records | 200 |
| PUT | `/api/profile` | T | Changes own contact details | `{phone, address, emergencyName, emergencyPhone}` | `{message}` | 200, 404, 422 |

### Rooms

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/rooms` | A | Lists rooms | None | Array of rooms | 200, 400 |
| GET | `/api/rooms/:id` | A | Gets one room | None | room | 200, 404 |
| POST | `/api/rooms` | A | Adds a room | `{number, capacity, notes}` | room | 201, 409, 422 |
| PUT | `/api/rooms/:id` | A | Replaces room details | `{number, capacity, notes, status}` | room | 200, 404, 409, 422 |
| DELETE | `/api/rooms/:id` | A | Deletes an empty room | None | No content | 204, 404, 409 |

### Tenants

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/tenants` | A | Lists tenants | None | Array of tenants | 200, 400 |
| GET | `/api/tenants/:id` | A | Gets one tenant | None | tenant | 200, 404 |
| POST | `/api/tenants` | A | Adds a tenant and login | person fields, `roomId, username, password` | tenant | 201, 404, 409, 422 |
| PUT | `/api/tenants/:id` | A | Replaces tenant details | person fields | tenant | 200, 404, 409, 422 |
| POST | `/api/tenants/:id/transfer` | A | Moves to another room | `{roomId}` | tenant | 200, 404, 409, 422 |
| POST | `/api/tenants/:id/move-out` | A | Moves the tenant out | `{moveOut, reason, inspection}` | tenant, `roomNeedsInspection` | 200, 404, 409, 422 |
| DELETE | `/api/tenants/:id` | A | Deletes a former tenant | None | No content | 204, 404, 409 |

### Payments

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/payments` | B | Lists payments. A tenant gets only their own | None | Array of payments | 200, 400 |
| GET | `/api/payments/:id` | B | Gets one payment | None | payment | 200, 404 |
| GET | `/api/payments/:id/proof` | B | Receipt image | None | Image | 200, 404 |
| POST | `/api/payments` | B | Tenant submits, or administrator records | `{month, amount, reference, proof}`, and `tenantId` for the administrator | payment | 201, 404, 409, 422 |
| PUT | `/api/payments/:id` | A | Approves or rejects | `{status}`: Paid or Rejected | payment | 200, 404, 409, 422 |
| DELETE | `/api/payments/:id` | A | Deletes a payment | None | No content | 204, 404 |

### Applications

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| POST | `/api/applications` | P | Applies for a room | person fields, `username, password, preference, message` | `{message}` | 201, 409, 422 |
| GET | `/api/applications` | A | Lists applications | None | Array of applications | 200, 400 |
| GET | `/api/applications/:id` | A | Gets one application | None | application | 200, 404 |
| POST | `/api/applications/:id/approve` | A | Creates the tenant and login | `{roomId, username}` | `{tenantId}` | 200, 404, 409, 422 |
| POST | `/api/applications/:id/reject` | A | Rejects the application | `{}` | application | 200, 404, 409 |
| DELETE | `/api/applications/:id` | A | Deletes a decided application | None | No content | 204, 404, 409 |

### Users

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/users` | A | Lists accounts | None | Array of users | 200, 400 |
| GET | `/api/users/:id` | A | Gets one account | None | user | 200, 404 |
| POST | `/api/users` | A | Adds an administrator | `{name, email, username, password}` | user | 201, 409, 422 |
| PUT | `/api/users/:id` | A | Activates or deactivates | `{status}`: Active or Inactive | user | 200, 404, 409, 422 |
| POST | `/api/users/:id/reset-password` | A | Sets a temporary password | `{password}` | `{message}` | 200, 404, 409, 422 |
| DELETE | `/api/users/:id` | A | Deletes an administrator | None | No content | 204, 404, 409 |

### Settings

| Method | URL | Who | What it does | Request body | Response | Status codes |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `/api/settings` | B | Gets the settings | None | settings | 200 |
| GET | `/api/settings/qr` | B | GCash QR image | None | Image | 200, 404 |
| PUT | `/api/settings/house` | A | Changes the house name | `{houseName}` | settings | 200, 422 |
| PUT | `/api/settings/rent` | A | Changes rent and due day | `{rate4, rate6, paymentDeadline}` | settings | 200, 422 |
| PUT | `/api/settings/gcash` | A | Changes GCash details | `{gcashName, gcashNumber, gcashQr}` | settings | 200, 422 |
| DELETE | `/api/settings/qr` | A | Removes the QR image | None | No content | 204 |

### Using the API

**Paging:** the five lists (rooms, tenants, payments, applications, users) accept `?page=1&limit=10`, with a limit of up to 100. The response is then `{ page, limit, total, data }`. A page or limit that is not valid returns `400`.

**Testing in Postman:** send `POST /api/auth/login` first, with `{ "identity": "admin", "password": "admin123" }`. The identity can be a username or an email. Postman keeps the session cookie and uses it for the next requests.

## Security

| Protection | How it works | File |
| --- | --- | --- |
| Password hashing | bcrypt, 12 rounds. The original password is never saved | `utils/housing.js` |
| Sessions | Signed JWT in an HttpOnly, SameSite cookie that page scripts cannot read. Ends after 8 hours | `middleware/auth.js` |
| Role-based access | The server checks the account and role in the database on every protected request | `middleware/auth.js` |
| SQL injection | All user input goes through prepared statements | `db/pool.js` |
| XSS | Text is escaped before it is shown, and a Content Security Policy blocks inline scripts | `public/js/ui.js`, `server.js` |
| Input checks | Every field has a type, length, and format rule. Images are checked by their real file bytes | `middleware/validator.js`, `utils/helpers.js` |
| Requests from other websites | Blocked by the SameSite cookie and an Origin check | `middleware/auth.js` |
| Password guessing | Five wrong tries pause sign-in for that account and address for up to 15 minutes | `routes/auth.js` |
| Too many requests | Each address can send up to 1,000 API requests in 15 minutes | `server.js` |
| CORS | Only websites listed in `ALLOWED_ORIGINS` may call the API. The list is empty by default | `server.js` |
| Safe errors | Users see a simple message. Details stay in the server log | `middleware/errorHandler.js` |
| Credentials | Kept in `.env`, which is not committed | `config/env.js` |

### Before putting it online

- Use HTTPS, and set `NODE_ENV=production` in `.env`. Sign-in then works only over HTTPS.
- Create a MySQL user with a strong password for this database. Do not use `root` with no password.
- Change the starting passwords, and back up the database regularly.

## Testing

Start MySQL, then run `npm test`. All 19 automated tests pass. In the project paper, 21 of the 23 documented test cases passed. The two that failed are the first two known issues below.

## Known issues

- Signed-out sessions are remembered only in server memory. After a restart, a copied cookie from a signed-out session can work until it expires.
- A new tenant's dashboard can show "Overdue" for a month before their move-in date.
- Users are reminded to change their starting password, but the system does not require it.
- Reports cover only the current month.
- There are no email or text notifications.

## Folders

```text
server.js    starts the server and connects all parts
start.js     installs missing packages, then starts
START.bat    Windows shortcut
config/      reads the .env settings
data/        table definitions and starting records
db/          database connection and automatic setup
middleware/  login checks, input rules, errors, logging
routes/      one file for each part of the API
utils/       shared server functions
public/      the pages people see (css, js, fonts)
tests/       automated tests
```
