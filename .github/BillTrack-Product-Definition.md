# Product Definition Document

**MVP Limitations (Deferred to Post-MVP):**
- Real SMS sending (simulated in MVP with browser notifications)
- Recurring bill automation
- Bill attachments/receipts
- Data export/import
- User authentication (data tied to session/device for MVP)

---

**Core Features:**
1. **Bill Input & Tracking:**
   - Users can manually enter and categorize bills.
   - Track payment status (paid/unpaid) and due dates.

2. **SMS Reminders:**
   - Automated SMS reminders for upcoming due dates.
   - Configurable reminder settings (e.g., 1 day before, 3 days before).

3. **Financial Literacy Resources:**
   - Educational content on budgeting, saving, and responsible spending.
   - Interactive tools like savings calculators.

4. **User Profile & Settings:**
   - Manage personal information and preferences.
   - Configure SMS reminder settings and notification preferences.

5. **Feedback & Support:**
   - In-app feedback submission for feature requests and bug reports.
   - Access to customer support via chat or email.

**Data Management:**
- React Context API – Global state management for bills and user data
- Supabase – PostgreSQL database for data persistence with real-time sync
- Zod – TypeScript-first schema validation for forms and data

**Deployment & Hosting:**
- Vercel – Zero-config Next.js hosting with automatic deployments
- Supabase – Managed PostgreSQL database and backend services
- Git/GitHub – Version control and CI/CD pipeline

**Future Integrations (Post-MVP):**
- Twilio API – SMS reminder delivery
- Next.js API Routes – Backend for SMS webhooks and scheduling
- Vercel Cron Jobs – Scheduled reminder checks
- Clerk/Auth0 – User authentication for multi-user features
- Plaid API – Bank account integration

**Why These Technologies?**
- **Next.js:** Modern React framework with excellent DX, built-in optimizations, easy deployment
- **TypeScript:** Prevents bugs with type safety, especially for financial data
- **Tailwind + shadcn/ui:** Rapid UI development with accessible, customizable components
- **Supabase:** Real-time database, built-in auth (for future), generous free tier, PostgreSQL reliability
- **date-fns:** Lightweight, tree-shakeable alternative to Moment.js
- **Vercel:** Best-in-class Next.js hosting with free tier for MVP

**Timeline:**
- **2025-11-20** – Initial product definition completed. Core concept established: visual bill tracker with SMS reminders focusing on financial literacy for young adults. MVP scope defined with 5 core features. Technology stack selected (Next.js 14, TypeScript, Tailwind, shadcn/ui, Supabase). Decision made to use Supabase for data storage to enable real-time sync and easier scaling. SMS will be simulated in MVP and deferred to Post-MVP Phase 2.