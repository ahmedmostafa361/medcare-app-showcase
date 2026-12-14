# MedCare 🩺

**A doctor appointment and clinic management platform: a TypeScript backend and a Flutter app, built end to end by one developer.**

> 🔒 **The source code is private.** This repository is a project overview. Source code access is available on request for recruiters and hiring teams. See [Contact](#contact).

| | |
|---|---|
| **Full app demo** | [Watch on YouTube (10 min)](https://youtu.be/Kng_7z8aJJE) |
| **Interactive API docs** | https://medcare-api-lake.vercel.app/api-docs |
| **Platforms** | Android & iOS (Flutter) · REST API (Node.js) |
| **Languages** | Arabic (RTL) & English (LTR) |

---

## 🎬 MedCare in 2 minutes


https://github.com/user-attachments/assets/cd0cecd6-b953-48fa-ae18-7fe626f06562



Patients, doctors and admins: the whole platform, from English and Arabic support to booking, prescriptions and the admin console.

---

## 🎥 Full app demo (10 minutes)

[![MedCare full app demo](https://img.youtube.com/vi/Kng_7z8aJJE/maxresdefault.jpg)](https://youtu.be/Kng_7z8aJJE)

▶️ Want the details? Click the image for a 10-minute walkthrough on a real phone: every patient and doctor flow, booking, medical records, prescriptions, the dashboards and Arabic/English support.

---

## What it does

**Patients**
- Browse specialties, clinics and doctors
- See real available time slots
- Book, reschedule and cancel appointments
- View their medical records and prescriptions
- Receive in-app notifications

**Doctors**
- Manage weekly working hours and time off
- Confirm, reject and complete appointments
- Write medical records and prescriptions for completed visits
- Follow a daily dashboard and their patient list

**Admins**
- Onboard doctors and manage specialties and clinics from a secure admin console

---

## Architecture

```
Flutter app ──HTTPS──▶ Express API (serverless, Frankfurt)
                              │
                              │ TLS with full certificate verification
                              ▼
                       PostgreSQL (Frankfurt)
```

**Backend:** a layered design, `routes → controller → service → repository → Prisma`, with one success envelope, one error envelope and a request ID on every response.

**Flutter app:** Clean Architecture with MVVM: Cubit ViewModels, use cases and repositories, wired with get_it/injectable and Retrofit + Dio.

---

## Engineering highlights

### Data consistency
- **No double booking.** A PostgreSQL partial unique index on active appointments makes the database the final judge when two patients race for the same slot. Cancelled and rejected appointments release it. Concurrency tests prove it holds.
- **Idempotent appointment actions.** Mutations accept an idempotency key, scoped per user and operation and bound to a hash of the request body, so a retry on a weak connection never books twice.
- **Transactional writes.** Appointment state changes, their notifications and audit entries, prescriptions with their items, and password resets each commit or roll back as one unit.
- **DST-safe scheduling.** Slots are generated in each clinic's own IANA time zone, with explicit handling for local times that don't exist or occur twice.

### Security
- **Authentication:** 15-minute JWT access tokens, plus server-side refresh sessions with rotation and reuse detection. A reused refresh token revokes its whole session family.
- **Authorization:** explicit role checks (patient, doctor, admin) and separate ownership checks. A resource you don't own returns `404`, so its existence isn't leaked.
- **Passwords:** Argon2id hashing, with identical, timing-equalised responses for unknown emails and wrong passwords.
- **Password reset:** hashed one-time codes with an attempt cap, exchanged for a single-use reset ticket. The reset response never reveals whether an email is registered.
- **Auditing:** medical-record reads and changes are audit-logged.
- **Hardening:** rate limiting on sensitive endpoints, security headers, redacted structured logs, a least-privilege database role, and fail-fast configuration validation.

### API design
- Versioned REST API under `/api/v1`, documented with OpenAPI 3.1 and Swagger UI
- Cursor-based pagination with HMAC-signed, opaque cursors
- Stable, machine-readable error codes that the app relies on

### The Flutter app
The backend's guarantees only hold if the client respects them, so the app was built to match them:
- One tap on "Book" gets one idempotency key. Retries reuse it, and a new booking gets a new key.
- Concurrent `401`s share a single token refresh, so reuse detection never logs a user out by mistake.
- Appointment times show in the clinic's local time, taken from the server's offset.
- The UI reacts to error codes, not messages: a taken slot refreshes the list, validation errors appear on the right field, and rate limits show a cooldown.

### UI/UX
- Designed in Google Stitch: onboarding plus the full patient and doctor flows, then rebuilt in Flutter against the real API, dropping anything the backend can't back with data
- A consistent design system: shared color, type, spacing and radius tokens across 40+ reusable components
- Full Arabic (RTL) and English (LTR) support
- Skeleton loading, clear empty and error states with inline retry, and subtle motion
- Separate role-aware experiences for patients and doctors in one app

---

## Testing & delivery

- **Backend:** 646 tests running through the real Express app against a real PostgreSQL database, with no mocks. They cover authentication, authorization, appointment concurrency, idempotency, time zones, medical records, prescriptions and security behavior.
- **Flutter:** 1,400+ unit, Cubit, widget and integration tests.
- **CI:** GitHub Actions runs lint → typecheck → tests → build on every push and pull request.
- **Releases:** a deliberate deploy pipeline runs the full CI job, applies database migrations, verifies the schema, and only then deploys that exact commit.

---

## Tech stack

| Area | Technology |
|---|---|
| UI/UX design | Google Stitch |
| Mobile | Flutter, Dart, Bloc/Cubit, Dio, Retrofit, get_it/injectable |
| Backend | Node.js 24, TypeScript (strict), Express 5 |
| Database | PostgreSQL, Prisma 7 |
| Validation | Zod |
| Auth | JWT (`jose`), Argon2id |
| API docs | OpenAPI 3.1, Swagger UI |
| Hosting | Vercel, Supabase |
| CI/CD | GitHub Actions |

---

## Contact

**Ahmed Mostafa Megahed**: Flutter Developer

- 📧 am2040724@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/ahmed-mostafa-041690375)
- 🌐 [Portfolio](https://ahmedmostafa361.github.io)
- 🐙 [GitHub](https://github.com/ahmedmostafa361)

For source code access or a technical walkthrough, reach out by email or LinkedIn.

---

© 2026 Ahmed Mostafa Megahed. All rights reserved.
