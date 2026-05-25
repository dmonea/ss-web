# MedSec-OCR — Project Evaluation

**Team:** FirstForce · **Course:** Security of Systems · **Date:** 2026-05-25
**Repository:** https://github.com/dmonea/ss-web

---

## 1. Cover Page

**Project title:** MedSec-OCR — a secure platform for digitizing Romanian
occupational-medicine certificates (*medicina muncii* / *FIȘA DE APTITUDINE*).

**Team members & roles** *(roles follow the v3 team plan's P1–P6 structure; mapping inferred from branch ownership and the contribution table below — please confirm before final submission)*:

| Role | Member | Responsibility |
|---|---|---|
| P1 — Backend Lead | Ștefan Avram | Go API, JWT auth, RBAC, MongoDB, MQTT orchestration |
| P2 — OCR Engineer | Damian Monea | Sandboxed Tesseract OCR worker, field extraction, fuzzing |
| P3 — Infrastructure & Integration | George-Florin Vasilache | Mosquitto mTLS, Docker Compose, certs, ingestion scripts |
| P4 — Frontend Engineer | Teofil Sturzoiu | React/Vite client, RBAC UI, review queue, reports, dark mode, a11y |
| P5 — DevSecOps + CI/CD | Adelin Popa | GitHub Actions, SAST, fuzzing, SBOM, Scorecard, contributor metrics |
| P6 — Security + DB + Reports | Teofil Paiu | TARA, field-level PHI encryption, audit/evidence, report logic |

---

## 2. Project Summary

**MedSec-OCR** is a secure, compliance-oriented platform for digitizing Romanian
occupational-medicine certificates. Capture clients submit certificate photographs
over a mutually-authenticated (mTLS) MQTT channel; the platform runs OCR in a
hardened sandbox, extracts the structured medical fields, stores them in MongoDB
with **field-level encryption of personal health information (PHI)**, and exposes
role-scoped compliance reporting plus a human review queue for low-confidence
extractions.

The system builds on the course lab progression: **Lab 1** (web capture/transmission
of images), **Lab 6** (secure web application + CI/CD baseline), **Lab 7** (mTLS-secured
MQTT — the broker config explicitly references "Lab 7"), and **Lab 10** (security
hardening, supply-chain, and CI evidence).

**Architecture**

| Component | Technology | Evidence |
|---|---|---|
| Client | React 19 + TypeScript + Vite + TailwindCSS | `client/src/` |
| Go API | Go 1.24, HTTP `/api/v1/...`, JWT + role middleware | `server/main.go`, `server/routes/`, `server/auth/` |
| Database | MongoDB (auth enabled, host 27019 → 27017) | `docker-compose.yml` |
| MQTT broker | Eclipse Mosquitto, **mTLS-only on 8883** (`require_certificate true`, no plaintext 1883) | `broker/mosquitto.conf` |
| OCR worker | Separate sandboxed Tesseract microservice (gVisor target, Unix-socket IPC, `eng`+`ron`) | `ocr-worker/` |
| PHI encryption | AES-256-GCM + HKDF per-field keys, CNP HMAC lookup | `server/crypto/` |
| Integrity | Append-only audit log + Ed25519-signed evidence chain | `server/audit/`, `server/evidence/` |
| CI/CD | GitHub Actions (build/test, gosec, golangci-lint, fuzz, ESLint, CodeQL, SBOM, Scorecard) | `.github/workflows/` |

Data flow: **device → mTLS MQTT (Mosquitto) → Go API → sandboxed OCR worker →
PHI-encrypted MongoDB → role-scoped reports / review queue in the React client.**

**Default OSSF criticality score:** **≈ 0.15** (estimated — see §7; the score is not
produced by the project's CI and is computed here from live repository signals).

---

## 3. Functionality, Documentation & Execution (2.25p)

RBAC is enforced in **two independent layers** — client route guards
(`client/src/App.tsx` via `ProtectedRoute.tsx`) and server middleware
(`server/auth/middleware.go`: `WithAuth` + `RequireRole`). The four roles
(`admin`, `doctor`, `researcher`, `auditor`) are defined in `server/domain/user.go`.

### 3.1 Working features

**Authentication & RBAC** — real JWT (HS256, 15-min access + rotating 7-day refresh),
silent refresh-and-retry in `apiFetch`, Argon2id password hashing (transparent
bcrypt→Argon2id migration), per-IP rate limiting, and OWASP secure headers.
Role-aware navigation hides links a role can't use; the server independently
returns `403`.

*Effective RBAC route matrix (client guard ↔ server middleware):*

| Area | admin | doctor | researcher | auditor |
|---|:--:|:--:|:--:|:--:|
| Photos, Devices | ✓ | ✓ | | |
| Statistics | ✓ | ✓ | ✓\* | |
| Reports | ✓ | ✓ | ✓ | ✓ |
| Review Queue | ✓ | ✓ | | |
| Admin / Users | ✓ | | | |
| Audit log / Evidence verify (API) | ✓ | | | ✓ |

\* *Researcher is allowed `/statistics` client-side, but it reads `/photos` (admin/doctor only) — see known gaps.*

![Login page](report-assets/screenshots/01-login.png)

![Home — admin, full role-aware navigation](report-assets/screenshots/02-home.png)

**OCR ingestion pipeline** — the Go API subscribes to `ssproject/images/#` over
`ssl://broker:8883`; on each image it auto-registers the device, calls the OCR
worker, persists the photo + extracted fields, writes the encrypted PHI
projection, and enqueues low-confidence fields for review
(`server/broker/broker.go`). A browser **camera-capture** page (`getUserMedia`)
and ESP camera commands are also provided.

**Review queue** — admin/doctor review low-confidence OCR fields with
approve / correct / reject; enum fields render a `<select>`; every action is
audited and appended to the evidence chain; live updates via WebSocket with an
8-second polling fallback and keyboard shortcuts (j/k/a/r/c).

![Review queue — 15 pending low-confidence fields](report-assets/screenshots/page-review-queue.png)

**Reports** — a role-filtered catalogue plus a detail view (date range, auto
bar-chart, generic table, auth-aware CSV export). Six reports are implemented
(see §6).

![Reports catalogue](report-assets/screenshots/page-reports.png)

**Admin / user management** — list / create / change-role / deactivate (admin only).

![Admin user management](report-assets/screenshots/page-admin-users.png)

**Photos / Devices / Statistics** — photo gallery with OCR-text search, date and
device filters, a "needs review" badge, and per-photo image (fetched with the
bearer token and rendered as a blob, since `/uploads` is auth-gated); device list
with broker connection info; and a Statistics page with control-type and
medical-opinion charts.

![Photos — real mTLS-ingested certificate (top-left) + seeded records](report-assets/screenshots/page-photos.png)

![Statistics — control-type and medical-opinion distributions](report-assets/screenshots/page-statistics.png)

**Dark mode & accessibility** — class-based Tailwind v4 dark mode (persisted,
OS-preference fallback); skip link + `<main>` landmark; `aria-label` on icon
buttons; dialog roles + Escape on modals; axe (WCAG 2 A/AA) scans run in E2E with
no serious/critical violations.

![Dark mode](report-assets/screenshots/03-home-dark.png)

### 3.2 Developer & user documentation

| Document | Purpose |
|---|---|
| `README.md` / `Lab1_Documentation.md` | Primary runbook (RO): architecture, setup, service ports, MQTT/cert config, usage |
| `client/README.md` | Frontend developer guide (structure, run, build) |
| `client/WORKLOG.md` | Detailed P4 worklog + explicitly-listed known gaps |
| `docs/development/frontend_current.md` | Client architecture (stack, RBAC, auth flow, testing) |
| `docs/architecture/{compose,infrastructure,anonymization}.md` | Compose topology, infra overview, anonymization design |
| `docs/runbooks/{cert_rotation,incident_response,disaster_recovery}.md` | Operational runbooks |
| `docs/security/*` | Security writeup, pentest report, key management, MISRA/CERT, self-fixed vulns |
| `docs/tara/*` | Threat model (assets, STRIDE, attack trees, mitigations) |
| `docs/reports/R1..R6_*.md` | Per-report documentation |

### 3.3 Execution steps

```bash
# 1. Environment + crypto material
cp .env.example .env            # set MONGO creds, JWT_SECRET, MEDSEC_MASTER_KEY, EVIDENCE_ED25519_PRIVATE_KEY
bash scripts/gen_keys.sh        # generate dev secrets
bash scripts/gen_certs.sh       # generate mTLS CA + server/web/python-sender certs into secrets/

# 2. Backend stack (API :8080, MongoDB :27019, Mosquitto mTLS :8883)
docker compose up -d            # or ./start.sh

# 3. Frontend
cd client && yarn install && yarn dev   # http://localhost:5173

# 4. (optional) seed demo data / send a sample image
python3 scripts/seed_data.py 40
python3 scripts/send_image.py medical-images/synthetic/cert_001_clean.jpg
```

**Verified working end-to-end** (this evaluation): all three containers report
healthy (`/health` → `{"broker":"ok","database":"ok","status":"healthy"}`); a real
certificate was ingested over mTLS MQTT and rendered in the UI; the client logs in
across all four roles. *Execution caveats are documented in §3.4.*

### 3.4 Known gaps (flagged honestly)

- **OCR worker is not in `docker-compose.yml`** — only `go-api`, `broker`, and
  `mongo-db` are started. With the documented compose, the API's dial to the OCR
  Unix socket fails and photos are saved with `Text = "OCR unavailable"`. The
  hardened worker image (`ocr-worker/Dockerfile.gvisor`) exists but is not wired in.
- **No `POST /api/v1/documents` upload endpoint** — the browser camera page posts
  to `/photos`, which only serves GET/DELETE; browser-camera ingestion is not yet
  functional (the working path is MQTT). Tracked in `client/WORKLOG.md`.
- **RBAC inconsistency** — `/statistics` is open to `researcher` client-side, but
  it fetches `/photos` (admin/doctor only); a researcher sees a 403 there.
- **Tracked secrets** — `.env`/`secrets/*` were git-tracked in earlier history and
  must be rotated before any non-demo deployment (now `.gitignore`d).

---

## 4. Security & Compliance (0.75p)

### 4.1 Threat Modeling & Mitigations (0.15p)

A structured TARA is documented under `docs/tara/` (assets → threats → mitigations)
and backed by concrete controls in code. Diagrams are inline **Mermaid** attack trees.

**Key assets:** PHI in MongoDB; the JWT secret; the AES master key
(`MEDSEC_MASTER_KEY`); the Ed25519 evidence-signing key; the mTLS CA private key;
the append-only audit trail; the evidence chain; and the OCR worker socket.

**Top threats (STRIDE excerpt):**

| Asset | STRIDE | Threat | Control |
|---|---|---|---|
| PHI in MongoDB | Info disclosure | DB dump reveals names/CNP/workplace | AES-256-GCM field encryption; RBAC |
| PHI in MongoDB | Tampering | Altered medical opinion/expiry | `$jsonSchema` validators, audit log, evidence chain |
| JWT secret | Elevation of privilege | Forged role claim | HMAC validation + `RequireRole` |
| MQTT broker | Info disclosure / MITM | Intercept/forge medical images | Lab 7 mTLS on 8883, no plaintext 1883 |
| OCR worker | DoS / RCE | Oversized/crafted image | 10 MB cap, timeout, concurrency limit, process isolation |
| Evidence chain | Tampering | Alter/remove audit evidence | Hash chain + Ed25519 verify |
| Reports | Info disclosure | Researcher re-identifies patients | k-anonymity (k = 5) |

**Attack trees** (`docs/tara/attack_trees/`): MQTT MITM (blocked by
`require_certificate` + CA validation + removal of 1883); OCR-worker RCE (process
separation + size/timeout/concurrency caps + gVisor/no-network target); evidence
tampering (hash recomputation + sequence check + Ed25519 signatures).

**Mitigations verified in code:** AES-256-GCM field envelopes with HKDF-SHA256
per-field keys (`server/crypto/aes_gcm.go`, `keys.go`); HMAC-SHA256 CNP lookup hash
(`cnp.go`); Ed25519-signed hash-chained evidence with a verify walk
(`server/evidence/chain.go`); append-only audit writer (`server/audit/writer.go`);
JWT + RBAC + secure headers + rate limiting + Argon2id (`server/auth/`); mTLS-only
Mosquitto (`broker/mosquitto.conf`) with a 4096-bit CA cert script
(`scripts/gen_certs.sh`); and an isolated OCR worker (`ocr-worker/`).

> **Honest finding:** `server/main.go` falls back to a hardcoded
> `"dev-secret-change-in-production"` JWT secret when `JWT_SECRET` is unset (rather
> than failing closed), which contradicts the TARA's "no hardcoded fallback" claim.
> The gVisor OCR hardening is documented but not wired into the default compose.

### 4.2 MISRA / CERT Compliance (0.15p)

MISRA-C and CERT-C target C/C++; **MedSec-OCR owns no C/C++ application code**
(a repo-wide scan confirms this — Tesseract/leptonica are third-party CGO
dependencies, not project code). The team's `docs/security/misra_cert_justification.md`
maps each language to its idiomatic secure-coding gate, which serve as the
**CERT-Go / CERT-Web equivalents**:

| Layer | Gate | CERT intent |
|---|---|---|
| Go API + OCR worker | `gosec`, `golangci-lint`, `go test`/fuzz, CodeQL | weak crypto, injection, unsafe file/path, races |
| TypeScript/React | ESLint, TS `strict`, `fast-check`, CodeQL | DOM/XSS, unsafe logic, route-guard regressions |
| Supply chain | Dependabot, Syft SBOM, OpenSSF Scorecard | vulnerable deps, repo hygiene |
| Runtime | mTLS, Docker secrets, gVisor target | transport/service hardening |

**Static-analysis summary:** `gosec` (SARIF → Security tab) + `golangci-lint` run in
`ci-extended.yml`; ESLint + TS strict in the frontend job; **CodeQL** analyses both
`go` and `javascript-typescript` (`codeql.yml`). *Caveat: the Go SAST steps use
`continue-on-error: true`, so they currently report rather than block.*

### 4.3 Testing & Coverage (0.15p)

A layered suite spans backend, frontend, and E2E, wired into CI
(`ci.yml`, `ci-extended.yml`).

**Backend (Go):** package-level tests concentrated on security-critical code —
`auth` (JWT/RBAC), `crypto` (AES-GCM/Ed25519/CNP), `ocr`, `routes` (table-driven,
gomock-backed), `broker`, `audit`, `evidence`, `reports`. **Two Go fuzz targets**
satisfy Lab 10 Ex 1: `FuzzDecodeResult` (OCR result parsing — seed corpus includes
ZIP/JPEG polyglots, NUL bytes, overflow) and `FuzzUserController_Register`. A
build-tagged integration suite (`routes/integration_test.go`) drives the API
against a live MongoDB.

**Frontend:** Vitest + Testing Library unit tests; **fast-check** property-based
tests (`*.pbt.test.ts`, run via `yarn test:pbt`); and **Playwright E2E**
(`client/e2e/`) covering the four-role RBAC matrix, the review-queue and report
flows, and **axe (WCAG 2 A/AA)** accessibility scans.

**Coverage (measured during this evaluation):**

| Scope | Coverage |
|---|---|
| Backend overall (`go test ./... -cover`) | **28.7%** of statements |
| Backend — `auth` | **82.7%** |
| Backend — `ocr` | **78.8%** |
| Backend — `crypto` | **75.8%** |
| Frontend logic layer (Vitest v8) | **92.2%** lines (gate: ≥ 75% on lines/stmts/funcs/branches) |

The security-critical Go packages (auth/crypto/ocr) are well covered; overall
backend coverage is pulled down by glue packages (broker, repository, utils) and
the evidence/reports packages. *Honest note: a few legacy `UserController` route
tests currently fail and should be repaired.*

### 4.4 SBOM & Dependencies (0.10p)

**SBOM:** the `sbom` job in `ci-extended.yml` runs **Anchore Syft** over the repo
root and emits **CycloneDX JSON** (`syft . -o cyclonedx-json > sbom.cdx.json`),
uploaded as a build artifact (spanning the Go server, the client, and the OCR worker).

**Dependency management:** **Dependabot** (`.github/dependabot.yml`) covers `gomod`,
`npm`, `docker`, and `github-actions` weekly. A Renovate config exists but is disabled.

**Vulnerability-check summary:** CodeQL + gosec (SAST) + Dependabot alerts. As of
2026-05-25, GitHub reports **69 Dependabot alerts** on the default branch
(**34 high, 30 moderate, 5 low**) — the most significant outstanding security debt;
counts fluctuate as the weekly Dependabot scans run and remediation PRs land.

### 4.5 Fixing Own Vulnerabilities (0.10p)

The team tracks self-found issues in `docs/security/self_fixed_vulnerabilities.md`
(tracked secrets → `.gitignore` + rotation; missing RBAC on legacy `/photos`,
`/devices` → `WithAuth` + `RequireRole`; placeholder reports → real aggregations;
plaintext MQTT → mTLS-only; PHI schema → `$jsonSchema` validators + field encryption).

In addition, this evaluation **repaired the integration merge** that had left `main`
non-building and non-loading, and fixed a frontend image-auth gap (each fix
committed with a brief explanation):

| Issue | Fix |
|---|---|
| `routes/init.go` — duplicate `InitRoutes` + imports inside the struct | removed the obsolete duplicate + stray imports |
| `broker/broker.go` — `HandlePhoto` lost `photoID`/`result` + deleted helper | regenerated `photoID`, inlined the OCR call |
| `go.mod` — `prometheus/client_golang` imported but not required | added the require + tidied |
| `docker-compose.yml` — duplicate `secrets:` key (invalid YAML) | removed the duplicate |
| Client — missing `lucide-react` dependency | added it; routed the camera page |
| `PhotoCard` — `/uploads` auth-gated, `<img>` can't send token → broken images | fetch with bearer token → object-URL render |
| `seed_data.py` / `send_image.py` — broken (signature, undefined names, no `__main__`) | repaired both |

### 4.6 Reporting Peer Issues (0.10p)

The framework and responsible-disclosure template are prepared in
`docs/peer_issues.md`, **but no issue has yet been filed against another team's
repository** — this requires an external peer-review action and remains
**pending**. *(During development the team also filed four contract issues against
its own backend — GitHub #16–#19 — two of which, #17 and #19, have been resolved;
these are intra-team and do not satisfy the peer-issue requirement.)*

> **Penalty note (−0.10p):** no valid critical issue reported by a peer has been
> ignored; no penalty applies.

---

## 5. Team Contributions

Per-author Git contributions on `main` (via `git log --no-merges --numstat` /
`git shortlog -sn`). Identities `DamianMonea` and `Damian Monea` are the same
person and are merged.

| Team Member | Lines Added | Lines Removed | Commits |
|---|---:|---:|---:|
| Adelin Popa | 232 | 79 | 19 |
| Teofil Sturzoiu | 5,445 | 472 | 10 |
| Damian Monea | 16,751 | 2 | 6 |
| George-Florin Vasilache | 2,915 | 388 | 3 |
| Teofil Paiu | 2,732 | 146 | 1 |
| Ștefan Avram | 3,833 | 349 | 1 |

> *Notes:* raw line counts are skewed by committed lock/generated files (e.g., the
> large additions attributed to the repo maintainer are mostly `yarn.lock` /
> `package-lock.json`), and **squash-merges** concentrate a whole feature branch's
> work into a single commit (e.g., the backend and one OCR PR). Commit *counts* and
> the per-author CI report (`scripts/contributors.sh`, `.github/workflows/contributors.yml`)
> give a fairer activity signal than raw lines.

---

## 6. Medical Reports

Reports are registered in `server/reports/registry.go` and implemented in
`server/reports/impl.go`, served under `GET /api/v1/reports` (list) and
`GET /api/v1/reports/{name}` (run) behind JWT + per-report RBAC. Every run is
recorded in the audit log and Ed25519 evidence chain.

The figures below were computed against a seeded dataset of **40 synthetic
certificates** (`scripts/seed_data.py`) spanning ~13 months, plus **1 real
certificate** ingested over the live mTLS MQTT pipeline.

**R1 — `recent_exams`** *(admin, doctor)* — exams in a selected window (default 30
days). Returns patient, profession, control type, opinion, exam/expiry dates, and
OCR confidence. *Result:* 0 in the default last-30-day window for this seed; **40
exams** across the full ~13-month span (the window is configurable via `from`/`to`).

**R2 — `upcoming_expirations`** *(admin, doctor)* — clearances expiring in the
window (default `now → +30 days`), with `days_until`. *Result:* **3 workers**
expiring in the next 30 days. *Directly answers "how many need to renew next month."*

**R3 — `compliance_percentage`** *(admin, doctor, auditor)* — % of records with a
valid clearance (APT/APT-Conditionat **and** non-expired). *Result:* **29 of 40
valid → 72.5% compliant**; 5 records already expired.

**R4 — `anonymized_export`** *(researcher, admin)* — k-anonymity (k = 5) research
export: buckets by (profession, exam-month); groups under 5 are suppressed; names,
CNP, exact dates removed. *Interpretation:* a privacy-preserving feed; heavy
suppression at small data volumes is expected, not a bug.

**R5 — `ocr_performance`** *(admin, auditor)* — OCR metrics from `ocr_results`.
*Result:* **40 documents**, **avg confidence 0.854**, **15 needing review**
(`overall_confidence < 0.95` flagged; seed flags `< 0.82`), avg processing time per
the worker.

**R6 — `review_queue_stats`** *(admin, doctor, auditor)* — queue volume + resolution
metrics. *Result:* **15 pending** review items; resolution time accrues as items are
actioned.

**Domain views (Statistics page + derived):**

- **Workers currently Fit (APT):** **28 of 40 (70%)** — plus 5 APT-Conditionat.
- **Medical-opinion distribution:** APT **28**, APT-Conditionat **5**,
  Inapt-Temporar **6**, Inapt **1**.
- **Control-type distribution:** Angajare **7**, Periodic **7**, Adaptare **8**,
  Reluare **11**, Supraveghere **1**, Alte **6**.
- **Professors:** 3 total, of whom **1 is Fit (APT)**.
- **Renewals due next month:** **3** (= R2).

*(These match the live Statistics charts in §3 — APT 70% / APT-Conditionat 13% /
Inapt-Temporar 15% / Inapt 3%.)*

---

## 7. OSSF Criticality Score

> **Gap:** the repository contains **no `original_pike.yml`** and **no
> `criticality.yml` workflow**; it runs the related **OpenSSF Scorecard**
> (`scorecard.yml`), which measures security *posture*, not ecosystem *criticality*.
> The criticality score below is therefore **computed for this report** from live
> repository signals using the documented Pike algorithm, not by an in-repo job.

**Method.** The OSSF Criticality Score combines repository signals into a single
0–1 value via a weighted, log-scaled mean (the *Pike* algorithm encoded by
`original_pike.yml`): `created_since`, `updated_since`, `contributor_count`,
`org_count`, `commit_frequency`, `recent_releases_count`, `closed/updated_issues`,
`comment_frequency`, and `dependents_count`.

**Live signals (via GitHub API, 2026-05-25):**

| Signal | Value |
|---|---|
| created_since | ~1.2 months (created 2026-04-20) |
| contributor_count | 6 |
| commit_frequency | ~10/week (52 commits) |
| org_count | 1 |
| recent_releases | 0 |
| dependents_count | 0 |

**Default OSSF criticality score: ≈ 0.15** (low — expected for a young,
single-organization student repository with no external dependents or releases).
*To make this reproducible, add a `criticality.yml` workflow with `original_pike.yml`.*

---

## 8. Appendices

**A. Live verification evidence**

- `docker compose ps` → `broker`, `go-api`, `mongo-db` all **Up (healthy)**.
- `GET /health` → `{"broker":"ok","database":"ok","status":"healthy"}`.
- mTLS MQTT ingestion → `send_image.py` connected on 8883, published a certificate;
  `go-api` logged device registration → `received photo` → saved (image file on disk).
- Login verified for all four roles; `admin@firstforce.local` → `role: admin`.

**B. CI/CD workflows** (`.github/workflows/`): `ci.yml` (build/test + coverage,
Docker build), `ci-extended.yml` (golangci-lint, gosec→SARIF, Go fuzz, ESLint,
PBT, Syft SBOM), `codeql.yml` (go + js/ts), `scorecard.yml` (OpenSSF Scorecard,
weekly), `contributors.yml` (per-author metrics).

**C. Screenshots** — see embedded figures in §3 (login, home, dark mode, photos,
review queue, reports, statistics, admin), captured against the running stack with
seeded data.

**D. Test artifacts** — backend `go test ./... -coverprofile`; frontend
`yarn test` (Vitest + fast-check) and `yarn test:e2e` (Playwright + axe).
