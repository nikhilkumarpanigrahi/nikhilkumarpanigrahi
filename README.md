<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg?v=6">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg?v=6">
  <img alt="Nikhil Kumar Panigrahi — Backend & Systems Engineer" src="assets/header-light.svg?v=6">
</picture>

```yaml
# hey, thanks for stopping by 👋
name:        Nikhil Kumar Panigrahi
role:        Backend & Systems Engineer
location:    Hyderabad, India (open to relocation)
education:   B.Tech CSE @ KL University (CGPA 9.78 / 10)

currently:
  focus:     Backend systems, open source (Oppia Android), LLM apps
  stack:     [Python, Rust, FastAPI, Django REST, PostgreSQL, MongoDB, Redis]

previously:
  - Backend Developer Intern @ WhatBytes (Jun 2026 – Sep 2026)
  - AI/ML Virtual Intern @ Infosys Springboard (Sep 2025 – Nov 2025)

open_to:     Backend and software engineering internships & full-time roles
```

---

## Highlights

- **1st Place**, Code for Change National Hackathon (MongoDB), built in 24 hours with a team of 4
- **2nd Runner-Up**, MongoDB SmartBridge National Hackathon, top 3 out of 10,000+ participants
- **7 merged PRs** in Oppia Android, and I review PRs from other contributors there
- **1 merged PR** in freeCodeCamp
- **CGPA 9.78 / 10** in Computer Science and Engineering at KL University
- **Certified:** MongoDB Associate Developer, MongoDB Associate DBA

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-1F2937?style=for-the-badge&logo=python&logoColor=3776AB)
![Java](https://img.shields.io/badge/Java-1F2937?style=for-the-badge&logo=openjdk&logoColor=FFFFFF)
![Kotlin](https://img.shields.io/badge/Kotlin-1F2937?style=for-the-badge&logo=kotlin&logoColor=7F52FF)
![Rust](https://img.shields.io/badge/Rust-1F2937?style=for-the-badge&logo=rust&logoColor=FFFFFF)
![Django](https://img.shields.io/badge/Django_REST-1F2937?style=for-the-badge&logo=django&logoColor=44B78B)
![FastAPI](https://img.shields.io/badge/FastAPI-1F2937?style=for-the-badge&logo=fastapi&logoColor=009688)
![Flask](https://img.shields.io/badge/Flask-1F2937?style=for-the-badge&logo=flask&logoColor=FFFFFF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1F2937?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-1F2937?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Redis](https://img.shields.io/badge/Redis-1F2937?style=for-the-badge&logo=redis&logoColor=DC382D)
![Docker](https://img.shields.io/badge/Docker-1F2937?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1F2937?style=for-the-badge&logo=githubactions&logoColor=2088FF)

---

## Experience

**Backend Developer Intern, WhatBytes** · `Jun 2026 – Sep 2026` · Hyderabad
- Built REST APIs with Django REST Framework and PostgreSQL for a fleet and construction management product: GPS-geofenced attendance, trip lifecycle and fuel tracking.
- Traced slow endpoints to N+1 queries; rewriting them and adding indexes cut response times by **35%**.
- Built role-based access control for **6 user roles**, with JWT login and OTP verification.
- Wrote **12+ database migrations** and took part in design discussions and code reviews.

**AI/ML Intern (Virtual), Infosys Springboard** · `Sep 2025 – Nov 2025` · Remote
- Built a YOLOv8 and Tesseract OCR pipeline that flags edited Aadhaar cards with **85% accuracy** on 200+ samples.
- Served the model through a Flask API so reviewers could use it, cutting manual review time by **60%**.

---

## Open Source

### [Oppia Android](https://github.com/oppia/oppia-android) · 7 merged PRs
- **[PR #6573](https://github.com/oppia/oppia-android/pull/6573)** Fixed a code coverage failure after the Kotlin 1.9 upgrade with a new test (66.67% to 86.67%).
- **[PR #6450](https://github.com/oppia/oppia-android/pull/6450)** Added a CI check (Bazel and GitHub Actions) that catches broken lessons before release.
- **[PR #6454](https://github.com/oppia/oppia-android/pull/6454)** Wrote Robolectric unit tests for audio language selection, with 98% branch coverage.
- **[PR #6198](https://github.com/oppia/oppia-android/pull/6198)** Kept Terms and Privacy Policy pages left-to-right in right-to-left languages.
- **[PR #6175](https://github.com/oppia/oppia-android/pull/6175)** Added async tests and state persistence checks for `AsyncResultSubject`.
- **[PR #6144](https://github.com/oppia/oppia-android/pull/6144)** Added transparent image detection and regex parsing for math tags.
- **[PR #6121](https://github.com/oppia/oppia-android/pull/6121)** Added tests for `ProfileManagementController` database wipe operations.

I also review pull requests from other contributors.

### [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) · 1 merged PR
- **[PR #63866](https://github.com/freeCodeCamp/freeCodeCamp/pull/63866)** Added interactive code editors to the Java class inheritance lesson.

---

## Projects

**[SkyClear](https://github.com/saimanoharigodavarty/SkyClear)**: Drone flight clearance app · Python, FastAPI, MongoDB
- **1st Place**, Code for Change National Hackathon (MongoDB), built in 24 hours by a team of 4.
- JWT login with refresh tokens, OTP and rate limiting, plus live alerts using MongoDB change streams.
- Fixed rules make the safety call and the LLM only explains it, so it gave no wrong safe-to-fly answer in 32 tests.
- Load tested at **390 requests per second** with 200 concurrent users and no errors.

**[CompanyMind](https://github.com/nikhilkumarpanigrahi/Companymind)**: Document search with an LLM · FastAPI, MongoDB Atlas, Llama 3 · [Live Demo](https://companymind-web.onrender.com/)
- **2nd Runner-Up**, MongoDB SmartBridge National Hackathon, top 3 out of 10,000+ participants.
- Searches 2,000+ documents with vector and keyword search, merged with Reciprocal Rank Fusion.
- Answers stream over SSE; repeat questions return from cache in under 1 ms.

**[ProofFace](https://github.com/nikhilkumarpanigrahi/proofFace)**: Photo tamper detection · Rust, ONNX, Polygon
- Rust CLI that detects a face, finds the photo online, and logs its Keccak-256 hash on Polygon Amoy ([contract](https://amoy.polygonscan.com/address/0x647a132b73b19fcbbc19d789a2af25238afa3170)) so later edits are caught.
- Covered by 30 unit and end-to-end tests.

**[Assistly](https://github.com/nikhilkumarpanigrahi/Assistly)**: Volunteer coordination platform · Flask, React, Cloud Firestore · [Live Demo](https://assistly-oojv.onrender.com)
- Routes help requests to volunteers, with live status updates through Firestore listeners.
- JWT login with 3 user roles; used by 100+ people.

---

## Certifications

- MongoDB Certified Associate Developer
- MongoDB Certified Associate DBA
- Automation Anywhere Certified Advanced RPA Specialist
- AI/ML Specialist, Infosys Springboard

---

## Connect

[LinkedIn](https://www.linkedin.com/in/nikhilkumarpanigrahi) · [Email](mailto:nikhilkumarpanigrahi29@gmail.com) · [Portfolio](https://nikhilkumarpanigrahi.github.io/portfolio/) · [Book a call](https://cal.com/nikhilkumarpanigrahi) · [LeetCode](https://leetcode.com/Nikhil_162) · [CodeChef](https://www.codechef.com/users/free_flies_92) · [Codeforces](https://codeforces.com/profile/nomort0002)
