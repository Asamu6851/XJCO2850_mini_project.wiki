# Portfolio

One page per week, handed in as a PDF. This page keeps the text so we can copy it into the
PDF and link the evidence.

---

## Week 10 — requirements and plan

**Done**

- Read the brief, pulled out FR-01..FR-13 and the constraints, wrote `docs/requirements.md`.
- Agreed the stack and the four-way split, wrote it down in `docs/plan.md`.
- Set up the GitHub repo: PR template, issue templates, milestones for weeks 11–14.
- Drew the screen list (nine screens) and the CSV schema.

**Working**

- Nothing to run yet, this was a planning week.

**Next**

- Server skeleton with the CSV stores.
- Android project skeleton.

**Blockers**

- None.

**Evidence**

- `docs/requirements.md`
- `docs/plan.md`
- issues #1–#8

---

## Week 11 — server skeleton and first endpoint

**Done**

- Ktor project with the CSV storage: one store per table, loaded at startup, written back
  after a change.
- Data model for users, clubs, activities and registrations, plus seed data (4 clubs,
  6 activities in different states).
- `GET /api/clubs` and `GET /api/health` working.
- PR #9 merged after review (the reviewer caught the comma problem in the CSV).

**Working**

```
curl localhost:8080/api/clubs
```

returns the four clubs from `clubs.csv`.

**Next**

- The rest of the API: login, activity CRUD, review, sign-up.
- Route tests.

**Blockers**

- Gradle test worker would not start on Windows because of the UTF-8 flag — fixed by
  removing it from `gradle.properties`.

**Evidence**

- PR #9
- `server/src/main/kotlin/com/swjtu/clubserver/storage/`

---

## Week 12 — API complete, sign-up rules enforced

**Done**

- `POST /api/login`, activity list with filters, detail with places left.
- Create / edit / cancel for organisers; editing a rejected activity resubmits it.
- Teacher queue and review endpoint (rejection needs a reason).
- Sign-up with deadline, capacity and duplicate checks; attendee list.
- 8 route tests, CI workflow so the tests run on every PR.

**Working**

```
./gradlew test      # 8 tests, all pass
curl -X POST localhost:8080/api/login -H "Content-Type: application/json" \
     -d '{"studentNo":"20210001"}'
```

**Next**

- Web front end: base layout, login page and activity list (PR #20).
- Then detail + QR image, sign-up, publish and review pages.

**Blockers**

- Emulator networking (`10.0.2.2`), resolved.
- Decided to drop Android and build a web app instead, so the Android toolchain is no
  longer on the critical path (PR #19).

**Evidence**

- PR #11
- `.github/workflows/server.yml`

---

## Week 13 — full flow, review queue and calendar

**Done**

- standard sign-in form with student number and password (hashed, #24)
- teacher review queue with approve / reject and a reason (#25)
- organiser page with the attendee table and cancel (#25)
- "Add to calendar" .ics download for every sign-up (#26)
- 404 page, screenshots in the README and the week 14 demo script (#27)

**Working**

The whole flow in one browser session: organiser posts, teacher approves, student scans the
QR, signs up, downloads the calendar file, organiser sees the name in the attendee table.
36 tests, CI green on every PR.

**Next**

- portfolio PDFs for weeks 10-13
- slides and screen recording for the demo
- final check on a phone screen width

**Blockers**

- none
