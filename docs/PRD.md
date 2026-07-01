# StrandBook PRD (Product Requirements Document)

**Project**: StrandBook - Reusable Booking Platform for Hairdressers & Salons  
**Version**: v0.1 (MVP Definition)  
**Date**: July 1, 2026  
**Status**: Draft - In Planning  
**Owner**: Supreme (Portfolio Project)  
**Goal**: Build a professional, production-ready SaaS platform that allows hairdressers to instantly create and manage their own online booking site through a simple GUI. This is the first major portfolio project demonstrating full product lifecycle, full-stack engineering, multi-tenancy, and clean architecture.

---

## 1. Problem Statement

Independent hairdressers, stylists, and small salon owners often rely on phone calls, texts, Instagram DMs, or paper books for appointments. This leads to:
- Double bookings and scheduling conflicts
- No-shows (no automated reminders in v1)
- Lost revenue from after-hours booking requests
- Unprofessional image (no online presence or calendar)
- Time wasted on manual coordination instead of cutting hair

Existing solutions (Booksy, Vagaro, Fresha, Acuity) are often:
- Expensive for solo operators ($20–50+/mo)
- Overly complex with features they don't need
- Generic (not hair-specific or beautifully simple)

**Opportunity**: A focused, beautiful, affordable tool that gets a hairdresser live with online booking in under 15 minutes, with a clear path to add advanced features later.

---

## 2. Solution Overview

**StrandBook** is a multi-tenant SaaS platform where:
- Hairdressers sign up and use a simple GUI/dashboard to configure their "site" (profile, services, availability).
- A public, shareable booking page is instantly available at `strandbook.app/salon/[unique-slug]`.
- Clients can browse services, pick available time slots, and book without creating an account.
- The platform enforces no double-bookings via smart availability + booking logic.
- Future: Hairdressers can toggle on/off modular features (payments, gallery, reviews, etc.) as they grow.

This is **not** just one booking website. It is a **repeatable platform** for generating and hosting many customized booking experiences from one codebase and deployment.

---

## 3. Target Users & Personas

### Primary User: Hairdresser / Salon Owner ("The Creator")
- **Alex, 34**: Independent stylist renting a chair or working from home studio in NoVA or similar suburban US area. Tech-savvy enough for Instagram but not a power user. Values simplicity, professionalism, and time savings. Hates no-shows and phone tag. Willing to pay small fee or freemium if it brings clients.

**Goals**:
- Set up once and forget (recurring availability).
- Get bookings while sleeping or cutting hair.
- Look modern and bookable to new clients.
- Easy management of schedule from phone.

### Secondary User: Client / Bookee ("The Customer")
- **Jordan, 29**: Busy professional or parent who discovers the hairdresser via Instagram, Google, or referral. Prefers booking at night or on the go without calling.

**Goals**:
- See real availability instantly.
- Book in < 2 minutes.
- Receive clear confirmation.

---

## 4. Business / Portfolio Goals

For this being a **portfolio project**:
- Ship a live, polished, deployed full-stack application that demonstrates senior-level thinking (product scoping, architecture, clean code, documentation).
- Serve as centerpiece for job applications (junior/full-stack/software engineer roles in NoVA/gov contractors).
- Practice real-world patterns: multi-tenancy, auth, complex domain logic (scheduling), configuration-driven UIs, professional tooling (Prisma, type safety, testing mindset).
- Potential real-world validation: Share with local NoVA hairdressers for feedback (future).

Success Metrics (v1):
- A hairdresser can complete onboarding and receive their first booking end-to-end.
- Zero double-bookings possible in the system.
- Clean, accessible, responsive UI that feels premium.
- Comprehensive README + demo video that tells the story.

---

## 5. MVP Scope (v1.0 - "Core Booking Engine")

**Ruthlessly prioritized. Everything else is v1.1+ or stretch.**

### Must Have (Launch Criteria)
1. **Authentication**
   - Hairdressers can sign up with email/password.
   - Login, logout, protected dashboard routes.
   - Session management.

2. **Salon Profile / Site Creation GUI**
   - Onboarding or dashboard form to create/edit:
     - Salon name
     - Auto-generated or editable unique slug (used for public URL)
     - Bio / description
     - Location / address
     - Phone, email (public contact)
   - "Publish" or save instantly makes public page live.

3. **Services Management (CRUD)**
   - Add, edit, delete services.
   - Fields: Name, Duration (minutes), Price ($), Optional description or color tag.
   - At least 3–5 services supported per salon for demo.

4. **Availability Configuration (Simple Recurring)**
   - Set weekly business hours (e.g., Mon–Fri 9:00 AM – 5:00 PM or per-day customization).
   - Define default slot interval (e.g., 30 or 60 minutes) or calculate from service duration.
   - Simple UI: Day toggles + time pickers or range inputs.

5. **Public Booking Page** (`/salon/[slug]`)
   - Beautiful, mobile-friendly landing:
     - Header with salon name, bio, location, contact.
     - Services displayed as selectable cards or list (price + duration visible).
   - **Booking Flow**:
     - Select a service.
     - Choose a date (date picker, prevent past dates).
     - View available time slots for that date (dynamically calculated: fits duration, within availability, no overlap with existing bookings).
     - Select slot.
     - Fill client details form: Full name, email, phone, optional notes.
     - Submit booking.
   - On success: Confirmation page/screen with all details + "Add to Calendar" option (generate .ics or Google Calendar link).

6. **Hairdresser Dashboard** (Protected `/dashboard`)
   - Clean layout with sidebar navigation: Overview | Services | Availability | Bookings | Profile/Settings.
   - **Overview**: Quick stats (upcoming bookings count, this week's total) + recent activity.
   - **Bookings View**: List or table of upcoming appointments (client name, service, datetime, status). Basic actions: Cancel booking (with simple reason or just status change).
   - Services and Availability management UIs (same as creation but edit).
   - Profile editing.

7. **Core Booking Logic (Backend Invariant)**
   - When creating a booking, validate:
     - Slot is in the future.
     - Within salon's availability for that weekday.
     - No overlapping booking already exists for the same time window (considering service duration).
   - Store bookings with start/end timestamps for easy querying.

8. **Basic Polish**
   - Form validation (Zod).
   - Loading states, error toasts, success feedback.
   - Responsive design (works great on mobile).
   - Consistent, professional UI using modern component library.
   - Basic SEO / meta for public pages (salon name in title).

### Explicitly Out of Scope for v1.0
- Payments, deposits, or Stripe integration.
- Automated email/SMS confirmations or reminders (manual confirmation page only for v1).
- Client user accounts (guest booking only).
- Advanced availability (specific date exceptions, blocked times, staff-specific hours, buffer times between appointments).
- Image uploads / logo / gallery (use placeholder or external URL for v1; Supabase Storage possible stretch).
- Theming / color customization beyond basic (or very simple primary color).
- Public salon directory or discovery page (hairdressers share their `/salon/slug` link themselves).
- Analytics beyond basic counts.
- "Add or remove features" toggle system (design data model to support later, e.g., `salon_config` JSON or flags, but do not build UI/logic in v1).
- Multi-staff, multiple locations, packages/deals.
- Custom domains / white-label.
- Super-admin panel (self-serve only; dev can query DB directly if needed).
- Testing in production with real hairdressers (validation later).

**Why this scope?** It delivers a **complete, impressive, working product** that solves the core problem end-to-end. Modularity and advanced features come in v2 after we have a solid foundation and can demo the platform live.

---

## 6. User Flows (High Level)

### Hairdresser Onboarding & Setup Flow
1. Landing page → Sign up (email, password, perhaps name).
2. Email verification (if implemented) or immediate login.
3. Redirect to onboarding wizard or dashboard with "Create your salon profile" prompt.
4. Fill profile form → Save → Slug generated/confirmed.
5. Add 3+ services.
6. Set availability (weekly hours).
7. View public link → Share it.
8. (Optional) Test by booking as "client" in incognito.

### Client Booking Flow
1. Visit shared `/salon/alex-styling` link.
2. Browse services.
3. Pick service → See calendar/date selector.
4. Pick date → See real available slots.
5. Pick slot → Enter details → Confirm.
6. See beautiful confirmation + details.

### Hairdresser Daily Management Flow
1. Login to dashboard.
2. See upcoming bookings at a glance.
3. Manage services or tweak availability if needed.
4. Cancel a booking if client requests change.

---

## 7. Data Model (High-Level ERD)

```mermaid
erDiagram
    USER ||--o{ SALON : "owns (1:1 initially)"
    SALON ||--o{ SERVICE : has
    SALON ||--o{ BOOKING : "receives"
    SALON ||--o{ AVAILABILITY_RULE : "defines recurring hours"
    SERVICE ||--o{ BOOKING : "is booked as"
    BOOKING }o--|| USER : "booked by (optional, guest for v1)"

    USER {
        id uuid PK
        email string UK
        password_hash string
        name string
        created_at timestamp
        updated_at timestamp
    }

    SALON {
        id uuid PK
        user_id uuid FK
        name string
        slug string UK
        bio text
        location string
        phone string
        email string
        created_at timestamp
        updated_at timestamp
    }

    SERVICE {
        id uuid PK
        salon_id uuid FK
        name string
        duration_minutes int
        price_cents int
        description text
        created_at timestamp
    }

    AVAILABILITY_RULE {
        id uuid PK
        salon_id uuid FK
        day_of_week int (0-6)
        start_time time
        end_time time
        is_active boolean
    }

    BOOKING {
        id uuid PK
        salon_id uuid FK
        service_id uuid FK
        client_name string
        client_email string
        client_phone string
        start_time timestamp
        end_time timestamp
        status string (confirmed, cancelled, completed)
        notes text
        created_at timestamp
    }
```

**Notes on v1 simplifications**:
- One user = one salon initially (easy to extend to multi-salon later).
- Availability is simple recurring weekly rules. No per-date overrides in v1.
- Bookings store concrete start/end times (denormalized for easy overlap checks).
- No separate Client table (guest data denormalized into Booking for v1).

---

## 8. Technical Stack & Architecture Decisions

**Recommended Stack (Locked after discussion)**:
- **Full-stack Framework**: Next.js 15 (App Router) + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui (for professional, accessible components)
- **Database**: PostgreSQL (via Neon serverless or Supabase)
- **ORM**: Prisma (excellent migrations, type safety, relations)
- **Auth**: Supabase Auth or Clerk (recommended for speed and polish)
- **Validation**: Zod + React Hook Form
- **Date handling**: date-fns
- **Deployment**: Vercel (preview deployments, easy custom domains later)
- **Task/Issue Tracking**: GitHub Projects (kanban) + Issues
- **Version Control**: Git + conventional commits

**Why this stack?**
- Fast iteration for solo developer with limited daily time.
- End-to-end type safety (Prisma + TS + Zod).
- Modern industry standard (many NoVA/tech jobs use React/Next.js).
- Excellent free tiers and DX.
- Multi-tenant patterns are straightforward with good RLS or query filtering by `salon_id`.
- Your existing PERN knowledge (Node, Postgres, React) maps directly.

**Alternative considered**: Separate Vite React frontend + Express backend (more "classic PERN"). Rejected for v1 because higher boilerplate, slower shipping, more deploy complexity. We can revisit if strong preference.

**Key Architecture Principles**:
- Multi-tenant by design: Every query filters by `salon_id` (or use Supabase RLS).
- Server Components + Server Actions where possible for performance and simplicity.
- Clear separation: `app/(auth)`, `app/(dashboard)`, `app/salons/[slug]`, `components/`, `lib/`.
- Booking engine as pure functions/services that can be tested independently.
- Configuration-ready for future modularity (e.g., `salon.settings` JSON column or dedicated table).

---

## 9. Non-Functional Requirements

- **Performance**: Public pages load fast; booking flow feels instant.
- **Reliability**: Booking creation is atomic and validates conflicts server-side (never trust client).
- **Security**: Proper auth, no data leakage between salons, input sanitization.
- **Accessibility**: Basic keyboard nav, contrast, labels (shadcn helps).
- **Mobile-first**: Critical since many clients book on phones.
- **Maintainability**: Clean code, good naming, comments on complex logic (slot calculation), documented decisions.

---

## 10. Risks & Mitigations

- **Scope creep**: Strict MVP definition + "Is this required for first booking to work?" test for every feature request.
- **Complex booking logic bugs**: Write pure functions + unit tests for slot generation and overlap detection. Seed realistic data.
- **Time availability (school + Sunrise job)**: 30-60 min focused daily sessions. Break tasks into <30 min chunks. Use structured schedule.
- **Learning curve (new libs)**: Prioritize one new thing per iteration. Lots of shadcn + Prisma examples exist.
- **Over-engineering multi-tenancy**: Start simple (filter by user/salon_id). Add RLS or advanced patterns only if needed.

---

## 11. Post-MVP Roadmap (High Level)

**v1.1 (Polish & Retention)**
- Email notifications (Resend free tier) for booking confirmation + reminders.
- Booking cancellation flow (client + hairdresser).
- Improved dashboard calendar view.
- Better empty states, onboarding tooltips.

**v1.2 (Monetization Ready)**
- Stripe integration for deposits or pay-at-book.
- Basic subscription or usage-based billing for hairdressers.

**v2.0 (Modular Platform)**
- Feature flag / module system: Hairdressers toggle "Payments", "Gallery", "Reviews", "Loyalty" etc.
- Each module has its own components, DB schema extensions, and UI sections conditionally rendered.
- This fulfills the original vision of "clients can add or remove features".

**v3+**
- Public salon discovery directory.
- Marketing tools, SEO.
- Mobile apps or PWA.
- AI-assisted scheduling suggestions.
- Multi-staff support.

---

## 12. Open Questions & Decisions Needed

- Exact slot calculation logic (fixed 30min slots vs dynamic per service duration)?
- Timezone strategy for v1 (assume America/New_York or store per salon + convert)?
- Supabase vs Neon + separate auth provider?
- Do we implement basic logo upload in v1 using Supabase Storage?
- Preferred project name (StrandBook is placeholder)?

---

## 13. Appendices

- Competitor analysis (Booksy, Vagaro, Cal.com open source patterns)
- Wireframes / mockups (to be added)
- API endpoint list (to be generated from implementation)
- Success stories / testimonials (future)

**This PRD is a living document.** Update as we learn during implementation. We prioritize shipping a delightful v1 over perfect planning.

---

*Generated as starting point for portfolio project. Refine with real usage and feedback.*
