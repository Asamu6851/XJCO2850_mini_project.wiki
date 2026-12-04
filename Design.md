# Design

## Architecture

```
+----------------------+        HTTP (HTML + JSON)      +-----------------------+
|  Browser             |  --------------------------->  |  Ktor server (CIO)    |
|  laptop / phone      |  <---------------------------  |  port 8080            |
+----------------------+                                +-----------+-----------+
                                                                    |
                                                         +----------v----------+
                                                         |  CSV files          |
                                                         |  users / clubs      |
                                                         |  activities         |
                                                         |  registrations      |
                                                         +---------------------+
```

Pages are rendered on the server with Freemarker. The few interactive bits (sign up,
cancel, review, attendee list) call the JSON API with `fetch` and then reload.

We skipped the database on purpose (brief says txt/csv). The server loads every CSV into a
list at startup and writes the whole file back after a change. At this size that is fine.

## Server packages

| Package | What is in it |
|---|---|
| `model` | `User`, `Club`, `Activity`, `Registration`, `ApiResponse`, DTOs, `UserSession` |
| `storage` | `CsvStore` + one store per table |
| `routes` | API routes (`AuthRoutes`, `ActivityRoutes`, `RegistrationRoutes`) and page routes (`WebRoutes`) |
| `util` | time parsing, `csvSafe`, session helper, seed file copy |

## Pages

| Page | Template | Who |
|---|---|---|
| Login | `login.ftl` | anyone |
| Activity list | `activities.ftl` | anyone (sign-up needs login) |
| Activity detail | `detail.ftl` | anyone |
| Publish / edit | `form.ftl` | organiser |
| My activities | `my-activities.ftl` | organiser |
| My sign-ups | `my-registrations.ftl` | student |
| Review queue | `review.ftl` | teacher |
| Shared header / footer | `fragments/header.ftl`, `fragments/footer.ftl` | all pages |

## Data model

```
User 1 ---- * Registration * ---- 1 Activity * ---- 1 Club
User(clubId) ------------------------------------- 1 Club
```

| Entity | Key fields |
|---|---|
| User | id, studentNo, name, role, clubId |
| Club | id, name, description, logoPath |
| Activity | id, clubId, title, description, location, requirements, capacity, deadline, startTime, status, qrToken, createdBy |
| Registration | id, activityId, userId, createdAt, remindAt |

Status flow:

```
PENDING --approve--> APPROVED --cancel--> CANCELLED
   |                     |
   +--reject--> REJECTED |
   ^                     |
   +------ resubmit -----+
```

## Login and roles

- `POST /login` takes a student number and a password, checks the SHA-256 hash from
  `users.csv`, then stores `UserSession(userId)` in a cookie (`club_session`, 7 days,
  httpOnly).
- `UserStore` keeps the hashes in a private map, so the `User` model (and every API
  response) never carries them.
- Pages read the session and look the user up in the CSV on every request.
- The JSON API still accepts `X-User-Id` so the tests and curl work without cookies.
- Role decides the nav: organiser sees "My activities" and "New activity", teacher sees
  "Review", students see "My sign-ups".

## QR flow

1. Publishing an activity stores a random `qrToken`.
2. `GET /activities/{id}/qr.png` renders the PNG with ZXing (content below).
3. The image encodes `{baseUrl}/a/{id}?t={token}`.
4. `/a/{id}` checks the token and redirects to `/activities/{id}`, where the phone shows the
   sign-up button.

The token stops someone from signing up by guessing activity ids.

## Decisions we made

| Decision | Why |
|---|---|
| Freemarker instead of a JS framework | Server-side HTML, no build step, easier to show in the demo |
| Hand-written CSS | No npm, works offline, we can explain every rule |
| Cookie session instead of a JWT | One server, one cookie, simplest thing that works |
| CSV instead of SQLite | The brief says no database |
| Mock login | The brief says a full identity system is not expected |
| `.ics` file instead of push reminder | No push channel in a plain web app |

## Known limitations

- CSV cannot contain commas in a field (documented in `CsvStore`).
- No pagination on the list; all activities are loaded at once.
- Times are strings, not `Instant`, so we cannot compare across timezones (single campus).
- Templates are not auto-escaped yet, so activity text is trusted (seed data + organisers).
- The session cookie is not signed, anyone could edit it in devtools. Fine for the demo,
  not fine for production.
