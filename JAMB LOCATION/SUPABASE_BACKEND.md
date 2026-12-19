# JAMB LOCATION GOMBE - Supabase Backend Setup

This app currently runs as a local/demo React app (data in `src/data/` + localStorage). The files in this folder add the **real backend foundation** (Supabase + PostgreSQL) described in the PRD.

## 1) Create Supabase project
1. Create a project at https://supabase.com
2. In **Project Settings -> API** copy:
   - Project URL
   - `anon` public key

## 2) Configure the frontend
1. Copy `.env.example` to `.env` in `JAMB LOCATION/`
2. Fill in:
   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_PUBLIC_KEY
   ```
3. Install dependency (already added to package setup): 
   ```bash
   npm install @supabase/supabase-js
   ```
4. Restart `npm run dev`.

> Never put the Supabase `service_role` key in frontend code or `.env` files used by Vite.

## 3) Create database schema
In Supabase **SQL Editor**, run these files in order:
1. `supabase/schema.sql`  - tables, relationships, signup trigger
2. `supabase/rls.sql`     - Row Level Security policies
3. `supabase/seed.sql`    - Gombe centres + sample subjects/courses/questions/announcements
4. `supabase/functions_submit_exam.sql` - secure server-side exam marking RPC (optional but recommended)

## 4) Make an admin user
1. Register a user in the app (or Supabase Auth)
2. In SQL Editor run:
   ```sql
   update public.profiles set role = 'admin' where email = 'you@example.com';
   ```

## 5) What the SQL covers (PRD mapping)
- **Auth/profiles**: `profiles` + trigger on `auth.users` (role defaults to `student`)
- **Centres**: `centres` (state/LGA/town/search fields, lat/lng, approval)
- **CBT**: `subjects`, `questions`, `question_options`
- **Exams/results**: `exams`, `exam_answers`, `results` (+ `submit_exam` RPC for secure marking)
- **Courses**: `courses`, `course_requirements`, `universities`
- **Announcements**: `announcements`
- **Saved items**: `saved_centres`, `saved_courses`
- **Security**: RLS enabled; students read/write only their own private rows; admin writes via `is_admin()`.

## 6) Frontend integration status
Added (ready to wire into UI):
- `src/services/supabase.js` - Supabase client (env-based)
- `src/context/AuthContext.jsx` - auth/session/profile hook

The existing pages still use local demo data so the app keeps working without Supabase. Next integration step is to replace local data/store calls with Supabase queries (auth first, then centres/courses/CBT/results/admin).

## 7) Recommended next build order
1. Auth pages (register/login/logout/forgot password) using `AuthContext`
2. Centres from DB (`centres` table) + admin CRUD
3. Courses/requirements from DB
4. CBT from DB (practice reads; exam uses `submit_exam` RPC)
5. Dashboard from `results`/`exams`
6. Announcements from DB
7. Storage for avatars (`avatars` bucket)
