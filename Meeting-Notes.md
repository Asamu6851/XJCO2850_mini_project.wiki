# Meeting notes

## 2026-11-16 — kickoff (week 10)

Present: all four.

**What we did**

- Read the brief together and highlighted the sentences that sound like requirements.
  Yufeng wrote them down as FR-01..FR-13.
- Agreed on the app flow: organiser posts → teacher approves → student scans QR → organiser
  sees the list.
- Decided the stack: Android + Compose, Ktor server, CSV instead of a database. Nobody
  wanted to learn Room in four weeks.

**Decisions**

- Jiahao and Boyuan take the Android side, split by screen. Luyang takes publish/review
  plus the docs. Yufeng takes the server.
- Review pairs: Yufeng ↔ Luyang, Jiahao ↔ Boyuan.
- English for everything in the repo, since the module is taught in English.

**Actions**

| Who | What | By |
|---|---|---|
| Yufeng | write docs/requirements.md and the CSV schema | week 10 |
| Jiahao | sketch the list and detail screens | week 10 |
| Boyuan | look into the QR scanning library and report back | week 11 |
| Luyang | set up the issue labels and milestones | week 10 |

## 2026-11-23 — week 11 planning

Present: all four.

**Progress**

- Requirements doc is on `main`.
- Server skeleton PR is open, CSV stores done, `/api/clubs` works.
- Jiahao installed Android Studio on his laptop, emulator is slow but works.

**Decisions**

- Use Retrofit instead of the Ktor client (Jiahao already used it in the lab).
- Manual code entry on the scan screen as a fallback, because the emulator camera is bad.
- The QR code carries `activityId` + a random token, not just the id.

**Risks**

- Boyuan: ZXing might not build with the current AGP. Will test in week 11, fall back to
  manual entry if it takes more than a day.
- Time: week 12 is the busy one, we need the publish → review → sign-up path working by
  Friday.

**Actions**

| Who | What | By |
|---|---|---|
| Yufeng | finish the API and the route tests | week 11 |
| Jiahao | login + list + detail | week 11 |
| Boyuan | scan prototype in a throwaway project | week 11 |
| Luyang | publish form layout, no API calls yet | week 11 |

## 2026-11-30 — week 12 planning

Present: all four.

**Progress**

- Server: login, activity CRUD, review and sign-up endpoints are in PR #11, tests are
  passing locally.
- Android: login and list are working against the local server.

**Decisions**

- Reject needs a reason, otherwise the organiser does not know what to fix.
- Editing a rejected activity puts it back in the PENDING queue (Yufeng already did this).
- Reminder is a local alarm, no server involvement.

**Blockers**

- Emulator cannot reach `localhost`; using `10.0.2.2` fixed it. Noted in the README.
- The server writes the CSV back on every change, which is slow with the Git history
  because `server/data` keeps showing up. Added it to `.gitignore`.

**Actions**

| Who | What | By |
|---|---|---|
| Yufeng | merge PR #11, fix anything from review | week 12 |
| Jiahao | list search + detail screen states | week 12 |
| Boyuan | scan + sign-up against the real API | week 12 |
| Luyang | publish form wired to the API | week 12 |

## 2026-12-04 — front end changes to a web app

Present: all four (short call, then messages).

- We are dropping the Android app. The front end becomes a server-rendered web app:
  Ktor + Freemarker, one CSS file, small vanilla JS only where we need AJAX.
- Why: it removes the Android toolchain from the critical path (nobody has a working
  emulator setup in week 12), and the flow stays the same - scan the QR with a phone,
  the browser opens the sign-up page.
- Server work is untouched: API, CSV storage, business rules and tests stay.
- The six Android issues (#3-#8) are closed as not planned, replaced by #12-#18.
- Splits: A keeps server + sessions + QR, B takes layout/list/detail, C takes sign-up and
  my sign-ups, D takes publish/edit/review and the CSS pass.
- Luyang updates the plan and requirements docs (PR #19).

Next stand-up: Monday week 13.

## 2026-12-04 — quick sync (server)

Present: Yufeng, Luyang.

- Yufeng dropped `-Dfile.encoding=UTF-8` from `gradle.properties`; the Gradle test worker
  would not start on Windows with a non-ASCII user path otherwise.
- CI added for the server, first run started on PR #11.
- Luyang fixed the reminder row in the traceability table after review.

Next stand-up: Monday week 13.

## 2026-12-04 — login form changed

- Swapped the "pick an account" button list for a normal student number + password form.
- Passwords are SHA-256 hashes in `users.csv`; every demo account uses `123456`.
- Why: the button list looked like a debug menu. The brief only says a full identity
  system is not expected, it does not stop us from having a password field.
