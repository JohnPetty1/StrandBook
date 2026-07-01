# StrandBook Development Roadmap

**Project**: StrandBook - Hairdresser Booking Platform (Portfolio SaaS)  
**Approach**: Agile, iterative, small daily sessions (30-60 min)  
**Tracking**: GitHub Projects (Kanban board) + Issues + this living document  
**Philosophy**: Ship early, ship often. Every session ends with tangible progress (code committed, doc updated, or decision made). Ruthless scope control for v1.

---

## Overall Timeline Estimate (Realistic for 30-60 min/day)

- **Consistent pace**: 5–6 days/week × 45 min avg = ~4 hours/week.
- **v1 Live & Polished**: 6–10 weeks (depending on learning new tools like shadcn, Prisma, date-fns slot logic).
- **Buffer**: Built in for school, work at Sunrise, life, and unexpected complexity in booking engine.
- **Milestones** marked with ✅ (shipped) or dates.

**Key Principle**: We do **not** build everything in the PRD at once. We build the thinnest vertical slice that delivers end-to-end value, then expand.

---

## Phase 0: Planning, Setup & Foundation (Week 1 — Sessions 1-5)

**Goal**: Have a runnable Next.js app with Prisma connected to a real Postgres DB, basic folder structure, auth boilerplate started, and clear backlog.

### Session 1 (Today - July 1, 2026): Alignment & Kickoff (30-60 min)
- [ ] Confirm project name (StrandBook placeholder — decide final).
- [ ] Review & lock MVP scope from PRD.
- [ ] Lock tech stack (Next.js 15 + TS + Tailwind + shadcn/ui + Prisma + Neon/Supabase).
- [ ] Create GitHub repo (public for portfolio visibility).
- [ ] Run `create-next-app`, install core deps (Prisma, Zod, date-fns, lucide-react, sonner, react-hook-form, @hookform/resolvers).
- [ ] Init shadcn/ui.
- [ ] Create initial folder structure.
- [ ] Copy PRD.md and ROADMAP.md into repo `docs/`.
- [ ] Initial commit + push.
- [ ] Create GitHub Project board (columns: Backlog | Todo | In Progress | Done).
- [ ] Create first issues from this roadmap.
- **Output**: Running dev server, repo live, docs committed.

### Session 2: Database & Prisma Setup
- [ ] Create free Neon.tech (or Supabase) project → get connection string.
- [ ] Configure `.env`, `.env.example`.
- [ ] Write initial Prisma schema (User, Salon, Service, AvailabilityRule, Booking) based on PRD ERD.
- [ ] Run `prisma migrate dev --name init`.
- [ ] Create seed script (`prisma/seed.ts`) with 1-2 sample salons + services + availability + a couple bookings.
- [ ] `prisma db seed` and verify in Prisma Studio or DB client.
- [ ] Create `lib/prisma.ts` singleton client.
- [ ] Basic TypeScript types from Prisma.
- **Output**: Working DB connection, seeded data, schema committed.

### Session 3: Auth Foundation
- [ ] Choose & integrate auth (Supabase Auth recommended for speed or Clerk).
- [ ] Set up middleware for protected routes (`/dashboard`).
- [ ] Create auth pages or components: SignUp, SignIn, with form validation (Zod + RHF).
- [ ] On signup: Create User + auto-create empty Salon record (or prompt later).
- [ ] Session handling, redirect logic after login.
- [ ] Basic "My Salon" or onboarding prompt on first dashboard visit.
- **Output**: Working email/password auth flow (test in dev). Protected dashboard page exists (even if empty).

### Session 4: Project Structure & Core UI Shell
- [ ] Finalize app router structure:
  - `app/(marketing)` or root landing
  - `app/(auth)` — signin/signup
  - `app/(dashboard)` — protected layout + sidebar
  - `app/salons/[slug]` — public booking page (dynamic)
  - `components/ui/` (from shadcn)
  - `components/booking/`, `components/dashboard/`
  - `lib/` (utils, prisma, auth, booking-engine.ts)
  - `types/`
- [ ] Create root layout with Toaster (sonner), Navbar (simple for v1: logo + login/dashboard link).
- [ ] Dashboard layout with sidebar nav (Overview, Services, Availability, Bookings, Profile).
- [ ] Basic responsive styling.
- [ ] Add README.md with project description, tech stack, how to run, screenshots placeholder.
- **Output**: Clean, navigable skeleton app. Can login and see dashboard shell.

### Session 5: Backlog Population & First Vertical Slice Planning
- [ ] Populate GitHub Project with issues/tasks broken into tiny chunks (< 1 session each where possible).
- [ ] Decide on first end-to-end slice: e.g., "Hairdresser can create salon profile and see it on public page".
- [ ] Document any Architecture Decision Records (ADRs) in `docs/adr/`.
- [ ] Update PRD with any scope tweaks from setup learnings.
- **Output**: Clear, prioritized backlog. Ready to code features.

---

## Phase 1: Core Domain — Salon Profile + Services (Week 2)

**Goal**: Hairdresser can fully create/edit their salon profile and manage services. Public page shows basic info + services list.

### Key Tasks / Issues
- Salon model CRUD (create on signup or dedicated form, edit).
- Public `/salons/[slug]` page that fetches and displays salon + services (read-only for now).
- Services CRUD UI in dashboard (table or nice cards + modal/drawer for add/edit/delete).
- Form validation, optimistic updates or revalidate.
- Slug uniqueness enforcement + nice URL generation (e.g., from name + random suffix if collision).
- Basic error handling & loading skeletons.
- **Milestone**: End-to-end — create salon in dashboard → visit public URL → see profile + services.

---

## Phase 2: Availability & Booking Engine (The Core Logic — Weeks 2-3)

**Goal**: The hardest and most impressive part. Hairdresser sets availability; clients can see and book real available slots without conflicts.

### Key Tasks
- AvailabilityRule model + UI in dashboard (day-of-week toggles, time range pickers per day or global hours for simplicity).
- **Booking Engine Service** (`lib/booking-engine.ts`):
  - Pure functions: `getAvailableSlots(salonId, serviceId, date)` → returns array of {start, end} slots.
  - Logic:
    1. Get salon's availability rules for that weekday.
    2. Generate candidate slots at regular intervals (e.g., every 15/30 min) within open hours.
    3. For each candidate: check if it fits service duration + does not overlap any existing confirmed booking for that salon.
    4. Return only free slots.
  - Overlap detection helper (critical — write tests for edge cases: exact overlap, partial, adjacent, multi-day? but v1 single day).
- Booking model + create booking API/Server Action with full validation (server-side conflict check — never trust client).
- Update public booking page:
  - Service selector (click card → sets selectedService).
  - Date picker (react-day-picker or shadcn calendar or simple input + validation).
  - Dynamic available times grid (fetched or computed when date + service change; use TanStack Query or Server Component).
  - Time slot buttons (disabled if not available).
  - Booking form (RHF + Zod) → submit creates booking.
- Confirmation page/component with details.
- **Tests**: Unit test the booking engine functions with Jest or Vitest (highly recommended for this logic).
- **Milestone**: Full booking flow works: select service/date/slot → book → appears in dashboard bookings list. No double bookings possible.

---

## Phase 3: Hairdresser Dashboard — Bookings Management (Week 3-4)

**Goal**: Hairdresser has visibility and control over their schedule.

### Key Tasks
- Bookings list view in dashboard (table with columns: Date/Time, Client, Service, Status, Actions).
- Filter: Upcoming / Past / All.
- Cancel booking action (update status, perhaps soft delete or reason field).
- Simple stats on Overview (e.g., "Bookings this week: X", "Next appointment: ...").
- Perhaps a mini calendar view (stretch — fullcalendar lib or simple grid).
- Polish: Empty states ("No upcoming bookings — share your link!"), loading, error toasts.
- **Milestone**: Dashboard feels useful for daily operations.

---

## Phase 4: Polish, Testing, Deployment & Launch (Week 4-5)

**Goal**: Production-ready v1 that looks and feels professional.

### Key Tasks
- Comprehensive UI/UX polish: Consistent spacing, typography, colors (calm professional palette — e.g., slate + accent), micro-interactions.
- Mobile responsiveness audit (test on real phone or dev tools).
- Accessibility pass (labels, focus states, contrast).
- Error boundaries, global error page.
- Better onboarding (perhaps a 3-step wizard on first login: Profile → Services → Availability).
- Performance: Optimize images if any, streaming where helpful.
- Basic E2E or component tests if time (Playwright or Testing Library).
- **Deployment**:
  - Connect GitHub to Vercel.
  - Deploy preview on every push.
  - Production deploy.
  - Set up custom domain later if desired (or use `strandbook.vercel.app`).
- **Documentation**:
  - Finalize README.md with:
    - Hero description + live demo link
    - Problem/solution
    - Tech stack + why
    - Architecture overview (Mermaid diagrams)
    - How to run locally (step-by-step)
    - Screenshots / Loom video embed
    - Future roadmap
    - Decisions log / ADRs summary
  - Record 2-4 minute Loom demo video (walk through problem, signup, setup, public booking as client, dashboard management).
- **Portfolio Integration**: Add to personal site/LinkedIn with case study blurb.
- **Milestone**: ✅ **v1 LIVE** — Shareable link that anyone can use to create a salon and book appointments.

---

## Phase 5: v1.1+ Iteration (Post-Launch, Ongoing)

After v1 ships and you have a working demo:
- Add email notifications (Resend).
- Booking cancellation + client self-cancel (with token or email link).
- Improved availability (exceptions, time off blocks).
- Payments (Stripe) — deposits or full payment at booking.
- Logo upload + basic theming (primary color affecting public page).
- Begin modular design: `salon.features` or dedicated module system so future "add/remove features" works cleanly.
- Public directory page (optional discovery).
- Analytics (simple booking trends).
- Talk to 2-3 real hairdressers in NoVA for feedback → prioritize next features.

---

## Daily/Weekly Rituals

- **Start of session**: Review current issue/task, check if blocked, 5 min planning.
- **End of session**: Commit code (or docs), push, update GitHub Project status, note what was done + any learnings/blockers in a journal or PRD updates.
- **Weekly review** (Sunday or dedicated 15 min): What shipped? What slowed us? Adjust next week's focus. Celebrate small wins.
- **When stuck**: Break problem into smaller question. Search docs/examples. Ask specific question in next chat (e.g., "How do I compute overlapping time ranges in JS?").

---

## Backlog Management (GitHub Projects)

Recommended columns:
- **Backlog** (all ideas from PRD + new)
- **Todo** (ready to pick up, small scoped)
- **In Progress** (max 1-2 at a time)
- **Review / Testing**
- **Done** (with date)

Create issues with:
- Clear title + acceptance criteria (e.g., "As a hairdresser, I can add a new service so that it appears on my public page")
- Labels: `frontend`, `backend`, `booking-logic`, `ui`, `auth`, `docs`
- Estimate in "pomodoros" or just small/medium if helpful.

---

## Risk Management & Adjustments

- **If booking logic takes longer than expected**: Simplify availability further (e.g., fixed daily hours, no per-day variation in v1) to ship core booking.
- **If new stack slows progress**: Pair more "research spikes" (30 min to learn one component) with implementation.
- **Life happens (work, school, ADHD management)**: It's okay to have lighter days or skip. Consistency over perfection. The structured roadmap helps restart easily.
- **Scope temptation**: Every new idea goes to "Future / v2" column first. Only promote to current phase if it unblocks the core booking flow.

---

## Success Definition for v1

A stranger can:
1. Go to your deployed site.
2. Sign up as a hairdresser.
3. Create profile + 3 services + set hours.
4. Share the public link.
5. Someone else (or incognito) books a real appointment.
6. The hairdresser sees it in their dashboard.
7. No double bookings are possible.

Everything else is bonus.

---

**This roadmap is a guide, not a contract.** We adapt based on what we learn while building. The most important thing is shipping a working, well-documented project you are proud to show in interviews and to potential users.

Let's start chipping away — one focused session at a time.

*Document created July 1, 2026. Update frequently.*
