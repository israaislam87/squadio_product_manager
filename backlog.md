# Squadio Platform — Jira-Ready Product Backlog

**Prepared by:** Mary (Senior Product Analyst — BMAD Method)
**Date:** March 2026
**Method:** BMAD + Software Archaeology — validated against 3 live repositories
**Repositories:** `squadio-portal-backend` | `squadio-portal` | `Squadio-Portal-FE-Dashboard`

---

## Executive Summary of Findings

### What Was Analyzed

| Layer | Details |
|---|---|
| Backend | Laravel REST API — 155+ models, 70+ services, 83+ background jobs, 189+ Artisan commands |
| Portal | Vue 2.7 SPA — public marketing + talent + client flows |
| Dashboard | Vue 2.6 SPA — internal admin management tool |

### Critical Findings

| # | Finding | Risk |
|---|---|---|
| 1 | **Client wizard feature-flagged to 1 of 5 steps** (`ID3_sitewide_rearranging_screens`) | Clients cannot self-onboard; ops must gather needs manually via meeting |
| 2 | **Talent proposes 4 slots; client proposes 2** when rescheduling — intentional but undocumented | Misunderstood by QA/dev, tested incorrectly |
| 3 | **Past interviews tab exists in UI code but is hidden via `v-if`** | Dead code risk; direct URL access not protected |
| 4 | **FAI.sa invoice matching uses ±0.5 SAR tolerance + 15-day date window** | Any rounding/date mismatch causes silent matching failure |
| 5 | **FAI.sa sync is a manual artisan command — not automated** | ZATCA compliance depends on manual finance team action |
| 6 | **Velents webhook has no idempotency guard** (unlike ClickUp + FAI.sa) | Duplicate assessment results possible on webhook retry |
| 7 | **Qualification rule "Cannot UnQualify Passed Exam" enforced UI-only** | Direct API call bypasses the business rule |
| 8 | **GA4 tracking covers only signup/wizard completion** — entire interview + contract funnel is untracked | No funnel analytics visibility |
| 9 | **Bring Buddy (`/bring-buddy`) route exists but backend referral model unclear** | Referrals may not be tracked at all |
| 10 | **No escalation/reminder when rescheduled interview is ignored** | Interviews stall indefinitely in `client_reschedule` / `talent_reschedule` |

### Categorization Legend

| Label | Meaning |
|---|---|
| `EXISTING` | Fully implemented — story documents confirmed behavior |
| `MISSING` | Required feature not found in any layer |
| `NEEDS-ENHANCEMENT` | Core exists but has gaps, edge case failures, or UX issues |
| `TECHNICAL-DEBT` | Implemented but fragile, byppassable, or architecturally risky |

---

---

# EPIC EP-01: Public Marketing Site

> **Context:** Static/hybrid marketing pages. Frontend-only. Firebase/OTP not required. GA4 coverage is poor across this entire epic.

---

### US-0101 — Landing Page & Localization

**Epic:** EP-01 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As a visitor, I want to view the Squadio landing page in my preferred language so I can understand what Squadio offers.

**Acceptance Criteria:**

*Given* a visitor loads the site root `/`
*When* the page renders
*Then* the landing page displays with title "Squadio | Build your team", CTAs for both talents and companies, and renders in Arabic (RTL) or English (LTR) based on `lang` in localStorage (default: English).

*Given* a visitor toggles language
*When* the selector switches
*Then* the page re-renders with correct RTL/LTR layout and all content translated via vue-i18n.

*Given* localStorage is unavailable (private browsing)
*When* the page loads
*Then* English is used as fallback; no error is thrown.

**Edge Cases:**
- Missing translation keys → show English fallback; log warning to Sentry
- `/meet-lama-ai` must not require authentication

**Dependencies:** `vue-i18n`, localStorage `lang` key, Tailwind RTL via `dir` on `<html>`

**Technical Notes:** RTL handled via Tailwind's `dir` attribute. Translations in `en.json` / `ar.json`.

**Missing Tracking Events:**
- `page_view` — `{ page: 'landing' }` ❌
- `cta_click` — `{ cta_type: 'for_talents' | 'for_companies' }` ❌

**KPIs:** Bounce rate, CTA conversion rate, language split %

---

### US-0105 — Pre-Auth Meeting Booking

**Epic:** EP-01 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As a company visitor, I want to book a call with Squadio before signing up so I can explore options without committing.

**Acceptance Criteria:**

*Given* an unauthenticated visitor lands on `/book-quick-call`
*When* the page loads
*Then* a Calendly booking widget is embedded and functional — no login required.

*Given* Calendly is unavailable
*When* the widget fails to load
*Then* a fallback message shows a contact email; user is not blocked.

*Given* the visitor is already authenticated as a client
*When* they visit `/book-quick-call`
*Then* they are redirected to `/sq/client/matching`.

**Edge Cases:**
- Authenticated talent visits → no redirect defined; show booking page (talent can book a BD call)
- Post-booking: optional CTA to sign up shown

**Dependencies:** Calendly embed, unauthenticated route guard (none — confirmed from router)

**Missing Tracking Events:**
- `calendly_booking_initiated` ❌
- `calendly_booking_completed` ❌

---

### US-0106 — New Landing Page Redesign (SP-3540)

**Epic:** EP-01 | **Category:** `EXISTING` | **Priority:** High | **Delivered:** April 2026

**User Story:**
> As a visitor, I want to experience a fast, visually engaging, and fully localised landing page so I can quickly understand Squadio's value proposition and take action.

**Acceptance Criteria:**

*Given* a visitor loads the site root `/`
*When* the page renders
*Then* all major sections are shown (Hero, Impact, Benefits, TrustedOrganizations, SuccessStories, HowItWorks, JoinSquadioSteps) with GSAP ScrollTrigger entrance animations and Lenis smooth scrolling.

*Given* a visitor is on a mobile or tablet device
*When* the page renders
*Then* the mobile-first layout matches the approved Figma designs; the floating CTA button is visible and accessible.

*Given* a visitor switches to Arabic
*When* the RTL layout activates
*Then* all sections, logos, and animations render correctly in RTL; no layout breakage occurs.

*Given* the page is loaded fresh
*When* Lighthouse audit runs
*Then* Performance score ≥ 80; fonts load via `font-display: swap`; Bootstrap Icons and Sentry load conditionally (non-blocking).

**Edge Cases:**
- GSAP/Lenis unavailable (JS disabled) → static layout renders correctly; no blank sections
- `TrustedOrganizations` logo scroll loop must work in both LTR and RTL without duplication artefacts
- Old `/landing-new` route is deprecated — must 301-redirect to `/`

**Dependencies:**
- `gsap`, `@gsap/scroll-trigger`, `lenis` packages
- `NewLanding.vue`, `HeroSection.vue`, `ImpactSection.vue`, `BenefitsForTalents.vue`, `TrustedOrganizations.vue`, `SuccessStories.vue`, `HowItWorks.vue`, `JoinSquadioSteps.vue`
- `FloatingCTA.vue` — visible on mobile for new-business visitor

**Technical Notes:**
- Bundle splitting applied; `compression-webpack-plugin` removed (Node 19+ incompatibility)
- Tailwind built-in purging used; PurgeCSS plugin removed (conflicts)
- Dynamic Sentry load avoids blocking page render

**Missing Tracking Events:**
- `landing_section_viewed` — `{ section: 'hero' | 'impact' | 'success_stories' | ... }` ❌
- `floating_cta_clicked` — `{ source: 'landing' }` ❌

**KPIs:** Lighthouse Performance score, CTA click-through rate, time-on-page, bounce rate

---

---

# EPIC EP-02: Authentication & Account Management

> **Context:** Passwordless OTP login for all users. Firebase Auth used for Google OAuth (clients). LinkedIn social login available. JWT bearer token stored in Vuex (not localStorage).

---

### US-0201 — Talent Registration (OTP)

**Epic:** EP-02 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a new talent, I want to register with my email and receive an OTP so I can create my account securely.

**Acceptance Criteria:**

*Given* a talent visits `/talent-signup`
*When* they submit name, email, and mobile number
*Then* phone format is validated, OTP is sent to the email, and the OTP entry screen is shown.

*Given* the correct OTP is entered within TTL
*When* submitted
*Then* account is created, UTM/campaign params are captured and stored, and user is redirected to `/talent/wizard`.

*Given* an incorrect OTP is entered
*When* submitted
*Then* "Invalid OTP" error is shown; option to resend is provided.

*Given* the OTP has expired
*When* the talent submits
*Then* "OTP expired" error shown with a resend link.

*Given* the email is already registered
*When* signup is attempted
*Then* "Email already registered — please log in" is shown (no OTP sent).

**Edge Cases:**
- Invalid email format → inline validation blocks submission
- UTM params absent → store null; do not error
- User navigates back from OTP screen → OTP state cleared; not auto-resent
- Social account with same email as OTP account → merge or error? **Requires business decision.**

**Dependencies:** `POST /api/auth/register`, OTP email queue, UTM capture from query params

**Technical Notes:**
- `?new_talent=1` query param triggers a special onboarding flow — must be preserved through OAuth redirects
- OTP delivery is queue-based (not synchronous)

**Missing Tracking Events:**
- `talent_signup_started` ✅
- `talent_signup_completed` ✅
- `otp_resend_requested` ❌
- `otp_verification_failed` — `{ reason: 'invalid' | 'expired' }` ❌

**KPIs:** Signup completion rate, OTP resend rate, signup → wizard drop-off rate

---

### US-0202 — Social Login (Google / LinkedIn)

**Epic:** EP-02 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a new talent, I want to sign up using my LinkedIn or Google account to speed up registration.

**Acceptance Criteria:**

*Given* a talent clicks "Sign in with Google"
*When* the Firebase OAuth popup completes
*Then* account is created or linked and user is redirected to the correct wizard step (new: step 1; returning: last completed step).

*Given* the browser blocks the popup
*When* the popup fails
*Then* a redirect-based fallback is used automatically.

*Given* the social account email matches an existing OTP account
*When* login completes
*Then* accounts are linked silently, or the user is prompted with a merge option.

**Edge Cases:**
- `auth/popup-closed-by-user` → show "Login cancelled" with retry button; do not throw unhandled error
- LinkedIn token expires during flow → fallback to email signup with guidance

**Dependencies:** Firebase Auth (Google), LinkedIn OAuth, `POST /api/auth/social`

**Technical Notes:** Firebase popup + redirect fallback pattern is implemented. Retry mechanism for popup closure is confirmed in codebase.

**Missing Tracking Events:**
- `social_login_attempted` — `{ provider: 'google' | 'linkedin' }` ❌
- `social_login_success` ❌
- `social_login_failure` — `{ reason: string }` ❌

---

### US-0204 — Passwordless Login (OTP)

**Epic:** EP-02 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a returning user, I want to log in using an OTP sent to my email so I don't need a password.

**Acceptance Criteria:**

*Given* a user visits `/login` and enters their registered email
*When* submitted
*Then* an OTP is sent to that email.

*Given* the correct OTP is entered within TTL
*When* submitted
*Then* JWT token is set in Vuex, and user is redirected to saved `redirectPath` or default dashboard (talent → `/sq/talent/profile`; client → `/sq/client/matching`).

*Given* the OTP fails 3 times
*When* the third failure occurs
*Then* a cooldown message is shown; account is temporarily locked.

*Given* an unregistered email is entered
*When* submitted
*Then* "No account found" is shown — **do NOT confirm whether the email exists** (security).

**Edge Cases:**
- Deep-link redirect: user was on `/sq/talent/interview-requests` before session expired → post-login returns to that URL
- Multiple failed OTPs across different browsers → lockout is server-side (IP or account-level)

**Dependencies:** Backend OTP service, JWT token, Vuex auth store, `redirect` query param

**Technical Notes:**
- `beforeEach` guard in `src/routes/index.js` stores `to.fullPath` as `redirectPath`
- Auth token in Vuex memory only (not localStorage) — **intentional security design**

**Missing Tracking Events:**
- `login_attempted` ❌
- `login_success` — `{ user_type: 'talent' | 'client' }` ❌
- `login_failed` — `{ reason: 'wrong_otp' | 'expired_otp' | 'account_locked' }` ❌

---

### US-0206 — Session Management & Role-Based Routing

**Epic:** EP-02 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As an authenticated user, I want the system to maintain my session and route me correctly based on my account type.

**Acceptance Criteria:**

*Given* an unauthenticated user accesses a protected route
*When* the route guard fires
*Then* they are redirected to `/login?redirect=<original-path>`.

*Given* an authenticated talent tries to access a client-only route
*When* the guard evaluates `isTalent()`
*Then* they receive a 404 page (not a login redirect).

*Given* a JWT token expires
*When* the next API call returns 401
*Then* user is logged out and redirected to `/login` with current path saved.

**Edge Cases:**
- Admin user accessing portal routes → portal has no admin role; admin uses dashboard app separately
- Concurrent tabs: token invalidated in one tab does not immediately affect others (Vuex is per-tab — known behavior)

**Dependencies:** Vuex auth store, `isLoggedIn()`, `isTalent()`, `isClient()` route guards

---

---

# EPIC EP-03: Talent Onboarding Wizard

> **Context:** 5-step guided onboarding: CV Upload → Basic Info → Skills → Projects → Work Experience. Step tracked via `userStep` integer. Education/certifications/languages added post-wizard from profile page.

---

### US-0301 — Wizard Entry & Step Tracking

**Epic:** EP-03 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a new talent, I want to be guided through a profile setup wizard so my profile is complete and ready for client matching.

**Acceptance Criteria:**

*Given* a newly registered talent is authenticated and `userStep` < PROFILE constant (8)
*When* they navigate to any protected talent route
*Then* they are automatically redirected to `/talent/wizard` at their current incomplete step.

*Given* a talent completes all 5 steps
*When* Step 5 (Work Experience) is saved
*Then* a "Complete Profile" modal appears; on dismiss, talent is redirected to `/sq/talent/profile`.

*Given* a talent tries to navigate directly to a later step URL
*When* the step guard runs
*Then* they are redirected back to their last completed step.

*Given* a talent refreshes mid-wizard
*When* the page reloads
*Then* they resume from their last saved step (server-side `userStep`).

**Edge Cases:**
- `?new_talent=1` param must be preserved through OAuth redirects
- Talent who completed wizard navigating back to wizard URL → redirect to profile (do not re-enter wizard)
- CV parsing slow (Affinda) → step 1 completable with manual entry

**Dependencies:** `GET /api/user` (returns `userStep`), `PUT /api/users/:id/step`, `beforeEnter` route guards

**Technical Notes:**
- `userStep` values 1–7 = internal system steps; UI steps 1–5 do not map 1:1 to `userStep` integers
- PROFILE step constant = 8

**Missing Tracking Events:**
- `wizard_started` ✅
- `wizard_step_completed` — `{ step: 1|2|3|4|5, step_name: string }` ❌ (per step, not just overall)
- `wizard_completed` ✅
- `wizard_abandoned` — `{ last_step: number }` ❌

**KPIs:** Wizard completion rate, per-step drop-off rate, time-to-complete

---

### US-0302 — CV Upload & Auto-Parsing (Step 1)

**Epic:** EP-03 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a talent, I want to upload my CV so Squadio can automatically populate my profile and save me time.

**Acceptance Criteria:**

*Given* a talent uploads a PDF or DOCX file
*When* upload completes
*Then* Affinda parsing is triggered and extracted data is staged for review.

*Given* Affinda parsing completes
*When* the talent reviews results
*Then* they can accept or edit each field before applying to their profile.

*Given* Affinda is unavailable or returns low-confidence results
*When* parsing fails or confidence is low
*Then* the talent sees: "CV parsing is temporarily unavailable — please fill in your information manually." They can skip to Step 2 without CV.

**Edge Cases:**
- File > 10MB → reject before upload with size error
- Non-PDF/DOCX → reject with format error
- Duplicate CV upload → overwrite existing; do not create duplicate record
- Affinda timeout (no response in 30s) → fallback to manual entry with warning

**Dependencies:** AWS S3 (file storage), Affinda API, `AffindaService`, `POST /api/cv/upload`

**Technical Notes:** Admin can also trigger CV parsing at `/dashboard/talent/:id/parsing-cv`.

**Enhancement:** Add upload progress bar and 30s timeout with graceful fallback. Currently no timeout handling in frontend.

---

### US-0303 — Basic Information (Step 2)

**Epic:** EP-03 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a talent in the wizard, I want to enter my basic personal information, role, and availability preferences.

**Acceptance Criteria:**

*Given* a talent selects "Frontend" as their current role
*When* the role is saved
*Then* a "Frontend Language" conditional field appears.

*Given* a talent selects "Full Stack"
*When* the role is saved
*Then* both "Primary Language" and "Secondary Language" appear, each with years/months of experience inputs.

*Given* a talent enters a monthly salary below the minimum for their seniority level
*When* they try to proceed
*Then* a validation error shows the minimum allowed salary for their level.

*Given* a Saudi national talent enables Full-Time availability
*When* the GOSI threshold is met
*Then* a GOSI disclaimer is displayed and must be acknowledged before proceeding.

**Edge Cases:**
- Role changed after filling language fields → language fields reset (incompatible data cleared)
- Salary range: max $100,000; min differs by seniority (4+ years = senior, different minimum)
- Both FT and PT disabled → must have at least one availability type

**Dependencies:** Static content API (roles, languages, countries), `PUT /api/users/basic-info`

**Technical Notes:**
- GOSI disclaimer shown for `nationality === 'SA'` and `engagement_type === 'full_time'`
- **GAP:** GOSI disclaimer is front-end only — not enforced at API level
- **GAP:** Minimum salary validation is front-end only — can be bypassed via direct API call

**Enhancement Needed:** Move GOSI and minimum salary validation to backend API.

---

---

# EPIC EP-04: Talent Profile & Dashboard

---

### US-0401 — View My Profile

**Epic:** EP-04 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to view my complete profile so I know exactly how clients see me.

**Acceptance Criteria:**

*Given* an authenticated talent visits `/sq/talent/profile`
*When* the page loads
*Then* all profile sections are visible: personal info, bio, experience, education, certifications, skills, languages, projects, assessment scores, video interview results.

*Given* the talent has not taken any assessments
*When* the profile loads
*Then* the assessment section shows: "Take an assessment to showcase your skills" with a CTA prompt.

*Given* profile completion is below 100%
*When* the profile loads
*Then* a completion percentage indicator and list of missing fields is displayed.

**Edge Cases:**
- Talent with no experience/projects → sections show empty state with "Add" CTA
- Assessment with `allow_show = false` (admin-toggled off) → hidden from talent view
- Video interview score < 40% → shown in red; talent cannot hide it (transparency policy)
- Profile not yet admin-approved → show "Under Review" banner

**Dependencies:** `GET /api/user/profile`, `GET /api/assessments/my-results`, profile pre-fetch Vuex action

---

### US-0403 — Update Availability & Salary

**Epic:** EP-04 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a talent, I want to update my salary expectations and availability so clients see my current preferences.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/update-availability`
*When* they update FT or PT salary and save
*Then* values are persisted immediately and matching algorithm uses new values.

*Given* a talent is actively on a contract and changes their availability
*When* saved
*Then* a warning is shown: "You are currently on contract; changes may not affect your current engagement."

*Given* an admin triggers a Velents AI phone call to update a talent's availability
*When* the call is answered and processed
*Then* the talent's availability is updated in the system.

**Edge Cases:**
- Salary set to $0 → block with validation error
- Both FT and PT disabled → warn: "You must be available for at least one type"

**Dependencies:** `PUT /api/user/availability`, Velents AI call (admin-initiated via `VelentsCallJob`)

**Enhancement Needed:** Notify talent via in-app notification when their availability is updated by an AI call (currently silent).

---

---

# EPIC EP-05: Talent Assessments & Video Interviews

---

### US-0501 — Receive & Complete Assessment (Velents)

**Epic:** EP-05 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a talent, I want to take a skill assessment so I can demonstrate my expertise and improve my matching chances.

**Acceptance Criteria:**

*Given* an admin sends an assessment invitation via Velents
*When* the invitation is created
*Then* the talent receives an in-app notification with a direct link to the Velents assessment portal.

*Given* the talent completes the assessment
*When* Velents fires the results webhook
*Then* the score is synced to the talent profile within 5 minutes and the qualification flag is updated.

*Given* the Velents webhook fires a second time (retry)
*When* `VelentsResultWebhookJob` processes it
*Then* the result is idempotent — no duplicate record is created.

**Edge Cases:**
- Velents API unavailable when invitation sent → admin should see an error; do not silently fail
- Assessment completed but score updated later by Velents → webhook re-fires; system must UPDATE existing score, not duplicate
- Assessment invitation sent but talent never completes → no expiry handling currently (gap)

**Dependencies:** Velents API, webhook endpoint `POST /api/callback/velents`, `VelentsResultWebhookJob`

**Technical Notes:**
- **CRITICAL GAP:** Velents webhook has NO idempotency guard (unlike ClickUp + FAI.sa which store payloads in DB before processing)
- Qualification update: `UserAssessment.qualified` updated via `VelentsService.handleAssessmentResult()`

**TECHNICAL-DEBT:** Add `VelentsWebhook` model table (mirror of `ClickupWebhook`) to enable idempotent processing and audit trail.

---

### US-0503 — Video Interview (Velents)

**Epic:** EP-05 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to complete a video interview so clients can evaluate my communication and soft skills.

**Acceptance Criteria:**

*Given* a video interview invitation is sent by admin
*When* the talent completes the interview on Velents
*Then* the psychometric score and persona analysis are synced to the talent profile.

*Given* the score is synced
*When* an admin views `/dashboard/talent/:id/psychometric`
*Then* score is color-coded: green ≥80%, orange ≥60%, deep-orange ≥40%, red <40%.

*Given* a score is below 40%
*When* a client views the talent's profile
*Then* the score is shown (not hidden) — transparency over filtering.

**Edge Cases:**
- Multiple video interviews for same talent → each stored separately with role and date
- Velents report URL expires → show "Report unavailable" with admin contact prompt
- Score = null (interview started but not completed) → show "In Progress" status

**Dependencies:** Velents API, `VelentsVideoInterviewWebhookJob`, `VideoInterview` model

**Missing Tracking Events:**
- `assessment_report_viewed` — `{ viewer: 'client' | 'admin', talent_id }` ❌

---

---

# EPIC EP-06: Talent Interview Management

> **Context:** 10 interview states. Asymmetric slot counts: talent proposes 4 slots, client proposes 2 slots. Both are intentional business rules.

**Interview State Machine:**

| Status | Waiting On | Actions Available |
|---|---|---|
| `talent_pending` | Talent | Accept / Reject / Reschedule |
| `talent_pending_update` | Talent | Accept / Reject / Reschedule |
| `client_pending` | Client | Talent waits |
| `client_pending_update` | Client | Talent waits |
| `client_reschedule` | Talent | Confirm one of client's 2 slots |
| `talent_reschedule` | Client | Confirm one of talent's 4 slots |
| `scheduled` | — | Reschedule / Cancel |
| `completed` | — | View only |
| `talent_unavailable` | — | — |
| `canceled` | — | — |

---

### US-0601 — View Interview Requests

**Epic:** EP-06 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** Critical

**User Story:**
> As a talent, I want to see all my incoming interview requests so I can take action on each one.

**Acceptance Criteria:**

*Given* a talent has pending interview requests
*When* they visit `/sq/talent/interview-requests`
*Then* cards show: client name, role/position, color-coded status badge, interview date/time, action buttons.

*Given* a talent has no pending requests
*When* they navigate to the route
*Then* the interview-requests link is hidden from navigation (guard: `getTalentHasInterviewRequests`).

*Given* a talent has more than one page of requests
*When* they reach the bottom
*Then* "Load more" loads the next page.

**Edge Cases:**
- Status badge colors must be consistent: Red = `canceled`/`talent_unavailable`, Orange = `client_pending*`, Green = `scheduled`/`completed`, Blue = `talent_pending*`
- "Past interviews" tab: exists in UI code but is **intentionally hidden via `v-if`** — direct URL access must not expose interview data

**Technical Notes:** Route guard checks `getTalentHasInterviewRequests` from Vuex store populated on login.

**Enhancement Needed:** Expose past interviews tab — hiding history creates UX confusion. Either implement the feature fully or remove the dead code.

**Missing Tracking Events:**
- `interview_list_viewed` — `{ user_type: 'talent' }` ❌
- `interview_card_expanded` ❌

---

### US-0602 — Accept Interview

**Epic:** EP-06 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a talent, I want to accept an interview so the client knows I'll attend.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/confirm-interview/:id/accept`
*When* the page loads
*Then* a confirmation dialog shows: client info, engagement type, salary, interview date/time, with Accept + Cancel buttons.

*Given* the talent clicks Accept
*When* the API call succeeds
*Then* status → `scheduled`, `SendInterviewScheduledNotificationsJob` dispatched, client and admin notified.

*Given* the interview has already been accepted (double-tap / duplicate submission)
*When* the API is called
*Then* a 422 is returned and the UI shows "This interview has already been accepted."

*Given* the interview request has expired (status = `talent_unavailable`)
*When* the talent tries to accept
*Then* the UI shows "This interview request has expired."

**Edge Cases:**
- Accept attempted for wrong state (already `scheduled`) → backend must reject with clear error
- Notification failure → interview accepted but talent/client may not be notified; Sentry should capture

**Dependencies:** `POST /api/talent/selections/:id/accept`, `SendInterviewScheduledNotificationsJob`, `GoogleCalendarCreateEventJob`

**Missing Tracking Events:**
- `interview_accepted` — `{ selection_id, client_id, role }` ❌

---

### US-0603 — Reject / Cancel Interview (Talent)

**Epic:** EP-06 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a talent, I want to reject or cancel an interview I cannot attend, providing a reason.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/confirm-interview/:id/reject`
*When* the page loads
*Then* a cancellation dialog shows a required tag-based reason selector loaded from `/api/staticContent/selectionTags`.

*Given* the talent selects a reason and confirms
*When* the API call succeeds
*Then* status → `canceled`, `TalentSelectionCancelledByTalentNotificationOnSlackJob` dispatched, both parties notified.

*Given* no reason is selected
*When* the talent tries to confirm
*Then* a validation error appears: "Please select a cancellation reason."

*Given* the cancellation reason list fails to load
*When* the API call errors
*Then* a retry button is shown; cancellation is blocked until reasons load (no empty submissions allowed).

**Edge Cases:**
- Cancellation of already-`scheduled` interview → allowed; requires reason; triggers Google Calendar cancellation
- Interview already canceled → show "This interview has already been canceled"

**Dependencies:** `GET /api/staticContent/selectionTags`, `POST /api/talent/selections/:id/cancel`, Slack job, Google Calendar cancellation job

**Missing Tracking Events:**
- `interview_rejected` — `{ selection_id, reason_tag }` ❌

---

### US-0604 — Reschedule Interview — Talent Proposes 4 Slots

**Epic:** EP-06 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to propose new time slots when I cannot attend a scheduled interview, giving the client options to choose from.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/confirm-interview/:id/reschedule`
*When* the `ConfirmInterviewReschedule` component loads
*Then* the talent can propose exactly **4 alternative time slots** (each requires date + time).

*Given* all 4 slots are filled and the talent submits
*When* the API call succeeds
*Then*: status → `client_reschedule`; `TalentSelectionInterviewRescheduledByUserJob` dispatched; Google Calendar updated via `GoogleCalendarRescheduleEventJob`; Calendly meeting cancelled via `CancelCalendlyMeetingJob`; client receives notification.

*Given* the talent provides a slot in the past
*When* they try to submit
*Then* a validation error appears: "All proposed slots must be in the future."

*Given* the talent clicks "Cancel Reschedule" before submitting
*When* cancelled
*Then* no state change occurs; talent returns to interview list.

**Edge Cases:**
- Duplicate slot times submitted → validate uniqueness across all 4 slots
- Interview already in `client_reschedule` state → block: "Awaiting client to confirm your previous reschedule request"
- Client ignores reschedule for 72h → **no automatic escalation currently** (gap — see TD-04)
- UI label must clarify: "Offer 4 time slots to give your client flexibility" (document the asymmetry)

**Dependencies:** `POST /api/talent/selections/:id/reschedule`, `TalentSelectionInterviewRescheduledByUserJob`, `GoogleCalendarRescheduleEventJob`, `CancelCalendlyMeetingJob`

**Technical Notes:**
- Slot asymmetry is an **intentional business rule**: talent proposes 4 (more flexibility for client to pick from), client proposes 2 (talent has fewer to confirm)
- This must be clearly labeled in the UI to avoid UX confusion

**MISSING:** Escalation/reminder job when client does not confirm within 72h.

**Missing Tracking Events:**
- `interview_reschedule_proposed` — `{ initiated_by: 'talent', slot_count: 4 }` ❌

---

### US-0605 — Choose Initial Interview Slot

**Epic:** EP-06 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to select my preferred time slot when first responding to an interview invitation.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/choose-interview-slot/:id`
*When* the page loads
*Then* they see: client name/avatar, engagement type, salary for selected engagement type, available time slots, current status badge (color-coded).

*Given* the talent selects a slot and confirms
*When* the API succeeds
*Then* slot is confirmed and interview state advances to `client_pending`.

*Given* all available slots have expired
*When* the talent views the page
*Then* an error state is shown: "No available slots — please contact Squadio support."

*Given* the interview is not in `talent_pending` or `talent_pending_update`
*When* the talent visits the URL
*Then* they are redirected to the interview list with an informative message.

**Edge Cases:**
- Slot just taken by concurrent action → 409 response from API; show "This slot is no longer available, please choose another"

**Dependencies:** `GET /api/talent/selections/:id/slots`, `POST /api/talent/selections/:id/choose-slot`

---

---

# EPIC EP-06b: Talent Contract Renewal

---

### US-0610 — Review & Respond to Contract Renewal (Talent)

**Epic:** EP-06b | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to review and respond to contract renewal offers so I can decide whether to continue my engagement.

**Acceptance Criteria:**

*Given* a talent has pending renewals
*When* they visit `/sq/talent/contracts-renewal`
*Then* a list shows contracts with: engagement type, current salary, start/end dates, Accept and Reject actions.

*Given* the talent clicks Accept
*When* a confirmation modal is confirmed
*Then* renewal state → "Renewed"; client and admin notified.

*Given* the talent clicks Reject
*When* a reason is selected and submitted
*Then* renewal state → "Rejected by Talent"; all parties notified.

*Given* a talent has no pending renewals
*When* they try to access the route
*Then* they are guarded by `getTalentHasContractRenewal`; redirected to profile.

**Edge Cases:**
- Contract already renewed when talent responds → "This contract has already been renewed"
- No rejection reasons loaded → block rejection submission until reasons are available

**Dependencies:** `GET /api/talent/contracts/renewals`, `PUT /api/talent/contracts/:id/renew`, `PUT /api/talent/contracts/:id/reject-renewal`

**Missing Tracking Events:**
- `contract_renewal_accepted` — `{ contract_id, talent_id }` ❌
- `contract_renewal_rejected` — `{ contract_id, reason }` ❌

---

---

# EPIC EP-07: Client Onboarding Wizard

> **IMPORTANT:** The client wizard is **production feature-flagged** to 1 of 5 steps via `ID3_sitewide_rearranging_screens`. Steps 2–5 (About Project, Select Service, Technologies, Details) exist in code but are disabled. Clients define hiring needs post-signup via `/sq/client/edit-request`.

---

### US-0701 — Client Wizard (Simplified)

**Epic:** EP-07 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a new client, I want to complete a guided setup so Squadio understands my hiring needs.

**Acceptance Criteria:**

*Given* a new client completes registration
*When* redirected to `/client/wizard`
*Then* the wizard shows **1 active step: "Book a Meeting"** (steps 2–5 disabled via feature flag).

*Given* the client completes the booking step (Calendly embed)
*When* submitted
*Then* they are redirected to `/sq/client/matching?meeting_reserved=1`.

*Given* the client presses Back from Step 1
*When* navigated
*Then* they are redirected to `/client-signup`.

*Given* the Calendly embed fails to load
*When* the widget errors
*Then* a fallback shows a direct link to book via email/contact; client is not blocked.

*Given* `ID3_sitewide_rearranging_screens` is toggled ON
*When* a client enters the wizard
*Then* all 5 steps become active — **full regression test required**.

**Edge Cases:**
- Authenticated client (post-wizard) navigating back to `/client/wizard` → redirect to `/sq/client/matching`
- Meeting already booked: re-visiting wizard should not allow double-booking

**Dependencies:** Feature flag `ID3_sitewide_rearranging_screens`, Calendly embed, GTM/Twitter/Snapchat pixels on completion

**Technical Notes:**
- Steps 2–5 exist in code as `v-if`'d components — not deleted, just hidden
- **UX Gap:** Clients cannot self-describe hiring needs at signup; all captured via the booked meeting or later via `/sq/client/edit-request`

**Enhancement:** Re-enable wizard step 2 ("About Project") first to capture basic client intent before the meeting.

**Missing Tracking Events:**
- `client_wizard_step_completed` — `{ step: number }` ❌ (only completion fires)
- `calendly_booking_completed` — `{ source: 'wizard' }` ❌

---

---

# EPIC EP-08: Client Talent Matching & Discovery

---

### US-0801 — Browse Matched Talents

**Epic:** EP-08 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a client, I want to browse pre-matched qualified talents so I can find the right engineer for my role.

**Acceptance Criteria:**

*Given* a client visits `/sq/client/matching`
*When* the page loads
*Then* a list of matched talents is shown with a role/skill carousel. Applied filters display as removable chips with a total match count.

*Given* the client applies filters (industries, skills, availability, seniority, countries, languages)
*When* filters are applied
*Then* the talent list updates immediately.

*Given* no talents match the applied filters
*When* results are empty
*Then* "No talents found" is shown with a suggestion to broaden filters or adjust requirements.

*Given* the client accesses before completing wizard (step ≤ 5)
*When* the route guard fires
*Then* they are redirected to `/client/wizard`.

**Edge Cases:**
- Discount banner shown only when active promotion exists; hidden otherwise
- All roles cleared → show all talents or prompt to define position
- Network error during filter → maintain last successful list; show error toast

**Dependencies:** `GET /api/client/matching`, filter params, Vuex client project store

**Missing Tracking Events:**
- `matching_viewed` ❌
- `talent_card_clicked` — `{ talent_id, position }` ❌
- `filter_applied` — `{ filter_type, value }` ❌

**KPIs:** Talents viewed per session, filter usage rate, interview request rate from matching

---

### US-0802 — View Talent Profile (Client View)

**Epic:** EP-08 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a client, I want to view a talent's full profile to decide whether to request an interview.

**Acceptance Criteria:**

*Given* a client clicks on a talent card
*When* navigated to `/sq/client/talent-profile/:id`
*Then* the profile shows: bio, experience, education, skills, assessments (with `allow_show = true`), video interview score.

*Given* the nomination for this talent has expired
*When* the URL is accessed
*Then* the message shown is: "Nomination has been Expired, please contact an account manager" — not a generic 404.

*Given* the client has no valid nomination for this talent
*When* they access the profile
*Then* a 403/404 is returned; profile data is NOT accessible.

**Edge Cases:**
- Assessment with `allow_show = false` → must NOT appear (admin-controlled visibility)
- Video score < 40% → shown in red, not hidden (transparency policy)
- Profile data pre-fetched via Vuex → ensure cache invalidation on nomination expiry

**Dependencies:** `GET /api/client/talent/:id/profile`, nomination validity check, `allow_show` flag on `UserAssessment`

---

### US-0806 — Edit Hiring Requirements

**Epic:** EP-08 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to update my hiring requirements so my matched talent list stays accurate.

**Acceptance Criteria:**

*Given* a client visits `/sq/client/edit-request`
*When* the form loads
*Then* all current positions are shown with: role, count, primary language + experience, skills, availability, salary range, industry, seniority, spoken languages, preferred countries.

*Given* the client selects Full Stack role
*When* saved
*Then* both Primary Language and Secondary Language fields appear with separate experience inputs.

*Given* the client saves without changes
*When* the submit is attempted
*Then* no API call is made (diff-check before submission).

**Edge Cases:**
- All positions removed → warn: "You must have at least one open position"
- Salary range: min > max → validation error
- Changes saved while active nomination exists → admin should be notified that requirements changed

**Dependencies:** `PUT /api/client/requirements`, static content API (roles, skills, languages)

---

---

# EPIC EP-09: Client Interview Management

---

### US-0904 — Reschedule Interview — Client Proposes 2 Slots

**Epic:** EP-09 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to reschedule a confirmed interview by proposing 2 alternative time slots for the talent to confirm.

**Acceptance Criteria:**

*Given* a client clicks "Reschedule" on an interview card
*When* the form opens
*Then* they can propose exactly **2 alternative time slots** (the talent will confirm one).

*Given* the client submits the 2 slots
*When* the API call succeeds
*Then*: status → `talent_reschedule`; `GoogleCalendarRescheduleEventJob` dispatched; Calendly booking cancelled if applicable; talent receives notification.

*Given* fewer than 2 slots are provided
*When* the client tries to submit
*Then* validation error: "Please provide 2 alternative time slots."

*Given* the interview is already in `talent_reschedule` state
*When* the client tries to reschedule again
*Then* they are blocked: "Awaiting talent to confirm your previous reschedule request."

**Edge Cases:**
- Slots proposed in the past → validate all slots are future (≥1h from now)
- Talent ignores reschedule for 48h → **no automatic escalation** (gap — TD-04)
- Calendly booking cancellation fails → log error; calendar job retried independently

**Dependencies:** `POST /api/client/selections/:id/reschedule`, `GoogleCalendarRescheduleEventJob`, `CancelCalendlyMeetingJob`

**Technical Notes:** Client proposes 2 slots (talent has fewer choices), talent proposes 4 (client has more choices) — intentional, document in UI labels.

**MISSING:** Escalation/reminder when talent does not confirm within 48h.

**Missing Tracking Events:**
- `interview_reschedule_proposed` — `{ initiated_by: 'client', slot_count: 2 }` ❌

---

### US-0906 — Cancel Interview (Client)

**Epic:** EP-09 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to cancel an interview I can no longer attend.

**Acceptance Criteria:**

*Given* a client clicks "Cancel" on an interview card
*When* the confirmation modal appears
*Then* they must select a cancellation reason (tag-based) before confirming.

*Given* the client confirms
*When* the API call succeeds
*Then*: status → `canceled`; `TalentSelectionCancelMeetingJob` dispatched; Slack alert sent; both parties notified; Google Calendar and Calendly events cancelled.

*Given* the cancellation reason list fails to load
*When* the API errors
*Then* cancellation is blocked; retry button shown.

**Edge Cases:**
- Interview already canceled → idempotent response; show "Already canceled"
- Cancellation of interview in `talent_reschedule` state → allowed; resets rescheduling flow

**Dependencies:** `POST /api/client/selections/:id/cancel`, static tags API, Slack job, `GoogleCalendarDeleteEventJob`, `CancelCalendlyMeetingJob`

---

### US-0907 — Post-Interview Feedback (Client Accepts / Rejects Talent)

**Epic:** EP-09 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to accept or reject a talent after an interview so the hiring process can advance or close.

**Acceptance Criteria:**

*Given* a client visits `/sq/client/feedback-form?action=accepted&selection=:id`
*When* the form loads
*Then* the feedback form shows the talent's name and the decision pre-filled from the `action` query param.

*Given* the client submits feedback
*When* the API call succeeds
*Then* `TalentSelection.status` is updated, `TalentSelectionClientFeedbackJob` dispatched, internal Slack notification sent.

*Given* the `selection` query param is missing
*When* the page loads
*Then* an error is shown: "Invalid feedback link — please use the link from your interview confirmation email."

**Edge Cases:**
- Feedback already submitted → "Feedback already recorded for this interview"
- `action` param is invalid → redirect to interview list

**Dependencies:** `POST /api/client/selections/:id/feedback`, `TalentSelectionClientFeedbackJob`

**Missing Tracking Events:**
- `interview_feedback_submitted` — `{ decision: 'accepted' | 'rejected', selection_id }` ❌

**KPIs:** Interview-to-offer conversion rate, rejection reason distribution

---

---

# EPIC EP-10: Client Contract & Payment Management

---

### US-1002 — Invoice Payment via Noon Payments

**Epic:** EP-10 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** Critical

**User Story:**
> As a client, I want to pay an invoice online via Noon Payments so I can settle my balance quickly.

**Acceptance Criteria:**

*Given* a client visits `/invoices/:id`
*When* the page loads
*Then* the Noon Payments gateway is embedded with the correct invoice amount.

*Given* the payment completes successfully
*When* Noon Payments fires the callback
*Then*: `invoice.paid_at` is set; FAI.sa invoice sync is triggered (Saudi clients); ZATCA-compliant PDF (AR + EN) is available for download.

*Given* the payment fails
*When* Noon Payments returns an error
*Then* a clear error message is shown with a retry option; invoice remains unpaid.

*Given* the invoice is already paid
*When* the client visits the payment page
*Then* "Invoice already paid" is shown with payment date; double-payment is not possible.

**Edge Cases:**
- FAI.sa sync fails after payment → invoice is paid but no PDF; admin must re-trigger sync (current manual gap — see TD-12)
- Noon webhook arrives before redirect → payment state must be idempotent (confirm webhook deduplication exists)
- Saudi client vs international: Saudi → FAI.sa invoice; international → Xero invoice

**Dependencies:** Noon Payments SDK, `FaiService::syncInvoicePdf()`, Xero (international), `Invoice` model

**Technical Notes:**
- **GAP:** FAI.sa sync is NOT automatically triggered on Noon payment callback — requires manual `php artisan fai:sync-invoices` (TD-12)

**MISSING:** Auto-trigger FAI.sa sync in Noon payment callback handler.

**Missing Tracking Events:**
- `invoice_payment_initiated` ❌
- `invoice_payment_success` ❌
- `invoice_payment_failed` — `{ error_code: string }` ❌

---

### US-1001 — Contract Renewal Management (Client)

**Epic:** EP-10 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to manage contract renewals clearly so I can extend or end talent engagements.

**Acceptance Criteria:**

*Given* a client visits `/sq/client/contracts-renewal`
*When* the page loads
*Then* 4 tabs are shown: **Needs Renewal** | **In Progress** | **Renewed** | **Rejected** — each with a count badge.

*Given* the client accepts a renewal
*When* confirmed
*Then* state → "Pending talent action"; talent must also accept.

*Given* the client rejects a renewal
*When* a reason is provided and submitted
*Then* state → "Rejected by Client"; talent and admin notified.

*Given* the client bulk-selects and renews all
*When* confirmed
*Then* all selected contracts are updated in a single batch API call.

**Edge Cases:**
- Auto-renewal contracts → show "Auto-renewing" badge; client can still explicitly reject
- Tab count badges must reflect real-time state (stale counts confuse ops team)
- No contracts in a tab → show empty state message

**Dependencies:** `GET /api/client/contracts/renewals`, `PUT /api/client/contracts/bulk-renew`, `PUT /api/client/contracts/bulk-reject`

---

---

# EPIC EP-11: Admin Talent Management

---

### US-1101 — Talent List, Search & Filters

**Epic:** EP-11 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As an admin, I want to view, search, and filter all registered talents so I can manage the talent pipeline efficiently.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talents-list`
*When* the page loads
*Then* a paginated table (8 per page) shows: SN, name/email, register date, registration type, phone verified, salary, role/skills, hiring status, qualified status, contacted toggle.

*Given* the admin applies multiple filters
*When* filters are combined
*Then* results update and filter state persists during the current session.

*Given* the admin searches by name/email
*When* typing
*Then* results filter with 300ms debounce — no full page reload.

*Given* the admin exports to CSV
*When* the export is initiated
*Then* it runs asynchronously and is sent to the admin's email; a toast confirms "Export initiated."

**Edge Cases:**
- Filter state is lost on page refresh → **known UX gap** (see TD-09)
- CSV export with 10,000+ records → must be async (confirmed — email delivery)

**Enhancement:** Persist filter state in URL query params for bookmarking and sharing.

**Dependencies:** `GET /dashboard/api/talents`, filter params, CSV export async job

---

### US-1106 — Qualify / Unqualify Talent

**Epic:** EP-11 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As an admin, I want to qualify or unqualify a talent for specific roles so client matching reflects the correct talent tier.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talent/:id/qualifications`
*When* assessments are listed
*Then* each shows a Qualified toggle and multi-select for bulk actions ("Qualify Selections" / "UnQualify Selections").

*Given* an admin tries to unqualify a talent who passed the exam
*When* they trigger "UnQualify"
*Then* the action is **blocked at both UI AND API level** with message: "You cannot unqualify a talent who passed an exam."

*Given* `allow_qualification = false` on an assessment
*When* the admin views it
*Then* the qualification toggle is disabled with a tooltip explaining the restriction.

**Edge Cases:**
- **CRITICAL GAP:** "Cannot UnQualify Passed Exam" is currently UI-only — a direct API call bypasses this rule

**Technical Notes:** Business rule must be enforced in `UserAssessmentService` on the backend, not only in the Vue component.

**MISSING (Backend):** Add server-side validation to reject unqualification of talent with exam pass status.

---

### US-1108 — CV Parsing (Admin-Initiated)

**Epic:** EP-11 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to parse a talent's uploaded CV to auto-populate their profile without manual data entry.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talent/:id/parsing-cv`
*When* they upload a CV
*Then* Affinda parsing is triggered and results are previewed field-by-field.

*Given* the admin reviews parsed results
*When* they click "Apply to Profile"
*Then* a confirmation modal is shown; upon confirm, extracted data overwrites existing profile fields.

*Given* Affinda is unavailable
*When* parsing fails
*Then* a graceful error is shown with option to fill fields manually.

**Edge Cases:**
- Low-confidence Affinda fields → highlighted in yellow for admin review
- Parsing overwrites existing data → confirmation modal required

**Dependencies:** Affinda API, `AffindaService`, `POST /dashboard/api/talent/:id/parse-cv`

---

---

# EPIC EP-12: Admin Client Management

---

### US-1204 — Client Profile (Admin View)

**Epic:** EP-12 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As an admin, I want to view a client's full profile and project details to manage their hiring pipeline.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/client/:id`
*When* the page loads
*Then* the sidebar shows: email, mobile, meeting date/link, squad request date, deal owner, account manager, rec. consultant, ClickUp URL, renewal type toggle (Auto/Manual), Noon Payments toggle.

*Given* the client has multiple squads
*When* the admin views the profile
*Then* a project selector is shown to switch between squads.

*Given* the admin toggles Renewal Type (Auto/Manual)
*When* the toggle is activated
*Then* a confirmation dialog is shown before the change is saved (billing impact action).

**Edge Cases:**
- ClickUp URL missing → show "No ClickUp task linked" with link to create one
- Noon Payments toggle disabled → invoices cannot be paid online; confirmation required

**Enhancement:** Add audit log for changes to renewal type and Noon Payments toggle (financial impact actions).

---

---

# EPIC EP-13: Admin Contract Management

---

### US-1303 — Contract Renewal Actions (Admin)

**Epic:** EP-13 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As an admin, I want to manage contract renewal actions so I can oversee the full contract lifecycle.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/contract/:id`
*When* the page loads
*Then* available actions based on current state are shown: Raise Request, Renew Contract, Early Renew, Confirm Renewal State, Update Contract.

*Given* the admin clicks "Raise Request" on an eligible contract
*When* confirmed
*Then* the renewal cycle begins; both client and talent are notified.

*Given* the admin tries to Raise Request on a terminated contract
*When* the action is triggered
*Then* the API rejects with a clear error; the action is not allowed.

**Edge Cases:**
- "Early Renew" before current contract end date → warn of proration implications
- Contract already in renewal cycle → "Raise Request" disabled with tooltip

**Dependencies:** `PUT /dashboard/api/contracts/:id/raise`, `PUT /dashboard/api/contracts/:id/renew`, contract state machine

---

---

# EPIC EP-14: Admin AI Monitoring

---

### US-1401 — AI Interview Monitoring Dashboard

**Epic:** EP-14 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** Medium

**User Story:**
> As an admin, I want to monitor AI-conducted interview sessions to catch violations and ensure quality.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/ai-bot-response`
*When* the page loads
*Then* KPI cards show: Interviews Conducted, Completed, No Shows (client/talent/unknown), Bot Issues & Violations.

*Given* a violation is detected (interview not updated within 5 hours)
*When* it appears
*Then* a "Violated" badge is shown on the row with the bot's last update timestamp.

**Edge Cases:**
- Violation window (5h) must use UTC consistently — not admin browser time
- High violation count → admin currently has no automated alert

**Enhancement:** Add automated Slack alert when violation count exceeds configurable threshold.

---

---

# EPIC EP-15: Notifications & Communications

---

### US-1501 — In-App & Push Notifications

**Epic:** EP-15 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a user, I want to receive in-app notifications for key events so I stay informed without checking email.

**Acceptance Criteria:**

*Given* a talent receives a new nomination or interview request
*When* the backend fires the notification
*Then* an FCM push notification is sent and the in-app notification center shows an unread badge.

*Given* a user clicks a notification
*When* navigated
*Then* they are taken directly to the relevant entity (e.g., interview detail page).

*Given* an FCM token has expired
*When* the user logs in
*Then* the token is re-registered automatically.

**Edge Cases:**
- Notification for a deleted entity (expired nomination) → clicking shows appropriate error state
- User with multiple browser tabs → Pusher/Socket.io handles multi-tab; same notification appears in all

**Enhancement Needed:** Build notification preferences UI — backend supports per-type preferences but no UI exists.

---

### US-1502 — Slack Internal Notifications

**Epic:** EP-15 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a Squadio ops team member, I want key platform events posted to Slack automatically so I can respond quickly.

**Acceptance Criteria:**

*Given* a client accepts a talent (feedback = accepted)
*When* `TalentSelectionClientFeedbackJob` fires
*Then* a Slack message is posted to the hiring channel: talent name, client name, role, decision.

*Given* Slack API rate limit is hit
*When* the job tries to post
*Then* it retries with exponential backoff (confirm retry policy in job configuration).

*Given* the Slack job fails after all retries
*When* the job ends
*Then* the failure is captured in Sentry and an alert is raised.

**Edge Cases:**
- Wrong channel ID configured → job fails silently currently (gap — see TD-11)

**Enhancement:** Add dead-letter queue for failed Slack notifications + Sentry capture to prevent silent failures.

---

---

# EPIC EP-16: ClickUp Synchronization

> **Context:** ClickUp is Squadio's internal pipeline management tool. Bidirectional sync: 14+ jobs outbound, inbound via webhook. Idempotency implemented for inbound via `ClickupWebhook` table.

---

### US-1601 — Outbound Talent Sync to ClickUp

**Epic:** EP-16 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio ops team member, I want every talent entity automatically synced to ClickUp so I can manage the pipeline without manual data entry.

**Acceptance Criteria:**

*Given* a new talent registers
*When* the talent is saved
*Then* a ClickUp task is created via `ClickupSyncJob` within 60 seconds.

*Given* a talent profile is updated
*When* changes are saved
*Then* the corresponding ClickUp task is updated.

*Given* duplicate ClickUp tasks exist for the same talent
*When* `ClickupFixCandidateDuplicateJob` runs
*Then* duplicates are merged or removed automatically.

*Given* a talent is deleted from Squadio
*When* the deletion is confirmed
*Then* the corresponding ClickUp task is deleted via `ClickupTaskDeleteJob`.

**Edge Cases:**
- ClickUp API rate limit → jobs retry with exponential backoff (confirm retry configuration)
- ClickUp API unavailable → job fails; add Sentry capture
- ClickUp task ID not returned on creation → store null; do not retry infinitely

**Dependencies:** ClickUp API, `ClickupSyncJob`, `ClickupSyncUserIdJob`, `ClickupTaskTagJob`, `ClickupFixCandidateDuplicateJob`, `ClickupTaskDeleteJob`

**Enhancement:** Add sync health dashboard for ops team showing last sync time and failure count per entity type.

---

### US-1602 — Inbound Sync from ClickUp

**Epic:** EP-16 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio ops team member, I want changes made in ClickUp to flow back into Squadio automatically.

**Acceptance Criteria:**

*Given* an ops team member changes task status in ClickUp
*When* ClickUp fires a webhook to `POST /api/callback/clickup`
*Then* the payload is stored in `ClickupWebhook` table before processing (idempotency).

*Given* `ClickupEventProcessJob` processes the event
*When* it runs
*Then* the corresponding Squadio entity is updated.

*Given* a webhook with an invalid signature arrives
*When* `AuthenticateClickupWebhook` middleware validates
*Then* the request is rejected with 401.

**Edge Cases:**
- Duplicate webhook (ClickUp retry) → idempotency via `is_processed` flag (implemented — confirm)
- Unknown event type → log and skip; do not crash the job
- Webhook for deleted Squadio entity → handle gracefully via soft-delete check

**Dependencies:** `ClickupWebhook` model, `ClickupEventProcessJob`, `AuthenticateClickupWebhook` middleware

---

---

# EPIC EP-17: FAI.sa Invoice Integration (ZATCA Compliance)

> **Context:** FAI.sa is Saudi Arabia's ZATCA-compliant e-invoicing platform. Squadio uses it for all Saudi client invoices. Invoice matching uses client email + date window (±15 days) + amount tolerance (±0.5 SAR). Current state: matching is a manual artisan command — not automated.

---

### US-FAI01 — Automated Invoice Matching (FAI.sa → Local)

**Epic:** EP-20 | **Category:** `MISSING` | **Priority:** Critical

**User Story:**
> As a Squadio finance team member, I want FAI.sa invoices to be automatically matched to local invoices so ZATCA compliance is maintained without manual intervention.

**Acceptance Criteria:**

*Given* a new Saudi client invoice is created in Squadio
*When* the invoice is saved
*Then* a background job is queued to match it against FAI.sa invoices within 1 hour (or at next scheduled cron run).

*Given* FAI.sa sends an `invoice.published` webhook
*When* `FaiWebhookProcessJob` processes it
*Then* the local invoice is matched and `fai_invoice_id` is populated if found.

*Given* a matching attempt fails (no local invoice found)
*When* all matching strategies are exhausted
*Then* a Slack/email alert is sent to the finance team with the FAI.sa invoice details and diagnostic information.

**Edge Cases:**
- ±0.5 SAR tolerance: invoices differing by exactly 0.5 → matched; >0.5 → not matched (document threshold)
- 15-day date window: FAI.sa invoice dated 14 days before local → matched; 16 days → not matched
- Return/credit invoices (`is_return = true`) → always skipped (by design)
- **Ambiguous multi-match:** Two local invoices within date window + amount tolerance → currently picks first match silently; should flag for manual review
- Email not resolved from FAI.sa invoice → `No Match` with diagnostic note

**Dependencies:** `FaiService::matchFaiInvoiceToLocal()`, `FaiWebhookProcessJob`, `php artisan fai:sync-invoices`, scheduled cron

**Technical Notes:**
- `fai:export-invoices` command produces diagnostic Excel with match status (Found / Matched / No Match / Skipped)
- `diagnoseNoMatch()` in `FaiExportInvoicesCommand` provides detailed mismatch reasons (wrong month, amount diff, date window)
- **CURRENT STATE:** No cron schedule found — manual command only

**MISSING:** Cron job to run `fai:sync-invoices` automatically (e.g., daily at midnight).
**MISSING:** Slack/email alert when matching fails.
**TECHNICAL-DEBT:** Ambiguous multi-match not handled — add flag-for-review logic.

---

### US-FAI02 — ZATCA Invoice PDF Generation

**Epic:** EP-20 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a Saudi client, I want to receive a ZATCA-compliant invoice PDF in Arabic and English so I can use it for tax compliance.

**Acceptance Criteria:**

*Given* a FAI.sa invoice is matched to a local invoice
*When* `syncInvoicePdf()` is called
*Then* the PDF is fetched from FAI.sa and stored (S3), accessible to the client.

*Given* a client downloads their invoice
*When* they choose language
*Then* both Arabic (AR) and English (EN) PDF versions are available.

*Given* the PDF fetch fails (FAI.sa API error)
*When* the error occurs
*Then* the job retries 3 times; if all fail, the finance team is alerted.

**Edge Cases:**
- Incorrect locale PDF served → validate locale before serving
- PDF unavailable for international (non-Saudi) client → show Xero invoice instead

**Dependencies:** `FaiService::syncInvoicePdf()`, S3 storage, FAI.sa API

---

---

---

# EPIC EP-18: Client Stakeholders

> **Context:** A client squad (ClientProject) can have multiple client users associated with it. The **primary** client is the account owner; **secondary** clients are **stakeholders** — additional company contacts who can view and participate in hiring decisions. Stakeholders are full `Client` records (type = 'client') attached to the project via the `clients_projects` pivot table with `project_relation = 'secondary'`. They receive a welcome email and can log in to the portal.
>
> **Source files:** `app/Services/StakeholderService.php`, `app/Http/Controllers/Api/StakeholderController.php`, `app/Models/Pivots/ClientProjectPivot.php`, `app/Events/StakeholderCreatedEvent.php`

---

### Stakeholder Model Overview

| Field | Detail |
|---|---|
| **Entity** | `Client` model (extends `User`) — no separate Stakeholder model |
| **Pivot table** | `clients_projects` — `project_relation`: `primary` \| `secondary` |
| **Primary client** | `ClientProject->owners()` — `project_relation = 'primary'` |
| **Stakeholder** | `ClientProject->stakeholders()` — `project_relation = 'secondary'` |
| **Can log in?** | Yes — stakeholder is a full Client user with email + portal access |
| **Welcome email** | `WelcomeStakeholderEmail` notification sent on creation |
| **Stale cleanup** | `CleanStaleStakeholdersCommand` removes unverified/inactive stakeholders |

---

### US-1801 — Add Stakeholder to a Client Project

**Epic:** EP-18 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As an admin, I want to add a stakeholder (secondary contact) to a client project so that additional people from the client's company can access and participate in the hiring process.

**Acceptance Criteria:**

*Given* an admin visits a client project page
*When* they submit `POST /api/client-projects/{clientProject}/stakeholders` with name, email, and phone
*Then* a new `Client` user record is created (type = 'client'), attached to the project via pivot with `project_relation = 'secondary'`, and a `StakeholderCreatedEvent` fires.

*Given* `StakeholderCreatedListener` handles the event
*When* it processes
*Then* a `WelcomeStakeholderEmail` is sent to the stakeholder with login instructions.

*Given* the stakeholder's email already exists in the system
*When* the store request is processed
*Then* the existing client record is attached to the project as secondary (no duplicate user created).

*Given* an admin lists stakeholders
*When* `GET /api/client-projects/{clientProject}/stakeholders` is called
*Then* all secondary clients for the project are returned.

*Given* an admin deletes a stakeholder
*When* `DELETE /api/client-projects/{clientProject}/stakeholders/{stakeholder}` is called
*Then* the pivot record is removed (`project_relation = 'secondary'` entry deleted); the Client user record is NOT deleted.

**Edge Cases:**
- Primary client's email added as stakeholder → block: "This user is the project owner"
- Stakeholder added to multiple projects → same Client record, multiple pivot rows (different projects)
- Stakeholder email is an existing Talent → block: user type mismatch
- Stale stakeholders (never logged in after welcome email) → `CleanStaleStakeholdersCommand` removes them after a defined period
- Stakeholder removed but has open nominations/interviews → warn admin before removing access

**API Endpoints:**
```
GET    /api/client-projects/{clientProject}/stakeholders
POST   /api/client-projects/{clientProject}/stakeholders
PUT    /api/client-projects/{clientProject}/stakeholders/{stakeholder}
DELETE /api/client-projects/{clientProject}/stakeholders/{stakeholder}
```

**Dependencies:**
- `app/Services/StakeholderService.php` — `createProjectStakeholder()`
- `app/Events/StakeholderCreatedEvent.php` + `StakeholderCreatedListener.php`
- `app/Notifications/WelcomeStakeholderEmail.php`
- `app/Console/Commands/CleanStaleStakeholdersCommand.php`
- `clients_projects` pivot table (`project_relation` column)

**Technical Notes:**
- Stakeholders share the same auth flow as primary clients (OTP login, Google OAuth)
- A stakeholder can be primary on one project and secondary on another
- `ClientProject->clients()` returns ALL associated clients (primary + secondary combined)

**Missing Tracking Events:**
- `stakeholder_added` — `{ project_id, stakeholder_email }` ❌
- `stakeholder_removed` — `{ project_id }` ❌
- `stakeholder_first_login` — `{ project_id }` ❌

**MISSING:** No admin UI confirmed in the FE Dashboard for managing stakeholders — investigate whether this is admin-only API or also exposed in client portal self-service.

---

### US-1802 — Stakeholder Portal Access

**Epic:** EP-18 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As a stakeholder, I want to log into the Squadio client portal to review matched talents and interview progress for my project.

**Acceptance Criteria:**

*Given* a stakeholder receives a welcome email
*When* they click the login link
*Then* they can authenticate via OTP login with their registered email.

*Given* the stakeholder is logged in
*When* they navigate the portal
*Then* they see the project's talent matching pool, nominations, and interview status — same view as the primary client.

*Given* a stakeholder is associated with multiple projects
*When* they log in
*Then* they can switch between projects they are secondary on.

**Edge Cases:**
- Stakeholder removed from project while logged in → next page load returns 403; session invalidated for that project
- Stakeholder emails shared by two people (corporate shared inbox) → not supported; each stakeholder needs a unique email

**Dependencies:** OTP auth service, `ClientProject->stakeholders()` relationship, portal client route guards


# EPIC EP-19: Nomination Flow

> **Context:** Nominations are Squadio's mechanism for formally presenting a talent to a client for a specific position. Nominations are **admin-created only** (not self-service by talent or client). They have a defined start/end date window and a 6-status lifecycle. Max 5 active nominations per talent at any time. Zendesk tickets are optionally linked to nominations for communication tracking.
>
> **Source files:** `app/Models/TalentNomination.php`, `app/Services/TalentNominateService.php`, `app/Enums/TalentNominationStatus.php`, `app/Console/Commands/NominationExpirationCommand.php`

---

### Nomination Lifecycle

```
Admin nominates talent to client project
        ↓ (start_date > today)
    [Future] ← NominationCheckFutureCommand (daily cron)
        ↓ (start_date <= today)
    [Nominated] ← talent visible in client's nomination tab
        ↓
    ┌───────────────────────────────┐
    │                               │
[InterviewRequested]         [NotInterested]
  (client requests interview)   (talent declines)
    │
    ↓
[Expired] ← NominationExpirationCommand (daily cron, end_date passed)
[Canceled] ← admin manually cancels
```

**Status Definitions:**

| Status | Meaning | Who Triggers |
|---|---|---|
| `Future` | Nomination scheduled; start_date is in the future | Admin |
| `Nominated` | Active window — client can view talent | Cron (NominationCheckFutureCommand) |
| `InterviewRequested` | Client has requested an interview | Client action |
| `NotInterested` | Talent declined the nomination | Talent / Admin |
| `Expired` | End date passed; nomination window closed | Cron (NominationExpirationCommand) |
| `Canceled` | Manually terminated | Admin |

---

### US-1901 — Admin Creates a Nomination

**Epic:** EP-19 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As an admin, I want to nominate a talent to a client project so the client can review and decide to request an interview.

**Acceptance Criteria:**

*Given* an admin visits a client project in the dashboard
*When* they create a nomination with: talent, role, start_date, end_date, FT margin, PT margin, FT salary, PT salary, experience_years
*Then* a `TalentNomination` record is created with status `Future` (if start_date > today) or `Nominated` (if start_date = today).

*Given* the nominated talent already has 5 active nominations
*When* the admin tries to nominate
*Then* the action is blocked with: "This talent already has the maximum of 5 active nominations."

*Given* the nomination start_date arrives
*When* `NominationCheckFutureCommand` runs (daily)
*Then* status changes from `Future` → `Nominated`; client is notified that a new talent is available.

*Given* the nomination end_date passes
*When* `NominationExpirationCommand` runs (daily)
*Then* status → `Expired`; any active selections (interviews) approaching expiry are auto-cancelled.

**Edge Cases:**
- Start_date = today → create as `Nominated` directly (no `Future` state needed)
- End_date before start_date → validation error
- Talent already nominated to the same project with active status → block duplicate nomination
- Admin nominates talent already on active contract with this client → warn but allow (re-nomination for renewal/different role)

**Dependencies:**
- `POST /api/client/nomination/{talent}` — create nomination
- `app/Services/TalentNominateService.php` — `nominateToClient()`, `MAX_NOMINATIONS = 5`
- `app/Console/Commands/NominationCheckFutureCommand.php` — activates Future nominations
- `app/Console/Commands/NominationExpirationCommand.php` — expires past-end-date nominations
- ClickUp sync jobs (nomination creates/updates ClickUp task)

**Technical Notes:**
- `nominated_by` FK records which admin created the nomination
- `last_action_by` FK tracks who last modified it
- `extras` JSON column stores: `ticket_id` (Zendesk), `comments` array
- `TalentNominationHistory` model tracks all status changes for audit trail
- `TalentNominationInfo` model provides computed info DTO for client portal view
- Respondent emails for notifications pulled from project: rec_consultant → deal_owner → account_manager → ops@squadio.com (fallback chain)

**Missing Tracking Events:**
- `nomination_created` — `{ talent_id, client_id, project_id, role }` ❌
- `nomination_activated` — `{ nomination_id }` ❌ (Future → Nominated)
- `nomination_expired` — `{ nomination_id, days_active: number }` ❌

---

### US-1902 — Client Views Nominated Talents

**Epic:** EP-19 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a client, I want to see the talents Squadio has nominated specifically for my positions so I can review curated recommendations.

**Acceptance Criteria:**

*Given* a client has active nominations (`status = Nominated`)
*When* they visit `/sq/client/nomination`
*Then* a talent card list is shown, filterable by role carousel, each card showing: talent name/avatar, role, nomination status, salary, inquiry status.

*Given* a nomination has status `Expired`
*When* shown in the list
*Then* the card is visually distinguished (greyed out / "Expired" badge); talent profile is not accessible.

*Given* the client has no active nominations
*When* they navigate to the nomination route
*Then* the route is guarded by `getClientNominationState`; the link is hidden from navigation.

*Given* the client opens a nominated talent's profile
*When* navigated to `/sq/client/talent-profile/:id`
*Then* the full talent profile is accessible for the duration of the nomination window.

*Given* a nomination status is `NotInterested`
*When* shown in the list
*Then* a "Not Interested" label is displayed; the client understands the talent declined.

**Edge Cases:**
- Client opens profile after nomination expires → "Nomination has been Expired, please contact an account manager" (not generic 404)
- Nomination email opened tracking (`email_is_opened = true`) → set when client opens the nomination email (webhook or pixel tracking)
- Multiple roles → role carousel lets client switch and see nominations per role

**Dependencies:**
- `GET /api/talent-nominations` — list nominations for client
- `GET /api/talent-nominations/info` — nomination info DTO
- `getClientNominationState` Vuex getter (portal)
- `app/Models/TalentNominationInfo.php`

**Missing Tracking Events:**
- `nomination_viewed_by_client` — `{ nomination_id, talent_id }` ❌
- `nomination_email_opened` — `{ nomination_id }` ❌ (email_is_opened field exists but tracking unclear)

---

### US-1903 — Client Requests Interview from Nomination

**Epic:** EP-19 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a client, I want to request an interview with a nominated talent so Squadio can coordinate the scheduling.

**Acceptance Criteria:**

*Given* a client views a nominated talent with status `Nominated`
*When* they click "Request Interview"
*Then* `GET /api/client/nomination/{nomination:uuid}/interview` is called; status → `InterviewRequested`; an `InterviewRequest` record is created; admin and talent are notified.

*Given* the interview request is created
*When* the admin receives the notification
*Then* they can proceed to create a `TalentSelection` (interview scheduling) linked to this nomination.

*Given* a nomination status is already `InterviewRequested`
*When* the client visits the nomination
*Then* "Interview Requested" status badge is shown; the request button is disabled.

**Edge Cases:**
- Nomination expired between client viewing profile and clicking request → show "Nomination has expired" error; prevent request creation
- Client requests interview on a `NotInterested` nomination → blocked (status guard)
- Multiple nominations for same talent + client → only the `Nominated` status one allows interview request

**Dependencies:**
- `GET /api/client/nomination/{nomination:uuid}/interview`
- `app/Services/TalentNominateService.php` — `requestInterview()`
- Notification jobs for admin + talent

---

### US-1904 — Nomination Zendesk Ticket Integration

**Epic:** EP-19 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want Zendesk support tickets to be linked to nominations so all client communication is tracked in one place.

**Acceptance Criteria:**

*Given* an admin creates a Zendesk ticket for a nomination
*When* `POST /api/client/nomination/{nomination:uuid}/ticket` is called
*Then* the ticket ID is stored in `nomination.extras['ticket_id']`.

*Given* a client or admin views the nomination
*When* comments exist in Zendesk for the linked ticket
*Then* `GET /api/client/nomination/{nomination:uuid}/tickets` returns the latest comments from Zendesk.

*Given* `NominationUpdateZendeskCommentsCommand` runs (scheduled)
*When* executed
*Then* `extras['comments']` is refreshed with latest Zendesk ticket comments.

**Dependencies:**
- Zendesk API, `extras` JSON column, `NominationUpdateZendeskCommentsCommand`

---

### US-1905 — Saudi Talent Salary Structure in Nomination (SP-4513)

**Epic:** EP-19 | **Category:** `EXISTING` | **Priority:** High | **Delivered:** April 2026

**User Story:**
> As an admin, I want to see a Saudi-specific pricing breakdown when nominating a Saudi talent so that salary, margins, and WHT (Withholding Tax) are accurately calculated before presenting the talent to the client.

**Acceptance Criteria:**

*Given* an admin opens the Nominate Talent modal for a Saudi talent
*When* the modal loads
*Then* a multi-step form is shown with an additional **Pricing** step displaying a `NominateTalentToClientPricingTable` with the following fields: Full-Time Salary, Part-Time Salary, Full-Time Margin (%), Part-Time Margin (%), WHT amount (auto-calculated), and Net cost to client.

*Given* the admin enters a Full-Time Margin value
*When* the value changes
*Then* the Full-Time Salary and WHT fields recalculate dynamically in real time.

*Given* the admin enters a Part-Time Margin value
*When* the value changes
*Then* the Part-Time Salary and WHT fields recalculate dynamically in real time.

*Given* the talent is NOT from Saudi Arabia
*When* the nomination modal opens
*Then* the Pricing step does NOT show the Saudi-specific pricing table; standard nomination flow is used.

*Given* the admin submits the nomination
*When* the form is saved
*Then* `fullTimeMargin` and `partTimeMargin` are persisted and the pricing API is called with `?saudi_talent=true` to validate the values.

**Edge Cases:**
- Margin entered as 0 → WHT = 0; form is still valid (intentional zero-margin case)
- API pricing call fails → show inline error; do not silently proceed with stale values
- Non-Saudi talent accidentally flagged as Saudi → pricing table must not appear; flag should derive from talent `nationality` or `location` field, not user input

**Dependencies:**
- `NominateTalentToClientModal.vue` — multi-step form container
- `NominateTalentToClientPricingTable.vue` — new pricing display component
- `AddClientToTalentModal.vue` — receives `profile` prop for Saudi check
- `GET /api/pricing?saudi_talent=true` — pricing calculation endpoint
- `fullTimeMargin`, `partTimeMargin` fields on `TalentNomination` model

**Technical Notes:**
- `isSaudiTalent` flag computed from talent profile and passed to `getPricing()` as query param
- Optional chaining added for `duration.name` access to prevent null-reference errors on duration-less nominations

**Missing Tracking Events:**
- `nomination_pricing_step_viewed` — `{ is_saudi: true }` ❌
- `nomination_margin_adjusted` — `{ field: 'fullTime' | 'partTime', value: number }` ❌

**KPIs:** Nomination completion rate for Saudi talents, pricing discrepancy incidents post-nomination

---

---

# EPIC EP-20: Automatching Pool

> **Context:** The automatching pool is the talent discovery feed shown to clients at `/sq/client/matching`. It uses a **real-time query** (V2 algorithm) that classifies talents into 4 priority tiers. Sorting is multi-factor within each tier. Results are paginated using `CombinedPagination`. A V1 (legacy) service also exists. Filter options are dynamically generated per request.
>
> **Source files:** `app/Services/V2/MatchingTalentsService.php`, `app/Http/Controllers/Api/Client/MatchingTalentsController.php`, `app/Filters/MatchingTalentsFilter.php`, `app/Http/Requests/MatchingTalentsFilterRequest.php`

---

### Pool Construction — 4-Tier Algorithm (V2)

The V2 service divides all eligible talents into **4 ordered lists** combined via `CombinedPagination`:

| Tier | Name | Key Criteria | Sort Order |
|---|---|---|---|
| **1** | Ready to Hire | Qualified ✓ · Salary updated ≤12mo ✓ · Phone verified ✓ · Has projects/experience ✓ · Has availability ✓ · Has spoken language ✓ · Tech language match ✓ | Profile strength DESC → Utilization match → Domain/sector match → Salary ASC |
| **2** | Qualified #1 | Tech language match ✓ · Salary updated ≤12mo ✓ · Has projects/experience ✓ · Has availability ✓ · Has spoken language ✓ · NOT in Tier 1 | Profile strength DESC → Utilization → Domain/sector → Salary |
| **3** | Qualified #2 | Tech language match ✓ · Has projects/experience ✓ · Has spoken language ✓ · No salary recency req · Availability can be null · NOT in Tiers 1–2 | Profile strength DESC → Utilization → Domain/sector → Salary |
| **4** | Non-Qualified | Profile strength ≥60% · Salary updated ≤12mo · Has projects/experience · Tech language match · NOT in Tiers 1–3 | Domain/sector → Utilization → Salary |

**Tier 4 is excluded when the `qualified` filter is applied.**

---

### Pool Exclusion Rules (Applied Before Tiering)

Talents are **excluded from the pool** if any of the following are true:

| Rule | Detail |
|---|---|
| Not verified or not active | `email_verified_at IS NULL` or soft-deleted |
| Blacklisted | Active selection with `hides_talent_from_pool = true` |
| Occupied by selection | Active selection within last 4 days |
| Occupied by nomination | Active nomination within last 4 days |
| No phone | `phone IS NULL` |
| Already nominated to THIS project | Unless nomination status = `Nominated` or `Expired` |
| Incomplete experience | No complete experience records |
| Role mismatch | Talent's role ≠ ClientProject's requested role |

---

### Sorting Factors Explained

| Factor | How Calculated |
|---|---|
| **Profile strength** | `complete_percentage` DESC — higher = shown first |
| **Utilization match** | CASE on `full_time_status`/`part_time_status`: IMMEDIATELY (0) > Available (1) > Others (2) — matches client's availability type from signup request |
| **Domain/sector match** | COUNT of `talent_projects` where `project_type_id = ClientProject.project_type_id` DESC — talents with experience in client's industry shown first |
| **Salary** | FT or PT salary ASC — lower-cost talent shown before higher within same tier |

---

### Available Filters

| Filter | Parameter | Type | Notes |
|---|---|---|---|
| Seniority Level | `seniority_level` | Enum | SeniorityLevel values |
| Industry | `industry` | Integer | `project_type_id` |
| Countries | `countries[]` | Array of IDs | Multiple selection |
| Skills | `skills[]` | Array of IDs | Technology IDs |
| Availability | `availability[]` | Array | `full_time`, `part_time`, `undefined` |
| Spoken Language | `language` | Object | `{ name: string, level?: LanguagesLevel }` |
| Technical Languages | `technical_languages[]` | Array of IDs | Backend/Frontend language IDs |
| Qualified Only | `qualified` | Boolean | Excludes Tier 4 when true |
| FT Availability Status | `full_time_availability_status[]` | Enum array | AvailabilityStatus values |
| PT Availability Status | `part_time_availability_status[]` | Enum array | AvailabilityStatus values |

**Filter endpoint:** `GET /api/client-projects/{clientProject}/matching/{role}/filters`
Returns dynamic filter options based on current request context.

---

### US-2001 — Client Views Automatching Pool

**Epic:** EP-20 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a client, I want to see a pre-matched list of qualified talents for my position so I can quickly identify who to interview.

**Acceptance Criteria:**

*Given* a client visits `/sq/client/matching`
*When* the page loads
*Then* the role/skill carousel shows their open positions; selecting a role calls `GET /api/client-projects/{clientProject}/matching/v2/{role}/talents`.

*Given* the API is called with no filters
*When* results are returned
*Then* talents are shown in 4-tier order (Ready to Hire first, Non-Qualified last), paginated at **9 per page** via `CombinedPagination`.

*Given* a talent is in the pool
*When* their card is shown
*Then* the card displays: name, avatar, role, skills, experience years, salary expectation, profile strength, availability, spoken languages.

*Given* a client applies filters
*When* filters are submitted
*Then* the pool re-queries in real-time with applied filters; applied filters shown as removable chips with total match count.

*Given* no talents match the applied filters
*When* results are empty
*Then* "No talents found" empty state shown with suggestion to broaden filters.

**Edge Cases:**
- Client wizard not completed (step ≤ 5) → guarded; redirected to `/client/wizard`
- Talent moves from pool to nomination → excluded from pool (unless nomination is `Expired`)
- Talent's profile changes (salary update, new qualification) → reflected on next real-time query (no stale cache, only 60s skills cache)
- Two clients simultaneously viewing same talent → both see talent; no lock/reservation in pool view

**Dependencies:**
- `GET /api/client-projects/{clientProject}/matching/v2/{role}/talents`
- `app/Services/V2/MatchingTalentsService.php`
- `app/Filters/MatchingTalentsFilter.php`
- `CombinedPagination` library
- `app/Http/Resources/MatchingTalentsResource.php`
- Skills cache: `"matching.skills.desired.{client_id}.{project_id}.{role_id}"` (60s TTL)

**Technical Notes:**
- **Real-time query** — no pre-computation or nightly batch job
- Technical language filter: Backend roles → `be_lang_id`; Frontend → `fe_lang_id`; Fullstack → both
- `FIELD()` MySQL function used for ordered technical language prioritization
- Matching results join `talent_profiles` table (not just `users`)
- V1 service (`app/Services/MatchingTalentsService.php`) still exists — confirm if still in use or fully replaced by V2

**Missing Tracking Events:**
- `matching_pool_loaded` — `{ role_id, result_count, tier_breakdown: { t1, t2, t3, t4 } }` ❌
- `filter_applied` — `{ filter_type, value }` ❌
- `filter_cleared` ❌
- `talent_card_viewed` — `{ talent_id, position_in_list, tier: 1|2|3|4 }` ❌
- `talent_profile_opened_from_pool` — `{ talent_id }` ❌

**KPIs:** Pool size per client/role, average position of interviewed talents (did top-tier get picked?), filter usage rate, % of pool viewed before interview request, tier conversion rate (which tier generates most interviews)

---

### US-2002 — Automatching Pool Filters

**Epic:** EP-20 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to filter the talent pool by skills, availability, seniority, country, and language so I can narrow results to my exact requirements.

**Acceptance Criteria:**

*Given* a client opens the filter panel (slide-out drawer)
*When* they load available options
*Then* `GET /api/client-projects/{clientProject}/matching/{role}/filters` returns dynamic filter options relevant to the current role and project.

*Given* the client applies multiple filters
*When* submitted
*Then* all filters are ANDed — results must satisfy all applied criteria.

*Given* the client applies the "Qualified Only" filter
*When* results are returned
*Then* Tier 4 (Non-Qualified) talents are entirely excluded from results.

*Given* the client removes a filter chip
*When* the chip's × is clicked
*Then* that filter is removed and results reload.

**Edge Cases:**
- Filter options empty for a specific criterion (e.g., no talents with a specific language) → show option greyed out with "(0)" count
- `technical_languages[]` filter for Full Stack role → applies to both `be_lang_id` AND `fe_lang_id` (OR condition between primary/secondary language fields)
- All filters applied resulting in 0 results → show empty state; do not clear filters automatically

**Dependencies:**
- `GET /api/client-projects/{clientProject}/matching/{role}/filters`
- `app/Models/MatchingTalentsAvailableFilters.php`
- `app/Http/Resources/MatchingTalentsAvailableFiltersResource.php`
- `app/Http/Requests/MatchingTalentsFilterRequest.php`

**Technical Notes:**
- `AvailabilityStatus` filter values (FT/PT): IMMEDIATELY, AVAILABLE, WITHIN_1_MONTH, WITHIN_3_MONTHS, UNAVAILABLE
- Language filter object: `{ name: 'English', level: 'fluent' }` — level is optional (if omitted, matches any level)

---

### US-2003 — V1 vs V2 Matching Service Deprecation

**Epic:** EP-20 | **Category:** `TECHNICAL-DEBT` | **Priority:** Medium

**User Story:**
> As a developer, I want the V1 matching service to be formally deprecated and removed so the codebase is not maintaining two parallel matching implementations.

**Acceptance Criteria:**

*Given* V2 is the active service (`/matching/v2/{role}/talents`)
*When* code is reviewed
*Then* all references to `app/Services/MatchingTalentsService.php` (V1) are either removed or clearly flagged as deprecated.

*Given* V1 is removed
*When* any client or admin calls the old matching endpoint
*Then* the response redirects to or returns the V2 result.

**Dependencies:** `app/Services/MatchingTalentsService.php` (V1), `app/Services/V2/MatchingTalentsService.php` (V2)

**Technical Notes:** Confirm in `MatchingTalentsController.php` which service is currently injected and for which routes. If both routes exist, V1 route must be mapped.

---

# EPIC EP-21: Ratings & Reviews

> **Context:** Clients rate talents and squads (client projects) after contract periods. Ratings are 1–5 stars with tag-based options (positive/negative) and optional text review. Only clients can submit ratings. Slack notifications fire on every rating submission (positive channel ≥3, negative channel ≤2). Introduced June 2025; `dismissed` column added December 2025.
>
> **Source files:** `app/Models/Rating.php`, `app/Services/RatingService.php`, `app/Http/Controllers/Api/RatingController.php`, `app/Enums/RateType.php`, `app/Enums/RateOptionLabel.php`

---

### Rating System Overview

| Dimension | Detail |
|---|---|
| **Who rates** | Client only (`Client` implements `Rater`) |
| **What gets rated** | Individual Talent (`ClientRateTalent`) and Squad/Project (`ClientRateProject`) |
| **Score** | 1–5 (displayed as half-stars in admin; integer stored) |
| **Options** | Tag-based multi-select — 8 options per type (4 positive, 4 negative) |
| **Text review** | Optional, max 1,000 chars |
| **Skip** | Client can skip a rating prompt (`is_skipped = true`) |
| **Dismiss** | Rating notification can be dismissed (`dismissed = true`, added Dec 2025) |
| **Pending state** | `rated_at IS NULL` = not yet submitted; set to datetime on submission |
| **Slack on submit** | Score ≥ 3 → `PositiveRatings` channel; Score ≤ 2 → `NegativeRatings` channel |
| **Bulk rating** | Client can rate multiple talents in one submission (`POST /ratings/bulk-rate`) |

**Rating Option Labels (from `RateOptionLabel` enum):**

| Type | Positive Tags | Negative Tags |
|---|---|---|
| `ClientRateTalent` | Excellent Technical Skills, Professional & Reliable, Good Communicator, Strong Team Player | Needs More Consistency, Should Take More Initiative, Could Improve Speed of Delivery, Communication Can Be Clearer |
| `ClientRateProject` | Great Collaboration, Strong Expertise, Reliable Delivery, Clear Communication | Alignment Could Be Better, Response Time Could Improve, Quality Needs More Consistency, Proactivity Could Be Stronger |

---

### US-2101 — Client Rates a Talent (Post-Contract Period)

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to rate a talent after a contract period so I can share feedback on their performance and help Squadio improve future matching.

**Acceptance Criteria:**

*Given* a client has a pending talent rating (`rated_at IS NULL`, created within the last 2 months)
*When* they view their ratings list (`GET /ratings`)
*Then* the pending rating is shown with the talent's name, role, and available scoring options.

*Given* the client selects a score (1–5), optional review text (max 1,000 chars), and tag options
*When* they submit `POST /ratings/{rating}/rate`
*Then* the rating is saved with `rated_at` = now, `rated_by` = client, and selected options synced.

*Given* the score is ≤ 2 (negative)
*When* the rating is saved
*Then* `NegativeRatingNotifySlackJob` is dispatched — Slack message sent to the `NegativeRatings` channel with: score date, month, account manager mention, client name, project, talent name, score, tags, review, dashboard link.

*Given* the score is ≥ 3 (positive)
*When* the rating is saved
*Then* `PositiveRatingNotifySlackJob` is dispatched — same fields sent to the `PositiveRatings` channel.

*Given* the client chooses "Skip" on a rating prompt
*When* `POST /ratings/{rating}/skip` is called
*Then* `is_skipped = true` is set; the rating is no longer shown in pending list.

*Given* the client dismisses a rating notification
*When* dismissed
*Then* `dismissed = true` is set; notification is hidden without skipping or submitting the rating.

**Edge Cases:**
- Client tries to submit rating they don't own → 403 (authorization: user must own the rating)
- Rating already submitted (rated_at is not null) → 422 "Rating already submitted"
- Score out of range (< 1 or > 5) → validation error
- Options array contains IDs not belonging to this rating type → validation rejects invalid options
- Rating older than 3 months → excluded from `GET /ratings` (filter: created_at >= 2 months ago OR rated_at IS NULL)
- Rating created but contract ended early → rating should still be submittable if within window

**Dependencies:**
- `GET /ratings` — list pending ratings for authenticated client
- `POST /ratings/{rating}/rate` — submit rating (SubmitRatingRequest)
- `POST /ratings/{rating}/skip` — skip
- `app/Services/RatingService.php` — orchestrates submission + Slack dispatch
- `app/Jobs/NegativeRatingNotifySlackJob.php` (score ≤ 2)
- `app/Jobs/PositiveRatingNotifySlackJob.php` (score ≥ 3)
- `app/Models/Rating.php`, `RatingOption.php`
- `app/Enums/RateType.php`, `RateOptionLabel.php`

**Technical Notes:**
- `Rating.rater` is polymorphic → `Client` model (`rater_type`, `rater_id`)
- `Rating.ratable` is polymorphic → `Talent` or `ClientProject` model
- `Rating.rated_by` = who actually submitted (same as rater in most cases; future: delegate rating possible)
- `RatingOption` pivot table: `rating_rating_options` (many-to-many)
- Migrations: created `2025_06_23_063154_create_ratings_table.php`; dismissed column added `2025_12_16`

**Missing Tracking Events:**
- `rating_prompt_shown` — `{ rating_type: 'talent' | 'project', pending_count: number }` ❌
- `rating_submitted` — `{ rating_type, score, has_review: boolean, option_count: number }` ❌
- `rating_skipped` — `{ rating_type }` ❌
- `rating_dismissed` — `{ rating_type }` ❌

**KPIs:** Rating submission rate (submitted / shown), average score by type, skip rate, negative rating rate (≤2), option tag frequency

---

### US-2102 — Client Rates a Squad / Project

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a client, I want to rate my entire squad (project team) so I can give holistic feedback on the engagement as a whole.

**Acceptance Criteria:**

*Given* a client has a pending project rating (`type = ClientRateProject`)
*When* they view their ratings list
*Then* the squad/project rating is shown alongside any individual talent ratings for the same project.

*Given* the client submits a project rating
*When* `POST /ratings/{rating}/rate` is called
*Then* the project rating is saved; Slack notification dispatched (positive/negative channel based on score).

*Given* the client rates the project and there are related pending talent ratings for the same squad
*When* they view `GET /ratings/{rating}/related`
*Then* the related individual talent ratings are returned — client can rate all at once.

*Given* the client uses bulk rating
*When* `POST /ratings/bulk-rate` is submitted with multiple rating IDs and scores
*Then* all included ratings are submitted in a single transaction.

**Edge Cases:**
- Client rates project but skips some individual talent ratings → remaining talent ratings stay pending until skipped or submitted
- Squad dissolved before rating window → rating should still be accessible for the configured period
- Bulk rate includes already-submitted ratings → validation rejects; only pending ratings accepted in bulk

**Dependencies:**
- `GET /ratings/{rating}/related` — returns related pending talent ratings for a project
- `POST /ratings/bulk-rate` — SubmitBulkRatingsRequest
- `app/Services/RatingService::relatedRatings()` — fetches related talent ratings when project is rated
- `app/Services/RatingService::bulkRate()` — handles batch submission

---

### US-2103 — Admin Views Ratings Dashboard

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As an admin, I want to view all submitted ratings across the platform so I can monitor talent performance and client satisfaction.

**Acceptance Criteria:**

*Given* an admin visits the ratings section in the dashboard
*When* the data loads
*Then* a list of all submitted ratings is shown with: rater (client name), ratable (talent/squad name), score, type, review text, options selected, date submitted.

*Given* an admin requests a summary (`GET /dashboard/ratings/summary`)
*When* called with optional filters (`rater_type`, `rater_id`, `project_id`)
*Then* the response returns: average score, total count, top 5 positive option labels, top 5 negative option labels.

**Edge Cases:**
- Summary filtered by non-existent client → return empty stats (not 404)
- Ratings with `is_skipped = true` → excluded from summary stats (skipped ≠ submitted)

**Dependencies:**
- `GET /dashboard/ratings` — admin list view
- `GET /dashboard/ratings/summary` — aggregate stats
- `app/Http/Controllers/Api/Dashboard/RatingController.php`
- `app/Http/Resources/DashboardRatingResource.php`

---

### US-2104 — Admin Views Talent Ratings on Talent Profile

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to see a talent's full ratings history on their profile so I can evaluate performance and client satisfaction.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talent/:id`
*When* they click the Ratings tab
*Then* three sub-tabs are shown: **Overall** (average + summary), **Ratings Received by Clients** (individual rating cards), **Ratings Given** (currently empty — clients are the only raters).

*Given* the "Overall" tab is active
*When* the data loads
*Then* the average score (half-star precision), total rating count, and satisfaction score are shown.

*Given* the "Ratings Received by Clients" tab is active
*When* viewed
*Then* each rating card shows: client name, score, review text, selected option tags, submission date.

*Given* a negative rating (≤2) was submitted
*When* shown in the admin view
*Then* it is visually distinguished (e.g., red highlight) alongside the Slack notification that was sent.

**Edge Cases:**
- Talent with no ratings → all tabs show empty state "No ratings yet"
- Ratings from deleted client accounts → show "Client account deleted" placeholder instead of name
- `RatingsReceivedByColleaguesTab.vue` — **now implemented (SP-2935, April 2026)**; shows colleague ratings with client information — see US-2107

**Dependencies:**
- `TalentRatingsTabs.vue`, `TalentRatingsSummaryTab.vue`, `RatingsReceivedByClientTab.vue`, `RatingsGivenTab.vue`, `RatingsReceivedByColleaguesTab.vue`
- `GET /dashboard/ratings?ratable_type=talent&ratable_id={id}`
- `GET /dashboard/ratings/summary?ratable_id={id}`

**Technical Notes:**
- `HalfStarRating.vue` used for display precision in admin
- `StarRatingWithLabels.vue` shows score with option tag labels
- `RatingsReceivedByColleaguesTab.vue` exists but **colleague/peer rating is not implemented yet** — the enum has `ClientRateAccountManager` and `ClientRateDealOwner` defined but not used in current flows

**MISSING:** Peer/colleague rating (Talent ↔ Talent) — `RateType` enum has entries but no implementation.

---

### US-2105 — Admin Views Client Ratings on Client Profile

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to see the ratings a client has submitted so I can understand how they evaluate talent and flag potential issues.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/client/:id`
*When* they view the Ratings & Reviews section
*Then* the `RatingsAndReviews.vue` component shows tabs: **Overall**, **Client Inputs**, **Ratings to Client**, **Settings**.

*Given* the "Client Inputs" tab is active
*When* the data loads
*Then* all ratings the client has submitted (for talents and projects) are shown.

*Given* the "Ratings to Client" tab is active
*When* viewed
*Then* any ratings received by the client entity itself are shown (future: for when clients can be rated by talents).

*Given* the admin accesses the ratings page directly
*When* navigated to `/client/{client_id}/project/{project_id}/ratings-reviews`
*Then* the ratings for a specific project are shown.

**Edge Cases:**
- Client has submitted no ratings → "Client has not submitted any ratings yet" empty state
- Client has multiple projects → project filter required to see ratings per squad

**Dependencies:**
- `RatingsAndReviews.vue` — main container
- `RatingsToClientTab.vue` — ratings received by the client entity
- `GET /dashboard/ratings?rater_type=client&rater_id={id}`
- Portal dashboard route: `GET /client/{client_id}/project/{project_id}/ratings-reviews`

---

### US-2107 — Admin Views Ratings Received by Colleagues on Talent Profile (SP-2935)

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** Medium | **Delivered:** April 2026

**User Story:**
> As an admin, I want to see ratings a talent has received from colleagues (peer-to-peer ratings) on their profile so I can get a 360-degree view of their professional reputation.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talent/:id` and clicks the Ratings tab
*When* they select the **Ratings Received by Colleagues** sub-tab
*Then* a list of colleague rating cards is shown, each displaying: colleague name, associated client/company name, score (half-star precision), and submission date.

*Given* the data loads
*When* there are colleague ratings
*Then* cards are sorted by submission date descending (most recent first).

*Given* the talent has received no colleague ratings
*When* the sub-tab is viewed
*Then* an empty state message is shown: "No colleague ratings yet."

*Given* a colleague is from a deleted account
*When* their rating card renders
*Then* name shows "Account deleted" placeholder; the score and date remain visible.

**Edge Cases:**
- Colleague rating with no associated client → show colleague name only; client field hidden
- Rating cards must handle missing optional fields gracefully (no blank-screen errors)
- `HalfStarRating` size prop must be set appropriately for the card layout (not full-page size)

**Dependencies:**
- `RatingsReceivedByColleaguesTab.vue` — dashboard component
- `HalfStarRating.vue` — with dynamic `size` prop (added in SP-2935)
- `GET /dashboard/ratings?ratable_type=talent&ratable_id={id}&rater_type=colleague`

**Technical Notes:**
- `HalfStarRating` received a new `size` prop in this sprint to support compact card rendering
- Data mapping in `RatingsReceivedByColleaguesTab.vue` includes client info alongside colleague info

**MISSING:** Admin-level filtering of colleague ratings by client or date range.

---

### US-2106 — Slack Alerts on Negative Ratings

**Epic:** EP-21 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio account manager, I want to be automatically alerted on Slack when a client gives a talent a negative rating (≤2 stars) so I can proactively reach out and manage the relationship.

**Acceptance Criteria:**

*Given* a client submits a rating with score ≤ 2
*When* `RatingService::rate()` runs
*Then* `NegativeRatingNotifySlackJob` is dispatched to the `NegativeRatings` Slack channel with: score date, month, **@account manager mention**, client name, project/squad name, talent name, score, selected option tags, review text, direct dashboard link.

*Given* a client submits a rating with score ≥ 3
*When* `RatingService::rate()` runs
*Then* `PositiveRatingNotifySlackJob` is dispatched to the `PositiveRatings` Slack channel with the same fields.

*Given* the Slack job fails (API error / rate limit)
*When* the failure occurs
*Then* the rating is already saved; the job retries (confirm retry policy in job class); failure captured in Sentry.

**Edge Cases:**
- Account manager not assigned to the client → mention omitted or fallback to default ops channel mention
- Slack channel not configured for the environment → job fails silently (gap — same as TD-11)
- Score exactly = 3 → positive channel (not negative)

**Dependencies:**
- `app/Jobs/NegativeRatingNotifySlackJob.php`
- `app/Jobs/PositiveRatingNotifySlackJob.php`
- `config/slack.php` — `NegativeRatings` and `PositiveRatings` channel config
- `app/Services/RatingService.php`

**Technical Notes:**
- Negative threshold: ≤ 2 (1 and 2 stars both go to negative channel)
- Positive threshold: ≥ 3 (3, 4, 5 stars all go to positive channel)
- Account manager is @mentioned in the Slack message body

**Missing Tracking Events:**
- `slack_rating_alert_sent` — `{ type: 'positive' | 'negative', score, talent_id, client_id }` ❌

---
# EPIC EP-22: Onboarding Tour Guide (Expanded)

> **Context:** Intro.js is integrated in the talent portal. The tour guide fires automatically on first profile visit and can be re-triggered manually. Documented here fully as it was only briefly listed in the previous version.

---

### US-TG01 — Interactive Profile Tour for New Talents

**Epic:** EP-22 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As a first-time talent, I want an interactive guided tour of my profile so I understand where everything is and how to use the platform confidently.

**Acceptance Criteria:**

*Given* a talent completes the wizard and visits their profile for the first time
*When* `/sq/talent/profile` loads
*Then* Intro.js automatically triggers a step-by-step tour highlighting key profile sections: bio, skills, experience, availability, assessment area, and action buttons.

*Given* each tour step appears
*When* the talent reads and clicks "Next"
*Then* the highlight moves to the next relevant section with a tooltip explanation.

*Given* a talent completes the tour
*When* the final step is dismissed
*Then* a `tour_completed` flag is written to localStorage so the tour does NOT auto-trigger on subsequent visits.

*Given* a talent clicks "Show Tour" (or equivalent CTA) on a subsequent visit
*When* triggered
*Then* the tour restarts from Step 1.

*Given* the talent clicks "Skip Tour"
*When* dismissed
*Then* the `tour_completed` flag is also written and auto-trigger is suppressed — skipping counts as completed.

*Given* the Intro.js library fails to load (script error, network issue)
*When* the profile loads
*Then* the profile renders normally without the tour — graceful degradation, no visible error.

**Edge Cases:**
- Tour state stored in localStorage → clears in incognito sessions → tour auto-fires again (known, acceptable behavior; do NOT alert user)
- Tour triggered on mobile viewport → steps must be responsive and not obscure key content
- Profile elements re-ordered or hidden (e.g., no assessments yet) → tour steps targeting hidden elements must be skipped gracefully (Intro.js `skip` condition)
- Admin viewing talent profile from dashboard → tour must NOT trigger for admins (admin app does not use Intro.js)

**Dependencies:** Intro.js library (`intro.js` npm package), localStorage `tour_completed` key, `TourGuide` component integrated in talent profile sidebar

**Technical Notes:**
- Intro.js is listed as a dependency in `squadio-portal` package.json
- Tour component is embedded in the talent profile sidebar
- Tour can be re-triggered manually from the sidebar

**Missing Tracking Events:**
- `tour_guide_started` — `{ trigger: 'auto' | 'manual' }` ❌
- `tour_guide_step_viewed` — `{ step: number, step_name: string }` ❌
- `tour_guide_completed` ❌
- `tour_guide_skipped` — `{ at_step: number }` ❌

**KPIs:** Tour auto-start rate (new talents), Tour completion rate, Tour skip rate, Correlation between tour completion and profile completion rate


---

# EPIC EP-04 (Addition): Talent Profile Completion Percentage

> **Context:** Profile completion percentage is displayed to the talent on their profile page. It incentivizes completing all profile sections. This is an existing feature but requires a dedicated backlog story for full documentation of its business logic.

---

### US-0406 — Profile Completion Percentage Indicator

**Epic:** EP-04 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to see my profile completion percentage so I know what's missing and how to improve my visibility to clients.

**Acceptance Criteria:**

*Given* a talent visits `/sq/talent/profile`
*When* the page loads
*Then* a profile completion percentage is prominently displayed (e.g., "75% Complete") with a visual progress indicator.

*Given* the completion is below 100%
*When* the indicator is shown
*Then* a list of incomplete sections is shown below or alongside the indicator, each with a direct "Complete" CTA that navigates to the relevant edit page.

*Given* the talent completes a missing section (e.g., adds education)
*When* they return to the profile
*Then* the completion percentage is recalculated and updated — the completed section is removed from the missing list.

*Given* the talent reaches 100%
*When* the profile loads
*Then* a congratulatory state is shown: "Your profile is 100% complete!" — no missing-items list shown.

**Edge Cases:**
- Completion percentage must be calculated server-side (not just front-end) so it cannot be spoofed
- Sections with optional sub-fields: only required fields count toward percentage (e.g., bio text required; social links are optional — do not include optional fields in completion score)
- Talent has assessment results → assessment section automatically marked complete (not editable by talent)
- Admin-hidden assessments (`allow_show = false`) → should NOT count toward percentage calculation as visible
- New profile sections added in future → completion formula must be version-controlled to avoid sudden drops in existing talent scores

**Completion Score Formula (to verify in codebase):**

| Section | Required Fields | % Weight |
|---|---|---|
| Basic Info | name, role, nationality, country, phone | ~20% |
| Availability | FT or PT salary + availability type | ~15% |
| Skills | ≥1 skill | ~15% |
| Experience | ≥1 experience entry | ~20% |
| Projects | ≥1 project | ~10% |
| Education | ≥1 education entry | ~10% |
| Bio | bio text | ~10% |

> **Note:** Exact weights must be confirmed against `ProfileCompletionService` or equivalent in the backend. If no such service exists, this is a gap — completion may be front-end calculated only.

**Dependencies:** Profile completion API endpoint or front-end computation, `GET /api/user/profile` (must return completion %)

**Technical Notes:**
- Profile data pre-fetched into Vuex before route navigation
- **Verify:** Is completion % calculated server-side (reliable) or front-end (risk of inconsistency)?

**Enhancement Suggestion:** Add a "Profile Strength" label alongside the percentage (e.g., Beginner → Intermediate → Strong → Expert) to make the metric more meaningful and motivating.

**Missing Tracking Events:**
- `profile_completion_viewed` — `{ completion_pct: number }` ❌
- `profile_section_completed` — `{ section: string, new_pct: number }` ❌
- `profile_100_percent_reached` ❌

**KPIs:** Average profile completion % at 7/30 days post-signup, % of talents reaching 100%, correlation between completion % and nomination rate

---

---

# EPIC EP-02 (Addition): Twilio WhatsApp OTP Integration

> **Context:** Squadio uses Twilio for OTP delivery and AI-powered phone calls. Twilio supports WhatsApp Business API. OTP delivery via WhatsApp is a significant UX improvement for users in MENA markets where WhatsApp is the dominant messaging channel.

---

### US-0208 — OTP Delivery via WhatsApp (Twilio)

**Epic:** EP-02 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a talent, I want to receive my OTP via WhatsApp on my registered mobile number so I can verify my account quickly without checking my email.

**Acceptance Criteria:**

*Given* a talent registers with a valid WhatsApp-enabled mobile number
*When* they request an OTP
*Then* Twilio attempts to deliver the OTP via WhatsApp first; if the number is WhatsApp-enabled, the message arrives as a WhatsApp message.

*Given* the talent's number does not support WhatsApp
*When* Twilio detects this
*Then* a warning is raised (logged internally) and delivery falls back to SMS or email OTP.

*Given* the Twilio number used for sending does not support WhatsApp
*When* a send is attempted
*Then* a warning is raised in the system logs and fallback channel is used; admin is notified via Sentry.

*Given* the talent enters the OTP received via WhatsApp
*When* submitted within TTL
*Then* verification succeeds identically to email OTP flow.

**Edge Cases:**
- WhatsApp message delivery fails after 30s → automatic fallback to SMS → fallback to email (waterfall delivery strategy)
- OTP already sent via WhatsApp; user requests resend → must not send duplicate; enforce TTL before allowing resend
- Talent number in unsupported country for WhatsApp → log country code and fall back silently
- OTP message format for WhatsApp must follow Twilio's approved message template (pre-approved WhatsApp Business template required — operational dependency)
- If talent changes phone number after registration → re-verify new number before WhatsApp delivery is attempted

**Dependencies:** Twilio SDK (`twilio/sdk`), Twilio WhatsApp Business API, `TwilioService`, OTP generation service

**Technical Notes:**
- Twilio is already integrated in the backend for OTP and AI calls
- Codebase raises warnings for: (1) talent number that doesn't support WhatsApp; (2) unsupported Twilio numbers — **these warnings currently exist but the fallback behavior must be tested**
- WhatsApp Business requires pre-approved message templates from Meta — **operational prerequisite** (not just a code task)
- Confirm: does the current OTP flow send to WhatsApp or only email? If email-only, this is a `MISSING` feature at the delivery level

**Business Prerequisite:** Squadio must register and get WhatsApp Business account approved by Meta via Twilio before this feature can go live.

**Category Note:** The Twilio integration exists. WhatsApp-specific delivery may be `MISSING` or `NEEDS-ENHANCEMENT` depending on current delivery channel — **confirm in backend `TwilioService`.**

**Missing Tracking Events:**
- `otp_delivery_channel` — `{ channel: 'whatsapp' | 'sms' | 'email', success: boolean }` ❌
- `otp_fallback_triggered` — `{ from: 'whatsapp', to: 'sms' | 'email', reason: string }` ❌

**KPIs:** OTP delivery success rate by channel, WhatsApp vs SMS vs email split, OTP fallback rate

---

---

# EPIC EP-03 (Addition): Affinda CV Parsing — Dedicated Story

> **Context:** Affinda is used for AI-powered CV/resume parsing. It extracts structured data (name, experience, skills, education, certifications) from uploaded PDF/DOCX files. Used both in the talent wizard (self-service) and by admins from the dashboard. Previously documented briefly in US-0302 — expanded here as a dedicated full story.

---

### US-0307 — Affinda CV Parsing — Talent Wizard (Self-Service)

**Epic:** EP-03 | **Category:** `NEEDS-ENHANCEMENT` | **Priority:** High

**User Story:**
> As a talent uploading my CV in the wizard, I want the system to automatically extract my experience, skills, and education from the document so I don't have to type everything manually.

**Acceptance Criteria:**

*Given* a talent uploads a PDF or DOCX file on Wizard Step 1
*When* the upload completes
*Then* the file is stored on S3 and Affinda parsing is triggered asynchronously.

*Given* Affinda returns parsed results within 30 seconds
*When* the results are ready
*Then* extracted fields are pre-filled in the subsequent wizard steps: Basic Info (role, years of experience), Skills (matched from Affinda's skill list), Projects (extracted projects), Work Experience (companies, dates, descriptions).

*Given* Affinda returns low-confidence results for a field
*When* those fields are shown to the talent
*Then* they are highlighted in amber with a tooltip: "We're not confident about this — please review."

*Given* Affinda does not respond within 30 seconds
*When* the timeout occurs
*Then* the talent is shown: "CV parsing is taking longer than expected. You can fill in your information manually or we'll apply results when ready." They can proceed without waiting.

*Given* Affinda is completely unavailable (API down)
*When* the upload is attempted
*Then* the file is stored successfully; a graceful message is shown: "Automatic parsing is temporarily unavailable. Please fill in your information manually." No blocking error.

*Given* a talent uploads a non-PDF/DOCX file
*When* the file is selected
*Then* the UI rejects the file before upload with: "Only PDF and DOCX files are supported."

*Given* a talent uploads a file larger than 10MB
*When* the file is selected
*Then* the UI rejects with: "File size must be under 10MB."

**Edge Cases:**
- Duplicate CV upload on same account → overwrite existing CV file on S3; re-trigger parsing; do not create duplicate record
- Parsed skills from Affinda may not match Squadio's skill taxonomy → fuzzy-match or show unmatched skills for manual confirmation
- Parsed work experience dates ambiguous (e.g., "2020 – Present") → map "Present" to `null` end date (currently working)
- Multiple roles parsed from CV → talent's "current role" may be ambiguous; prompt talent to confirm primary role
- Affinda returns name different from signup name → do NOT auto-overwrite name (security); flag for talent to confirm

**Dependencies:** Affinda API (`AffindaService`), AWS S3, `POST /api/cv/upload`, skill taxonomy mapping

**Technical Notes:**
- `AffindaService` exists in `squadio-portal-backend/app/Services/External/`
- Parsing result stored as JSON in a `cv_parsed_data` field or equivalent — **verify field name in `User` or `TalentProfile` model**
- Admin can re-trigger parsing at `/dashboard/talent/:id/parsing-cv` independently

**Missing Tracking Events:**
- `cv_uploaded` — `{ file_type: 'pdf' | 'docx', file_size_kb: number }` ❌
- `cv_parsing_completed` — `{ confidence_avg: number, fields_extracted: number }` ❌
- `cv_parsing_failed` — `{ reason: 'timeout' | 'api_unavailable' | 'parse_error' }` ❌
- `cv_parsing_manual_fallback` ❌

**KPIs:** CV parsing success rate, average fields auto-filled per parse, wizard step 2–5 completion time (parsed vs manual), talent satisfaction with pre-filled data

---

### US-1112 — Affinda CV Parsing — Admin-Initiated

**Epic:** EP-11 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to (re-)parse a talent's CV from the dashboard so I can keep their profile data accurate without asking the talent to redo the wizard.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/talent/:id/parsing-cv`
*When* they upload or select an existing CV
*Then* Affinda parsing is triggered and results are shown field-by-field for review.

*Given* the admin reviews parsed results
*When* they click "Apply to Profile"
*Then* a confirmation dialog is shown; on confirm, extracted data updates the talent's profile fields.

*Given* Affinda returns low-confidence fields
*When* displayed to admin
*Then* uncertain fields are highlighted in amber; admin must explicitly confirm or override each one.

*Given* Affinda is unavailable
*When* parsing fails
*Then* admin sees a clear error with a suggestion to retry later; existing profile data is unchanged.

**Edge Cases:**
- Admin applies parsed data that overwrites talent's manually-edited fields → warn: "This will overwrite the talent's current data in these fields: [list]"
- Parsed role differs from talent's current role in platform → warn admin; do not silently change role (implications for matching and qualifications)

**Dependencies:** Affinda API, `AffindaService`, `POST /dashboard/api/talent/:id/parse-cv`, admin role guard

---

---

# EPIC EP-23: Automatching — Client-Initiated Interview Scheduling

> **Context:** NEW FEATURE. Clients can schedule interviews directly through the automatching flow. This feature must be explicitly **enabled by a BD (Business Development) user** in the admin dashboard before a specific client can use it. Not available by default.

---

### US-2301 — Enable Automatching Interviews for Client (BD Action)

**Epic:** EP-23 | **Category:** `MISSING` | **Priority:** High

**User Story:**
> As a BD (Business Development) user, I want to enable the interview scheduling feature for a specific client so they can self-schedule interviews through the automatching flow.

**Acceptance Criteria:**

*Given* a BD admin visits a client's profile in the dashboard
*When* they locate the "Interview Feature" toggle (confirmed: `interview_feature_flag` column in client filters)
*Then* the toggle is visible and labelled clearly: "Allow client to self-schedule interviews via automatching."

*Given* the BD admin enables the toggle for a client
*When* saved
*Then* the client's `interview_feature_flag` is set to `true` in the backend, and the client portal immediately reflects the new capability (no re-login required).

*Given* the BD admin disables the toggle
*When* saved
*Then* the client's ability to self-schedule is removed; any pending interview requests from that client are not affected.

**Edge Cases:**
- Non-BD admin tries to toggle → access denied with message: "Only Business Development team members can enable this feature"
- Client already has active automatching interviews → disabling the flag must warn: "This client has active automatching interviews. Disabling will prevent new ones but won't cancel existing sessions."
- Audit log: toggling this flag must be logged (who enabled/disabled, timestamp)

**Dependencies:** `interview_feature_flag` column on client/squad model (confirmed: exists in admin client list filters), admin role guard (BD role), `PUT /dashboard/api/client/:id/interview-feature`

**Technical Notes:**
- `interview_feature_flag` filter exists in admin client list view — confirms the field is already in the data model
- BD role enforcement must be verified in `AuthServiceProvider` policies

**Missing Tracking Events:**
- `automatching_feature_enabled` — `{ client_id, enabled_by_admin_id }` ❌
- `automatching_feature_disabled` — `{ client_id, disabled_by_admin_id }` ❌

---

### US-2302 — Client Schedules Interview via Automatching

**Epic:** EP-23 | **Category:** `MISSING` | **Priority:** High

**User Story:**
> As a client with automatching interviews enabled, I want to directly schedule an AI-powered interview with a matched talent so I can evaluate candidates faster without manual coordination.

**Acceptance Criteria:**

*Given* a client has `interview_feature_flag = true`
*When* they view a matched talent card in `/sq/client/matching`
*Then* a "Schedule AI Interview" button is visible alongside the standard talent profile options.

*Given* the client clicks "Schedule AI Interview"
*When* the request is confirmed
*Then* an AI-powered interview is scheduled via the Velents AI bot (not a human-conducted interview), and the talent receives notification.

*Given* the interview is scheduled
*When* the AI interview session begins (at the scheduled time)
*Then* the Velents AI bot conducts the interview, recording audio/video, generating a transcript, and performing persona analysis.

*Given* the interview completes
*When* the AI bot finishes
*Then* the interview status is automatically updated to `Interview Completed`, `Talent No Show`, or `Client No Show` — no manual recruiter action required.

*Given* an `Interview Completed` status is reached
*When* the status is set
*Then* the client feedback email is **automatically triggered** — closing the interview loop without recruiter involvement.

**Edge Cases:**
- Client without `interview_feature_flag` enabled tries to access "Schedule AI Interview" → button hidden; direct URL access returns 403
- Talent is already in an active interview process (different client) → warn client: "This talent is currently in an interview process" or block double-scheduling
- AI bot fails to join at scheduled time → status → `Bot No Show`; admin alerted; client and talent notified for rescheduling
- Network issues during AI interview → recording/transcript must be stored incrementally (not lost if session drops)
- Talent does not join at scheduled time → after N minutes, status auto-sets to `Talent No Show`
- Client does not join → after N minutes, status auto-sets to `Client No Show`
- Persona analysis: AI must correctly differentiate between talent and client during the call (role detection)

**Dependencies:** Velents AI Interview Bot API, `interview_feature_flag` on client, automatching interview scheduling endpoint, `TalentSelection` state machine, client feedback email trigger

**Missing Tracking Events:**
- `automatching_interview_scheduled` — `{ client_id, talent_id, role }` ❌
- `automatching_interview_completed` — `{ outcome: 'completed' | 'talent_no_show' | 'client_no_show' | 'bot_failed' }` ❌
- `automatching_feedback_email_triggered` ❌

**KPIs:** Automatching interview scheduling rate (enabled clients), AI interview completion rate, No-show rate (talent vs client), Time from scheduling to feedback email, Recruiter hours saved per automatching interview

---

---

# EPIC EP-24: Velents AI-Powered Features (Live as of Q2)

> **Context:** Squadio's AI-powered features are officially live as of Q2. Two distinct capabilities have been deployed in partnership with Velents: (1) **AI Agent Calls** — automated phone calls to talents after email notification, and (2) **AI Interviews Bot** — fully automated AI-conducted interviews for the automatching journey. Both are production features requiring dedicated backlog coverage.

---

## EP-24A: AI Agent Calls — Lama & Ghada

> **Context:** Two named AI agent personas handle different call purposes. Both use the Velents AI Calls API with Twilio as the telephony layer. Calls are scheduled within business hours (9 AM–7 PM in talent's timezone), dispatched based on `TalentSelection` status changes, and support automatic follow-up escalation (max 3 follow-ups per original call). Language (Arabic/English) is auto-detected from the talent's profile.
>
> **Source files:** `app/Enums/PromptBot.php`, `app/Observers/TalentSelectionPostCommitObserver.php`, `app/Jobs/ScheduleSelectionPromptCall.php`, `app/Console/Commands/InitiatePromptCalls.php`

---

### Agent Personas

| Bot | Name | Triggered When | Purpose |
|---|---|---|---|
| `lama` | **Lama** | `TalentSelection.status` → `TalentPendingUpdate` | Remind talent to update **salary / availability** |
| `ghada` | **Ghada** | `TalentSelection.status` → `TalentPending` OR `ClientReschedule` | Remind talent to **select an interview slot** or confirm reschedule |
| `inbound` | Inbound | Talent calls back | Handles talent-initiated inbound calls; linked to original outbound via `inbound_on_id` |

---

### Call & Follow-Up Flow

```
TalentSelection status change (Observer fires)
        ↓
ScheduleSelectionPromptCall job dispatched
        ↓ (validates phone, status, no duplicate, ≤3 follow-ups)
PromptCall record created — scheduled_at = next 9AM–7PM slot in talent TZ
        ↓
InitiatePromptCalls command (every 1 min)
        ↓ (finds scheduled_at ≤ NOW, initiated_at IS NULL)
VelentsCallsService → POST to Velents API
  Payload: { phone, name, job: 'lama'|'ghada', language: 'en'|'ar' }
        ↓
Velents webhook → POST /callback/velents/calls
        ↓
VelentsPromptCallResponseProcessJob
  ├── output_status = ACHIEVED  → ✅ Done. No follow-up.
  ├── output_status = NOT_ACHIEVED → Schedule follow-up (same bot, if < 3 total)
  └── output_status = NO_ANSWER    → Schedule follow-up (same bot, if < 3 total)

FollowUpAiIssuePromptCalls (every 10 min):
  Finds calls stuck (initiated_at 24–48h ago, output_status IS NULL)
  → Schedules next-day follow-up; sets action_taken = false

NotifyAiIssuePromptCallsOnSlack (every 10 min):
  Finds calls initiated < 2h ago, output_status IS NULL
  → Dispatches AiCallsNotifyHasIssueOnSlackJob (once per call per day)

Inbound call (talent calls back):
  POST /callback/velents/inbound-calls
  → VelentsInboundCallResponseProcessJob
  → Creates PromptCall (bot = Inbound, inbound_on_id = original call ID)
  → If ACHIEVED → suppresses all pending follow-ups for that chain
```

---

### US-2401 — Lama: AI Call for Salary / Availability Update

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio recruiter, I want the system to automatically call a talent via the Lama AI agent when they need to update their salary or availability so they act without manual recruiter follow-up.

**Acceptance Criteria:**

*Given* a `TalentSelection` is created with status `TalentPendingUpdate`
*When* `TalentSelectionPostCommitObserver` fires
*Then* `ScheduleSelectionPromptCall::dispatch($selection, PromptBot::Lama())` is dispatched.

*Given* the job runs
*When* it validates the talent has a phone number and status is still `TalentPendingUpdate`
*Then* a `PromptCall` record is created with `bot = lama`, `scheduled_at` = next available 9 AM–7 PM slot in talent's timezone.

*Given* `InitiatePromptCalls` picks up the call (every 1 min)
*When* the call is placed
*Then* Velents receives: `{ phone, name, job: 'lama', language: 'en' | 'ar' }` and places the call.

*Given* Velents webhook returns `output_status = ACHIEVED`
*When* processed
*Then* no follow-up is scheduled; call chain is complete.

*Given* Velents returns `NOT_ACHIEVED` or `NO_ANSWER`
*When* processed
*Then* a new Lama follow-up is scheduled automatically (max **3 follow-ups** total).

*Given* a Lama call already exists for the same `TalentSelection`
*When* a duplicate dispatch is attempted
*Then* the job detects the existing call and does not create a duplicate.

*Given* the talent's profile language is Arabic
*When* the call payload is built
*Then* `language: 'ar'` is passed to Velents so Lama speaks Arabic.

**Edge Cases:**
- Talent has no phone number → call skipped; logged; admin notified
- Phone fails libphonenumber validation → call skipped; error logged
- Status reverts before call is placed → job validates status before initiating; skips if stale
- Follow-up chain reaches 3 → no further calls; admin must manually intervene via `php artisan prompt:trigger-ai-call --agent=lama --selection={id}`
- Talent calls back inbound after Lama call → inbound call linked via `inbound_on_id`; if inbound ACHIEVED → suppresses remaining Lama follow-ups

**Dependencies:**
- `app/Enums/PromptBot.php`
- `app/Observers/TalentSelectionPostCommitObserver.php` (line 48)
- `app/Jobs/ScheduleSelectionPromptCall.php`
- `app/Console/Commands/InitiatePromptCalls.php` (every 1 min)
- `app/Services/External/VelentsCalls/VelentsCallsService.php`
- `config/velents-calls.php`

**Technical Notes:**
- `PromptCall.is_followup = true` for follow-ups; `follow_up_on_id` links to parent
- `PromptCall.output_status` values: `ACHIEVED` | `NOT_ACHIEVED` | `NO_ANSWER`
- Manual override: `php artisan prompt:trigger-ai-call --agent=lama --selection={id}`

**Missing Tracking Events:**
- `lama_call_scheduled` — `{ talent_id, selection_id, is_followup: boolean, attempt_number: number }` ❌
- `lama_call_initiated` — `{ talent_id, language: 'en' | 'ar' }` ❌
- `lama_call_achieved` ❌
- `lama_call_not_achieved` — `{ reason: 'not_achieved' | 'no_answer' }` ❌
- `lama_follow_up_triggered` — `{ attempt_number: 1|2|3 }` ❌

**KPIs:** Lama answer rate, follow-up escalation rate, salary/availability update rate within 24h of ACHIEVED call, avg attempts before action taken

---

### US-2402 — Ghada: AI Call for Interview Slot Selection / Reschedule Confirmation

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio recruiter, I want the system to call a talent via the Ghada AI agent when they need to select an interview slot or confirm a reschedule so that scheduling completes without recruiter involvement.

**Acceptance Criteria:**

*Given* a `TalentSelection` status changes to `TalentPending`
*When* the observer fires
*Then* `ScheduleSelectionPromptCall::dispatch($selection, PromptBot::Ghada())` is dispatched.

*Given* a `TalentSelection` status changes to `ClientReschedule` (client rescheduled; talent must confirm)
*When* the observer fires
*Then* a Ghada call is dispatched to remind the talent to confirm one of the client's proposed slots.

*Given* Ghada's result is `NOT_ACHIEVED` or `NO_ANSWER`
*When* processed
*Then* a follow-up Ghada call is scheduled — up to **3 follow-ups** maximum.

*Given* a Ghada call dispatch is attempted but status is neither `TalentPending` nor `ClientReschedule`
*When* `ScheduleSelectionPromptCall` validates
*Then* the call is not created (guard enforced in job).

*Given* the talent selects a slot before the Ghada call is placed
*When* the job runs
*Then* status is no longer valid; call is skipped.

**Edge Cases:**
- Talent selects slot after call is initiated but before it completes → Ghada script should handle "I may have already done it" gracefully
- `ClientReschedule` and `TalentPending` both fire in quick succession for same selection → dedup ensures only one active Ghada call per selection exists at a time
- Ghada call stuck 24–48h without response → `FollowUpAiIssuePromptCalls` schedules next-day follow-up
- Inbound response received (talent calls back) → if ACHIEVED, suppresses remaining Ghada follow-ups

**Dependencies:**
- `app/Observers/TalentSelectionPostCommitObserver.php` (lines 72 + 131)
- `app/Jobs/ScheduleSelectionPromptCall.php` — Ghada guard: status must be `TalentPending` OR `ClientReschedule`
- `app/Jobs/VelentsPromptCallResponseProcessJob.php`
- `app/Console/Commands/FollowUpAiIssuePromptCalls.php` (every 10 min)
- `app/Console/Commands/NotifyAiIssuePromptCallsOnSlack.php` (every 10 min)

**Technical Notes:** Ghada handles **two** distinct trigger states — both route through the same `ghada` bot value sent to Velents.

**Missing Tracking Events:**
- `ghada_call_scheduled` — `{ talent_id, selection_id, trigger: 'talent_pending' | 'client_reschedule' }` ❌
- `ghada_call_initiated` — `{ talent_id, language: 'en' | 'ar' }` ❌
- `ghada_call_achieved` ❌
- `ghada_call_not_achieved` — `{ reason: 'not_achieved' | 'no_answer' }` ❌
- `ghada_follow_up_triggered` — `{ attempt_number: 1|2|3 }` ❌

**KPIs:** Ghada answer rate, slot selection rate within 2h of ACHIEVED call, reschedule confirmation rate, avg attempts before talent acts

---

### US-2403 — Follow-Up Escalation & Issue Detection (Both Bots)

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As a Squadio recruiter, I want the system to automatically escalate follow-up calls and alert me when calls are stuck so no action item is ever dropped.

**Acceptance Criteria:**

*Given* a call result is `NOT_ACHIEVED` or `NO_ANSWER` and fewer than 3 follow-ups exist
*When* `VelentsPromptCallResponseProcessJob` runs
*Then* a new follow-up PromptCall is created with `is_followup = true`, `follow_up_on_id` = parent call ID.

*Given* a call chain has reached 3 follow-ups
*When* the 3rd follow-up also fails
*Then* no further calls are created; the admin dashboard shows the chain as exhausted; manual recruiter action required.

*Given* `FollowUpAiIssuePromptCalls` runs (every 10 minutes)
*When* it finds calls with `initiated_at` 24–48h ago and `output_status IS NULL`
*Then* it schedules a next-day follow-up (initiated_at + 1 day, constrained to 9 AM–7 PM talent TZ) and sets `action_taken = false`.

*Given* `NotifyAiIssuePromptCallsOnSlack` runs (every 10 minutes)
*When* it finds calls with `initiated_at < 2h ago` and `output_status IS NULL` with no Slack notification today
*Then* `AiCallsNotifyHasIssueOnSlackJob` is dispatched — once per call per day maximum.

**Cron Schedule:**

| Command | Frequency | Purpose |
|---|---|---|
| `InitiatePromptCalls` | Every **1 min** | Places scheduled calls via Velents |
| `FollowUpAiIssuePromptCalls` | Every **10 min** | Recovers calls stuck 24–48h |
| `NotifyAiIssuePromptCallsOnSlack` | Every **10 min** | Slack alert for calls stuck 2h |

**Edge Cases:**
- Calls outside 9 AM–7 PM window → pushed to next available business-hours slot in talent's TZ
- Talent inbound call received → `inbound_on_id` links to outbound; if ACHIEVED, suppresses all remaining follow-ups for chain
- Multiple stuck calls same talent same day → one Slack alert per call per day (dedup enforced)

**Dependencies:**
- `app/Jobs/VelentsPromptCallResponseProcessJob.php`
- `app/Console/Commands/FollowUpAiIssuePromptCalls.php`
- `app/Console/Commands/NotifyAiIssuePromptCallsOnSlack.php`
- `app/Console/Commands/ManuallyTriggerAiCallsCommand.php` (manual override)
- `app/Jobs/VelentsInboundCallResponseProcessJob.php`

**PromptCall Database Schema:**

| Column | Type | Description |
|---|---|---|
| `bot` | enum | `lama` \| `ghada` \| `inbound` |
| `scheduled_at` | datetime (UTC) | When to place the call |
| `initiated_at` | datetime (UTC) | When call was actually placed |
| `output_status` | enum | `ACHIEVED` \| `NOT_ACHIEVED` \| `NO_ANSWER` |
| `is_followup` | boolean | True for follow-up calls |
| `follow_up_on_id` | FK | Links to parent PromptCall |
| `inbound_on_id` | FK | Links inbound to triggering outbound |
| `language` | string | `en` \| `ar` (auto-detected) |
| `action_taken` | boolean | False when set by stuck-call recovery |
| `phone` | string | Talent's mobile number |

---

### US-2404 — Admin Monitoring of AI Agent Calls (Lama & Ghada)

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to monitor all Lama and Ghada AI call activity so I can track effectiveness and see when calls are stuck or exhausted.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/ai-call-results`
*When* the page loads
*Then* KPI cards show: Calls to Update Salary & Availability (Lama) and Calls to Select Slots (Ghada) — each broken down by: Scheduled, Initiated, Answered, Unreachable/No Answer.

*Given* a follow-up chain reaches 3 attempts without success
*When* the admin views the call in the dashboard
*Then* an indicator shows "Max follow-ups reached — manual action required."

*Given* a call is stuck (no output_status after 2h)
*When* Slack is notified
*Then* the Slack message links to the PromptCall record for quick admin access.

**Edge Cases:**
- High unreachable rate in a specific country → surface as reportable metric for ops
- Language split (Arabic vs English) → show in KPI breakdown to identify coverage gaps

**Dependencies:** `/dashboard/ai-call-results`, `PromptCall` model, `VelentsCallsCallbackController`, admin role guard

---

### US-2405 — Admin Monitoring of AI OTP Verification Calls

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** Medium

**User Story:**
> As an admin, I want to monitor AI-powered OTP verification calls so I can track delivery success and identify issues.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/ai-agent-otp`
*When* the page loads
*Then* OTP call results are displayed: sent count, answered, failed, delivery success rate.

*Given* an OTP call fails after all retries
*When* the failure is confirmed
*Then* the talent is notified to use email OTP as fallback; the failure is logged and visible to admin.

**Edge Cases:**
- OTP call to unsupported country → fallback to email OTP immediately; log country restriction
- OTP call made but talent already verified via email → mark as redundant; no re-verification needed

**Dependencies:** `/dashboard/ai-agent-otp`, Velents OTP call API, Twilio

---

## EP-24B: AI Interviews Bot

> **Context:** An AI bot conducts fully automated interviews as part of the automatching journey. The bot performs persona analysis, records the entire interview, generates a full transcript, and automatically updates the interview status — triggering the client feedback email with no recruiter involvement. Officially live as of Q2.

---

### US-2404 — AI Bot Conducts Automated Interview

**Epic:** EP-22 | **Category:** `EXISTING` | **Priority:** Critical

**User Story:**
> As a Squadio recruiter, I want the AI bot to conduct the interview automatically so the evaluation process scales without requiring my direct involvement.

**Acceptance Criteria:**

*Given* an AI interview is scheduled (via automatching or admin-initiated)
*When* the scheduled time arrives
*Then* the Velents AI bot joins the interview session and begins conducting the interview with the talent and/or client.

*Given* the AI bot is conducting the interview
*When* the session is in progress
*Then*:
- Persona Analysis runs continuously, differentiating between talent and client participants
- The entire session is **recorded** (audio/video)
- A **full transcript** is generated in real time

*Given* the interview ends (naturally or via timeout)
*When* the session concludes
*Then* the interview status is automatically set to one of:
  - `Interview Completed` (both parties participated)
  - `Talent No Show` (talent did not join within the no-show window)
  - `Client No Show` (client did not join within the no-show window)

*Given* the status is set to `Interview Completed`
*When* the status is persisted
*Then* the **client feedback email is automatically triggered** — requesting the client's accept/reject decision — with no recruiter action required.

**Edge Cases:**
- Both talent and client fail to join → status → `Both No Show` (or system-defined default); admin alerted
- AI bot fails to join at the scheduled time → `Bot Issues & Violations` counter incremented in admin dashboard; admin alerted; interview rescheduled
- Violation: interview not updated within 5 hours → flagged as violation in `/dashboard/ai-bot-response`
- Recording storage: large video files must go to S3; ensure sufficient storage allocation
- Transcript generation fails (Velents API issue) → interview can still be marked complete; log transcript failure separately
- Persona analysis misidentifies roles (talent identified as client or vice versa) → flag for admin review; do not silently proceed
- Partial session (one party drops mid-interview) → determine threshold for "Completed" vs "Incomplete"
- Network interruption during recording → incremental storage required; session must not be lost entirely

**Dependencies:** Velents AI Interview Bot API, `VelentsMeetingCheckSyncJob` (health check), `TalentSelection` state machine, S3 (recording storage), client feedback email trigger (`TalentSelectionClientFeedbackJob`)

**Technical Notes:**
- Admin monitoring dashboard at `/dashboard/ai-bot-response`
- KPI cards: Interviews Conducted, Completed, No Shows (client/talent/unknown), Bot Issues & Violations
- Violation = interview not updated within 5 hours (confirmed from codebase)
- Status updates are automated — no recruiter action required
- Client feedback email is triggered automatically on `Interview Completed` status — **closing the full interview loop without human intervention**

**Missing Tracking Events:**
- `ai_interview_started` — `{ selection_id, interview_type: 'ai_bot' }` ❌
- `ai_interview_completed` — `{ selection_id, outcome: 'completed' | 'talent_no_show' | 'client_no_show' }` ❌
- `ai_interview_violation_detected` — `{ selection_id, hours_without_update: number }` ❌
- `ai_interview_transcript_generated` — `{ selection_id, word_count: number }` ❌
- `ai_feedback_email_auto_triggered` — `{ selection_id, triggered_at: timestamp }` ❌

**KPIs:**
- AI interview completion rate (Completed / Total Conducted)
- No-show rate: talent vs client
- Bot violation rate (not updated within 5h / Total)
- Recruiter intervention rate (how often recruiter must manually intervene after AI session)
- Client feedback response rate after automated email (email triggered → feedback submitted)
- Time from interview complete → feedback submitted (target: < 24h)

---

### US-2405 — Admin Monitoring of AI Interview Bot Sessions

**Epic:** EP-24 | **Category:** `EXISTING` | **Priority:** High

**User Story:**
> As an admin, I want to monitor all AI interview bot sessions so I can track performance, catch violations, and intervene when needed.

**Acceptance Criteria:**

*Given* an admin visits `/dashboard/ai-bot-response`
*When* the page loads
*Then* KPI cards show: Interviews Conducted, Completed, No Shows (talent / client / unknown), Bot Issues & Violations.

*Given* the admin applies filters
*When* filtering by candidate name, interviewer name, date range, status, or violated flag
*Then* the table updates to show matching sessions.

*Given* a session has a violation (not updated within 5 hours)
*When* the admin views the table
*Then* a "Violated" badge is shown on the row, with the bot's last update timestamp and duration since last update.

*Given* violation count exceeds a configurable threshold in a given period
*When* detected
*Then* a Slack alert is sent to the ops channel — admin does not need to proactively check the dashboard.

**Edge Cases:**
- Violation window (5h) must use UTC server time — not admin browser timezone
- Multiple violations for same talent in one day → each counted separately; escalation logic may differ

**Dependencies:** `/dashboard/ai-bot-response`, Velents webhook, admin role guard, configurable violation threshold

**Enhancement Needed (MISSING):** Automated Slack alert on violation threshold breach — currently only visible by manually checking the dashboard.

---
# Missing GA4 Tracking Events (Full Audit)

| Event Name | Trigger | Status | Priority |
|---|---|---|---|
| `page_view` (landing) | Visitor loads `/` | ❌ | High |
| `cta_click` | CTA on marketing pages | ❌ | High |
| `talent_signup_started` | Talent opens signup form | ✅ | — |
| `talent_signup_completed` | OTP verified | ✅ | — |
| `otp_resend_requested` | Resend OTP clicked | ❌ | Medium |
| `otp_verification_failed` | Wrong/expired OTP | ❌ | Medium |
| `social_login_attempted` | Google/LinkedIn button clicked | ❌ | High |
| `social_login_success` | OAuth login completes | ❌ | High |
| `login_success` | OTP login completed | ❌ | High |
| `wizard_step_completed` | Each wizard step (1–5) saved | ❌ | **Critical** |
| `wizard_abandoned` | User exits wizard early | ❌ | **Critical** |
| `matching_viewed` | Client views matching page | ❌ | High |
| `talent_card_clicked` | Client clicks talent card | ❌ | High |
| `filter_applied` | Client applies filter | ❌ | Medium |
| `interview_list_viewed` | User views interview list | ❌ | High |
| `interview_accepted` | Talent accepts interview | ❌ | **Critical** |
| `interview_rejected` | Talent rejects interview | ❌ | **Critical** |
| `interview_reschedule_proposed` | Either party proposes reschedule | ❌ | High |
| `interview_feedback_submitted` | Client submits post-interview decision | ❌ | **Critical** |
| `contract_renewal_accepted` | Either party accepts renewal | ❌ | High |
| `contract_renewal_rejected` | Either party rejects renewal | ❌ | High |
| `invoice_payment_initiated` | Client clicks Pay | ❌ | High |
| `invoice_payment_success` | Noon callback success | ❌ | High |
| `invoice_payment_failed` | Noon callback failure | ❌ | High |
| `nomination_inquiry_sent` | Client sends inquiry on nomination | ❌ | Medium |
| `calendly_booking_completed` | Client completes Calendly booking | ❌ | High |
| `assessment_report_viewed` | Client/admin opens assessment report | ❌ | Medium |
| `tour_guide_started` | Intro.js tour triggered | ❌ | Low |
| `tour_guide_completed` | Tour finished | ❌ | Low |

---

# KPIs & Success Metrics

## Talent Acquisition Funnel

| Metric | Definition | Target |
|---|---|---|
| Signup Conversion Rate | Site Visitors / Registered Talents | > 15% |
| Wizard Completion Rate | Wizard Started / Completed | > 70% |
| Per-Step Drop-off Rate | Abandonment at each of 5 wizard steps | < 20% per step |
| Time to Profile Complete | Registration → Wizard Complete | < 30 min |
| Assessment Completion Rate | Invited / Completed | > 60% |
| Video Interview Completion Rate | Invited / Completed | > 75% |
| Talent Qualification Rate | Assessed / Qualified | By role benchmark |

## Client Hiring Funnel

| Metric | Definition | Target |
|---|---|---|
| Meeting Booking Rate | Wizard Started / Meeting Booked | > 80% |
| Matching Engagement Rate | Page Views / Profiles Clicked | > 50% |
| Interview Request Rate | Profiles Viewed / Interview Requested | > 20% |
| Interview Acceptance Rate (Talent) | Requests Sent / Accepted | > 80% |
| Interview Completion Rate | Accepted / Completed | > 90% |
| Post-Interview Offer Rate | Completed / Client Accepts Talent | > 30% |
| Contract Renewal Rate | Renewals Due / Renewed | > 70% |

## Operational

| Metric | Definition | Target |
|---|---|---|
| ClickUp Sync Success Rate | Jobs Dispatched / Successfully Synced | > 99% |
| FAI.sa Invoice Match Rate | FAI Invoices / Matched to Local | > 95% |
| Velents Score Sync Lag | Webhook received → Profile updated | < 5 min |
| AI Interview Violation Rate | Violations / Total AI Sessions | < 5% |
| Slack Notification Failure Rate | Failed Jobs / Total Slack Jobs | < 1% |
| Rescheduled Interview Resolution Time | Reschedule proposed → Confirmed | < 48h (target) |

---

---

# Scalability & UX Improvements (Prioritized)

## Critical
1. **Automate FAI.sa sync** (TD-03) — Add daily cron. Remove ZATCA compliance dependency on manual commands.
2. **Velents idempotency** (TD-01) — Add `VelentsWebhook` table to prevent duplicate score processing.
3. **Invoice payment → FAI.sa auto-sync** (TD-12) — Queue sync job inside Noon payment callback handler.

## High
4. **Reschedule expiry escalation** (TD-04) — `ExpireIgnoredRescheduleJob`: 24h reminder, 48h auto-alert to ops. Prevents indefinitely stalled interviews.
5. **Backend salary + GOSI validation** (TD-07) — Move from front-end to API layer; business rule must not be bypassable.
6. **Qualification rule enforcement** (TD-02) — Add server-side check in `UserAssessmentService`.
7. **GA4 event implementation** (TD-14) — Start with wizard funnel + interview funnel (Critical events first).
8. **ClickUp sync visibility** (TD-15) — Admin dashboard widget: last sync time, pending/failed job count (last 24h).

## Medium
9. **Filter state in URL params** (TD-09) — Admin filter state stored in URL query params (bookmark/share support).
10. **Past interviews tab** (TD-05) — Implement fully or remove dead code.
11. **Notification preferences UI** — Backend supports per-type preferences; build simple UI.
12. **Ambiguous FAI.sa multi-match** (TD-13) — Flag for manual finance review instead of silent auto-pick.

## Low
13. **Affinda CV parsing timeout** — 30s timeout + fallback to manual entry.
14. **Admin analytics pre-aggregation** — Daily snapshot Artisan command to avoid slow real-time queries.
15. **BringBuddy referral model verification** (TD-10) — Investigate and build if missing.
16. **Client wizard re-enablement** (TD-06) — Gradual rollout; start with Step 2 (About Project).


---

# Technical Debt Register

| ID | Issue | Severity | Recommended Action |
|---|---|---|---|
| TD-01 | **Velents webhook has no idempotency guard** | Critical | Add `VelentsWebhook` model with `is_processed` flag (mirror ClickUp pattern) |
| TD-02 | **Qualification "cannot unqualify passed exam" is UI-only** | High | Add server-side validation in `UserAssessmentService` |
| TD-03 | **FAI.sa sync is a manual artisan command — no cron** | Critical | Add scheduled cron: `fai:sync-invoices --date-from=yesterday` (daily) |
| TD-04 | **No escalation when rescheduled interview is ignored** | High | Add `ExpireIgnoredRescheduleJob` triggered 48–72h after status enters `client_reschedule` or `talent_reschedule` |
| TD-05 | **Past interviews tab hidden via `v-if` — not protected** | Medium | Implement feature fully or remove dead code; hidden ≠ protected |
| TD-06 | **Client wizard feature-flagged to 1 step** | High | Plan progressive re-enablement; document workaround (edit-request) in onboarding flow |
| TD-07 | **GOSI disclaimer and minimum salary enforced front-end only** | High | Add server-side enforcement in talent profile API |
| TD-08 | **Admin analytics has no query caching** | Medium | Add pre-aggregation daily job or MySQL summary tables for large date ranges |
| TD-09 | **Admin filter state not persisted in URL** | Medium | Sync filter state to URL query params for shareability/bookmark support |
| TD-10 | **BringBuddy referral backend model unclear** | Medium | Verify/create `Referral` model and attribution logic; route exists but backend unclear |
| TD-11 | **Slack notification failures are silent** | High | Add dead-letter queue + Sentry capture on Slack job failure |
| TD-12 | **Invoice FAI.sa sync not triggered on Noon payment** | Critical | Queue FAI.sa sync job in Noon payment webhook callback handler |
| TD-13 | **Ambiguous multi-match in FAI.sa algorithm** | Medium | Flag ambiguous matches for manual finance review instead of silent auto-picking |
| TD-14 | **GA4 tracking gaps across interview + contract funnels** | High | Implement missing tracking events per story (listed above) |
| TD-15 | **ClickUp sync failures not surfaced to ops team** | High | Add ClickUp sync health widget to admin dashboard + Slack alert on job failure |
| TD-16 | **AI call opt-out not enforced** — no talent-level opt-out mechanism confirmed | High | Add `ai_calls_opted_out` boolean to talent profile + API to set preference; enforce in `VelentsCallJob` |
| TD-17 | **AI call minimum interval not enforced** — multiple notifications could trigger back-to-back calls | Medium | Add per-talent cooldown (e.g., 2h minimum between calls) in `VelentsCallJob` dispatch logic |
| TD-18 | **AI interview recording storage not confirmed on S3** — large video files may hit local storage limits | High | Confirm S3 path for recording files; add storage monitoring alert |
| TD-19 | **Persona analysis misidentification has no fallback** — if AI misidentifies roles, no alert or flag | Medium | Add confidence score threshold; flag low-confidence persona analyses for admin review |
| TD-20 | **Automatching `interview_feature_flag` toggle lacks audit log** — financial/process impact action | Medium | Log all BD-user toggle events with `who`, `when`, and previous state |
| TD-21 | **Profile completion % calculation location unverified** — may be front-end only | High | Confirm or move calculation to `ProfileCompletionService` on backend; add dedicated endpoint |
| TD-22 | **Affinda parsed skill matching to Squadio taxonomy unconfirmed** — mismatch could yield lost skills | Medium | Implement fuzzy-match or manual confirmation step for unmatched Affinda skills |
| TD-23 | **WhatsApp OTP requires Meta pre-approved template** — operational prerequisite not just code | High | Initiate Meta/Twilio WhatsApp Business approval process before sprint starts |

---

# EPIC EP-25: Xero Accounting Integration

> **Context:** Xero is Squadio's accounting platform for international (non-Saudi) invoices. Integration is backend-only (Laravel). Key capabilities: contact sync, invoice sync, OAuth2 authentication with credential store, Slack alerting on errors. Saudi clients use FAI.sa (EP-17) instead.

---

### US-2501 — Xero OAuth2 Authentication & Credential Store

**Epic:** EP-25 | **Category:** `EXISTING` | **Priority:** Critical | **Delivered:** April 2026

**User Story:**
> As a Squadio finance operations system, I want Xero authentication tokens to be securely stored and auto-refreshed so that Xero sync jobs never fail due to expired credentials.

**Acceptance Criteria:**

*Given* Xero OAuth2 tokens are obtained
*When* stored
*Then* tokens are written to the configured `FileStore` (local) or `RemoteFileStore` (cloud/S3) based on the `APP_ENV` environment variable.

*Given* an access token is near expiry
*When* a Xero API call is made
*Then* the token is automatically refreshed and the new token persisted to the store without manual intervention.

*Given* the application is running in a cloud environment (non-local)
*When* the credential store is initialised
*Then* `RemoteFileStore` is used automatically; local file system is not relied upon.

*Given* a token refresh fails
*When* the Xero API call is attempted
*Then* a Slack alert is sent to the finance team with the error context; the job is retried with exponential backoff.

**Edge Cases:**
- Multiple Xero organisations configured → credential store keys are org-specific; no cross-org token bleed
- Concurrent jobs attempting token refresh → only one refresh wins; others wait and re-read the new token
- `RemoteFileStore` unavailable → fallback to local store with Slack warning

**Dependencies:**
- `XeroFileStore.php` (custom implementation), `RemoteFileStore.php`
- `XeroOrganisation` model — `configurable`, `is_active` flags
- `config/xero.php` — `credential_store` key

**Technical Notes:**
- `XeroOrganisation::getXeroUrlAttribute()` return type enforced as `string`
- Organisations are configurable per env — allows multi-tenant Xero setup

---

### US-2502 — Xero Contact Synchronisation

**Epic:** EP-25 | **Category:** `EXISTING` | **Priority:** High | **Delivered:** April 2026

**User Story:**
> As a Squadio finance operations system, I want client contacts to be automatically synchronised with Xero so that invoices can be issued to the correct contact without manual data entry.

**Acceptance Criteria:**

*Given* a new client contact is created or updated in Squadio
*When* the `XeroContactSyncJob` runs
*Then* the contact is upserted in Xero with correct name, email, and billing details.

*Given* a contact has no AUTHORISED or PAID invoices in Xero
*When* `XeroContactSyncJob` is dispatched for that contact
*Then* the job is **skipped** — no API call is made to Xero (performance optimisation).

*Given* a contact sync fails due to a Xero API error
*When* the error is a business logic error (e.g., duplicate contact)
*Then* a Slack alert is sent to the finance channel with the contact ID and error detail.

**Edge Cases:**
- Contact email changes in Squadio → Xero contact updated; existing invoices remain linked
- Contact deleted in Squadio → Xero contact is **not** deleted (invoices must remain accessible)
- `XeroSyncContactsCommand` with `--ids` option → IDs cast via `array_strval()` to prevent type mismatch

**Dependencies:**
- `XeroContactSyncJob`, `XeroSyncContactsCommand`
- `XeroOrganisation` model
- Xero Contacts API (`/Contacts`)

**Technical Notes:**
- `array_strval()` replaces `array_map('strval', ...)` in both sync commands for cleaner type casting

---

### US-2503 — Xero Invoice Synchronisation (FAI Data Mapping)

**Epic:** EP-25 | **Category:** `EXISTING` | **Priority:** Critical | **Delivered:** April 2026

**User Story:**
> As a Squadio finance operations system, I want Xero invoices to be matched and mapped using FAI (Financial Account Info) data so that invoice records are accurate and reconcilable without manual lookup.

**Acceptance Criteria:**

*Given* a new invoice is created in Squadio
*When* the Xero sync job runs
*Then* the invoice is matched to the correct Xero contact using FAI name and reference number; the `fai_short_name` and `fai_reference_number` are resolved from `ClientProject` FAI data.

*Given* a Xero invoice is created successfully
*When* the sync completes
*Then* the local invoice record is updated with the Xero invoice ID and a link to the Xero invoice URL.

*Given* a Xero business logic error occurs during invoice sync (e.g., duplicate invoice, locked period)
*When* the error is caught
*Then* a Slack alert is sent to the `#xero-errors` channel with the invoice ID, error message, and Xero organisation context.

*Given* an invoice sync command runs with status filters
*When* statuses are passed as command arguments
*Then* `array_strval()` ensures values are correctly typed before filtering; no type-mismatch errors occur.

**Edge Cases:**
- FAI data missing for client project → invoice sync skipped; finance team alerted
- Xero invoice already exists (duplicate) → update rather than create; detect via Xero invoice reference
- Invoice in a locked Xero period → skip with warning; do not error entire job

**Dependencies:**
- `XeroSyncInvoicesCommand`, `XeroInvoiceSyncJob`
- `ClientProject` model — `fai_name`, `fai_reference_number` attributes
- Xero Invoices API (`/Invoices`)
- Slack `#xero-errors` webhook

**Technical Notes:**
- `fai_short_name` and `fai_reference_number` removed from `ClientProject` direct attributes — resolved via FAI data layer
- Xero scopes updated to new granular format (replaces legacy broad scope)

**MISSING:** Automated reconciliation report comparing Squadio invoices vs Xero invoices — finance currently reconciles manually.

---

---
*Prepared by: Mary (BMAD Senior Product Analyst) — Updated April 2026*
*Validated against: `squadio-portal-backend` | `squadio-portal` | `Squadio-Portal-FE-Dashboard`*
