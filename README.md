# 2026 Year in Review: Engineering, Product Design & Leadership

**Author:** Bharat Singh Shekhawat  
**Year:** 2026  
**Focus Areas:** Full-Stack Engineering (`sportsOTG`), App Design (`doapp`), Project & Scrum Management

- **Admin Portal (`https://admin-dev.sportsotg.app/login`):** Email/password login, QR 2FA enrollment wizard, backup codes, Redis session revocation, and KYC review queues.

---

## Executive Summary

2026 was a year of significant growth across three complementary pillars: **full-stack software engineering**, **product & app design**, and **agile project management**. From architecting multi-sport tournament engines and enterprise-grade authentication systems in `sportsOTG` to designing the `doapp` mobile/app experience and leading Scrum ceremonies, this retrospective captures what I built, what I learned, and where I am headed in 2027.

- **Admin Portal (`https://admin-dev.sportsotg.app/login`):** Email/password login, QR 2FA enrollment wizard, backup codes, Redis session revocation, and KYC review queues.

---

## 1. Full-Stack Engineering — `sports-GO` & `sportsOTG` (Jan – Dec 2026)

Throughout 2026, I shipped major architectural, security, financial, and product features across `farnodes/sports-GO`, `farnodes/sports-OTG`, and the `sportsOTG` monorepo (`apps/api`, owner dashboard, admin portal, and player web app).

### H1 2026: Bookings, Grounds & Early Tournaments (`sports-GO` & `sports-OTG`, Jan – May 2026)
- **Profile & Owner Bookings (`sports-GO`, Jan 2026):** Implemented user profile management, fixed profile image/name updates, expanded owner bookings `GET` responses, and tuned API request timeouts.
- **Bookings & Grounds Validation (`sports-OTG`, Apr 2026):**
  - Synced complex sports with grounds and refined ground status/sports validation.
  - Blocked past-time bookings and prevented Boom error masking.
  - Added `end_datetime` to `booking_groups`, fixed active booking checks, and included cancelled bookings in owner booking lists.
- **Tournaments & Revenue (`sports-OTG`, May 2026):**
  - Added complex name and status to the revenue-by-complex dashboard.
  - Built the upcoming matches API for knockout tournaments and tournament create/schedule match API Phase 1.
  - Implemented team removal with automatic refund & financial integration.
  - Enforced third-place prize validation, fixed tournament scheduling integrity regressions, and exposed match stages for knockout fixtures.

### H2 2026: Multi-Sport Engine, Security & Scale (`sportsOTG`, Jun – Dec 2026)

#### A. Multi-Sport Tournament & Scoring Architecture (Aug – Nov 2026)
- **Extensible Sport Registry & Domain Contracts:** Designed and implemented the `SportRegistry`, `SportDefinition` interface, and `ScoreEnvelope` contracts to support **7+ sports** cleanly without duplicating tournament logic—directly building **Football**, **Cricket**, **Pickleball**, and **Basketball**, and enabling **Volleyball**, **Chess**, and **Kabaddi**.
- **Sports Launched:**
  - **Football:** Match winner resolution, player/team stats delta projections, and Zod validation schemas.
  - **Cricket:** Rules schema, dynamic match timing calculations, unit preference adapters, Net Run Rate (NRR) tie-breaker logic, and scorecard formatting.
  - **Pickleball & Basketball:** Sport definitions, rules configuration in the owner tournament stepper, match result recording dialogs, and group standings tables (including point differentials `PF`, `PA`, `PD`).
- **Transaction-Managed Finalization Pipeline:** Built `MatchResultService`, `StatsProjectionService` (idempotent stat updates), `BracketProgressionService` (winner propagation), and `StandingsService` (group standings & tie-breakers), backed by `ScoreAudit` database models.

#### B. Authentication, Security & Admin 2FA (Jul – Dec 2026)
- **Admin Email/Password + MFA/2FA:** Replaced legacy phone OTP for admins with email/password login, Redis-backed real-time session revocation (`adminAuthMiddleware`), and full **RFC 6238 TOTP** two-factor authentication.
- **Encryption & Enrollment UX:** Implemented **AES-256-GCM** secret encryption, backup code utilities, QR code enrollment wizard, backup code download modal, and forced first-login 2FA setup.
- **Auth Hardening:** Enforced MFA authentication levels (`PASSWORD_MFA*`) on admin routes, blocked phone OTP bypasses, hardened auth redirects, reCAPTCHA checks, and unified verification-first login/signup flows.

#### C. Scheduling, Timezones & Reliability (Jun – Aug 2026)
- **Scheduling & Timezone Fixes:** Resolved timezone (`Asia/Kolkata` normalization), midnight-crossing, and concurrency bugs in match auto-scheduling; aligned scheduling grids to 5-minute intervals.
- **Cloud Storage & Revenue:** Migrated image storage exclusively to **GCP GCS** and separated booking vs. tournament revenue breakdowns.

### Languages & Technologies
- **Languages:** TypeScript, JavaScript, SQL, HTML/CSS
- **Backend & Data:** Node.js, PostgreSQL, Redis, Zod, GCP Cloud Storage (GCS)
- **Frontend & UI:** React, modern web UI components
- **Security & Auth:** RFC 6238 TOTP, AES-256-GCM encryption, MFA/JWT workflows

### Technical Learnings from `sportsOTG`
- **Strategy & Registry Patterns:** Designing a clean `SportDefinition` contract made adding new sports (Football → Cricket → Pickleball → Basketball) fast, predictable, and testable.
- **Idempotency & Transactions:** Financial, stats, and bracket progression pipelines must be transaction-managed and idempotent to prevent partial state corruption.
- **Defense-in-Depth Security:** Combining AES-256-GCM encryption, RFC 6238 TOTP, Redis token revocation, and strict middleware auth-level checks creates resilient access control.

### Live App Screens & Frontend Impact
- **Owner App (`https://dev-go.sportsotg.app/`):** Powers tournament steppers, 7+ sport rules, match result recording dialogs, bookings, and revenue dashboards.
- **Player App (`https://dev.sportsotg.app/`):** Hardened auth redirects, reCAPTCHA checks, profile prompts, and unified verification-first OTP login.

- **Admin Portal (`https://admin-dev.sportsotg.app/login`):** Email/password login, QR 2FA enrollment wizard, backup codes, Redis session revocation, and KYC review queues.

---

## 2. Product & App Design — `doapp`

Alongside engineering, I took on end-to-end **application design for `doapp`**, translating product ideas into cohesive user flows and interfaces.

### Highlights & Learnings
- **User-Centered Flows:** Structured core user journeys with a focus on clarity, minimal friction, and intuitive navigation.
- **Surya Golden Palace Resort Website:** Designed the website experience for **Surya Golden Palace** resort in Google Stitch, showcasing its ambiance, rooms, and booking journey.

- **Admin Portal (`https://admin-dev.sportsotg.app/login`):** Email/password login, QR 2FA enrollment wizard, backup codes, Redis session revocation, and KYC review queues.

---

## 3. Project Management & Scrum Leadership

Wearing the **Project Manager** hat alongside engineering gave me a broader view of how teams ship reliably.

### Responsibilities & Impact
- **Scrum Ceremonies:** Facilitated regular Scrum calls, sprint planning, and standups to keep engineering and design aligned.
- **Task & Backlog Management:** Broke down complex epics (such as multi-sport tournament support and auth/2FA rollouts) into actionable, trackable tasks, unblocking teammates and maintaining delivery momentum.
- **Cross-Functional Coordination:** Balanced technical debt, bug fixes, and feature delivery while keeping stakeholders informed.
- **End-to-End App Documentation:** Authored comprehensive documentation for the entire application, creating a shared reference for onboarding, architecture, and product workflows.

### Leadership Learnings
- **Clear Scope = Faster Delivery:** Well-defined acceptance criteria and small, focused PRs dramatically reduce review cycles and merge conflicts.
- **Visibility Unblocks Teams:** Proactive communication in Scrum calls surfaces dependencies (API contracts, DB migrations, UI states) before they become bottlenecks.

- **Admin Portal (`https://admin-dev.sportsotg.app/login`):** Email/password login, QR 2FA enrollment wizard, backup codes, Redis session revocation, and KYC review queues.

---

## 4. Looking Ahead to 2027: Becoming a Forward Deployment Engineer (FDE)

My main focus for 2027 is transitioning into **Forward Deployment Engineering**—combining engineering, product sense, and direct user collaboration to solve real problems quickly.

### My Learning Plan
- **Understand the Problem First:** Sit closer to real users, arena owners, and stakeholders to see where workflows actually break before jumping into code.
- **Rapid Prototyping & Integration:** Get faster at connecting APIs, data pipelines, and UIs into working prototypes that can be tested in days, not weeks.
- **Scoping Ambiguity:** Practice turning messy, open-ended requirements into clear, shippable technical plans.

### How I Will Apply It at Work
- **Tight Feedback Loops:** Ship small, working slices early, gather real user feedback, and iterate—rather than building in isolation.
- **End-to-End Ownership:** Use my 2026 mix of full-stack engineering, `doapp` design, and Scrum management to own features from discovery and architecture all the way to deployment and documentation.
- **Fix Operational Bottlenecks:** Spot repetitive manual work (onboarding, scheduling, reporting, or support issues) and build practical tools or fixes directly in the field.
