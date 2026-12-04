# Requirements

Short version — the full traceability table is in `docs/requirements.md` in the repository.

## From the brief

| ID | Requirement |
|---|---|
| FR-01 | Clubs publish news / announcements for recruitment and promotion |
| FR-02 | Activity records: description, location, requirements, capacity, sign-up deadline |
| FR-03 | Publishing creates an online sign-up QR code |
| FR-04 | Students log in (university identity system) |
| FR-05 | Students search and browse activities |
| FR-06 | Students sign up by scanning the QR code |
| FR-07 | Organisers see the sign-up status |
| FR-08 | Organisers can extend the deadline, raise capacity, change location |
| FR-09 | Organisers can cancel an activity |
| FR-10 | Students have a "Registered Activities" list |
| FR-11 | Students can set a reminder |
| FR-12 | A club management teacher reviews every activity |
| FR-13 | Only approved activities are visible to students |

## Constraints

- csv / txt instead of a database (NFR-01)
- no hotlinked images, store them locally (NFR-02)
- a full login system is not expected (NFR-03)
- usable on a phone: responsive layout, QR flow (NFR-04)
- at most 4 people (NFR-05)
- one tested feature and one portfolio per week (NFR-06)
- GitHub repo + wiki (NFR-07)

## How we read two ambiguous bits

1. **FR-01** — we treat the published activity as the announcement. A separate news feed
   would be a second content type and we do not have the weeks for it, so it is listed as
   out of scope in the requirements doc.
2. **FR-08** — the brief says "such as", so the edit form exposes every field, not only the
   three examples.

## Traceability

Requirement → screen → endpoint → issue is in `docs/requirements.md` section 5.

## Acceptance scenarios

The three flows we plan to demo (student signs up, organiser posts and edits, teacher
reviews) are written out in `docs/requirements.md` section 8.
