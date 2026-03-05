# Membership — Beta Implementation Plan

Phase 1 of authentication: invite-code signup, Supabase Auth, all content behind login. Designed to onboard beta testers with minimal friction while keeping the admin in full control.

---

## Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Auth provider | Supabase Auth (email + password) | Already integrated; RLS slots straight in |
| Who can view stories | Logged-in users only | All content behind auth for beta |
| Signup mechanism | Invite code | Admin controls who can join; no open registration |
| Story ownership | Deferred | Admin owns everything for now; revisit post-beta |
| Roles | `admin` / `member` | Simple two-tier for beta |

---

## Current State

- `src/lib/AuthContext.jsx` — skeleton with stub values; app runs in unauthenticated viewer mode
- `src/api/supabaseClient.js` — minimal `createClient()`, no auth config needed (supabase-js v2 handles sessions automatically via `localStorage`)
- `App.jsx` — already wraps app in `<AuthProvider>`, consumes `useAuth()` (isAuthenticated, isLoadingAuth, navigateToLogin) — stubs waiting to be wired
- All routes currently public
- `react-hook-form` + `zod` already installed (use for login/signup forms)

---

## Database Changes

### 1. Enable Email/Password Provider
In Supabase dashboard → Authentication → Providers → Email: enable, disable "Confirm email" for beta ease.

### 2. `profiles` table
Extends `auth.users` — created automatically on first sign-in via a Postgres trigger.

```sql
create table public.profiles (
    id          uuid primary key references auth.users(id) on delete cascade,
    role        text not null default 'member' check (role in ('admin', 'member')),
    display_name text,
    created_at  timestamptz default now()
);

-- Auto-create profile on signup
create or replace function public.handle_new_user()
returns trigger language plpgsql security definer as $$
begin
    insert into public.profiles (id, display_name)
    values (new.id, new.email);
    return new;
end;
$$;

create trigger on_auth_user_created
    after insert on auth.users
    for each row execute procedure public.handle_new_user();

-- RLS
alter table public.profiles enable row level security;
create policy "Users can read own profile"  on public.profiles for select using (auth.uid() = id);
create policy "Admin reads all profiles"    on public.profiles for select using (
    (select role from public.profiles where id = auth.uid()) = 'admin'
);
create policy "Users can update own profile" on public.profiles for update using (auth.uid() = id);
```

### 3. `invite_codes` table

```sql
create table public.invite_codes (
    id          uuid primary key default gen_random_uuid(),
    code        text not null unique,
    created_by  uuid references auth.users(id),
    used_by     uuid references auth.users(id),
    used_at     timestamptz,
    expires_at  timestamptz,
    created_at  timestamptz default now()
);

alter table public.invite_codes enable row level security;
-- Only admin can create/read codes; signup function uses service role
create policy "Admin manages invite codes" on public.invite_codes
    for all using (
        (select role from public.profiles where id = auth.uid()) = 'admin'
    );
```

### 4. RLS — require auth to SELECT stories/chapters/slides

```sql
-- Stories: replace any existing public SELECT policy
drop policy if exists "Public can read stories" on public.stories;
create policy "Authenticated users read stories" on public.stories
    for select using (auth.uid() is not null);

-- Chapters
drop policy if exists "Public can read chapters" on public.chapters;
create policy "Authenticated users read chapters" on public.chapters
    for select using (auth.uid() is not null);

-- Slides
drop policy if exists "Public can read slides" on public.slides;
create policy "Authenticated users read slides" on public.slides
    for select using (auth.uid() is not null);

-- Storage bucket: media
-- In Supabase dashboard → Storage → base44-prod bucket → Policies:
-- change SELECT from public to: (auth.uid() is not null)
```

Store this as `docs/migrations/003-membership.sql`.

### 5. Grant admin role to yourself
After signing up for the first time, run in Supabase SQL editor:

```sql
update public.profiles
set role = 'admin'
where id = (select id from auth.users where email = 'your@email.com');
```

---

## Files to Create / Modify

### New files

| File | Purpose |
|---|---|
| `src/pages/Login.jsx` | Email + password login form |
| `src/pages/Signup.jsx` | Invite code + email + password signup form |
| `src/pages/AdminPanel.jsx` | Generate invite codes, list members |
| `src/components/auth/RequireAuth.jsx` | Route guard — redirects to /Login if not authenticated |
| `src/components/auth/RequireAdmin.jsx` | Admin-only guard — redirects to / if not admin |
| `src/components/layout/UserMenu.jsx` | Logged-in user display + logout button |

### Modified files

| File | Change |
|---|---|
| `src/lib/AuthContext.jsx` | Implement real Supabase Auth — replace stubs |
| `src/App.jsx` | Add /Login, /Signup, /AdminPanel routes; wrap all other routes in `<RequireAuth>` |
| `src/pages/ProjectInterface.jsx` | Add UserMenu; add "Admin" link for admin users |
| `src/components/storymap/StoryMapBanner.jsx` | Add UserMenu component |

---

## Implementation Detail

### `src/lib/AuthContext.jsx` (rewrite)

```jsx
import { createContext, useContext, useEffect, useState } from 'react';
import { supabase } from '@/api/supabaseClient';
import { useNavigate } from 'react-router-dom';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
    const [user,          setUser]          = useState(null);
    const [profile,       setProfile]       = useState(null);
    const [isLoadingAuth, setIsLoadingAuth] = useState(true);
    const navigate = useNavigate();

    useEffect(() => {
        // Restore session on mount
        supabase.auth.getSession().then(({ data: { session } }) => {
            setUser(session?.user ?? null);
            if (session?.user) fetchProfile(session.user.id);
            else setIsLoadingAuth(false);
        });

        // Listen for auth state changes
        const { data: { subscription } } = supabase.auth.onAuthStateChange(
            (_event, session) => {
                setUser(session?.user ?? null);
                if (session?.user) fetchProfile(session.user.id);
                else { setProfile(null); setIsLoadingAuth(false); }
            }
        );
        return () => subscription.unsubscribe();
    }, []);

    const fetchProfile = async (userId) => {
        const { data } = await supabase
            .from('profiles')
            .select('*')
            .eq('id', userId)
            .single();
        setProfile(data);
        setIsLoadingAuth(false);
    };

    const login = (email, password) =>
        supabase.auth.signInWithPassword({ email, password });

    const logout = async () => {
        await supabase.auth.signOut();
        navigate('/Login');
    };

    const navigateToLogin = () => navigate('/Login');

    return (
        <AuthContext.Provider value={{
            user, profile,
            isAdmin:         profile?.role === 'admin',
            isAuthenticated: !!user,
            isLoadingAuth,
            login, logout, navigateToLogin,
        }}>
            {children}
        </AuthContext.Provider>
    );
}

export const useAuth = () => useContext(AuthContext);
```

### `src/components/auth/RequireAuth.jsx`

```jsx
import { useAuth } from '@/lib/AuthContext';
import { Navigate, useLocation } from 'react-router-dom';

export default function RequireAuth({ children }) {
    const { isAuthenticated, isLoadingAuth } = useAuth();
    const location = useLocation();

    if (isLoadingAuth) return <div className="min-h-screen bg-black" />; // black while resolving
    if (!isAuthenticated) return <Navigate to="/Login" state={{ from: location }} replace />;
    return children;
}
```

### `src/pages/Login.jsx` (outline)

- Full-screen dark layout matching app aesthetic
- Email + password fields (react-hook-form + zod)
- On submit: `login(email, password)` from AuthContext
- On success: `navigate(location.state?.from || '/')`
- Link to `/Signup` (invite only — don't advertise it; just "Have an invite code?")
- Error display for wrong credentials

### `src/pages/Signup.jsx` (outline)

- Same aesthetic as Login
- Fields: Invite Code, Email, Password, Confirm Password
- On submit:
  1. Query `invite_codes` where `code = input AND used_by IS NULL AND (expires_at IS NULL OR expires_at > now())`
  2. If not found → "Invalid or already used code"
  3. `supabase.auth.signUp({ email, password })` — this creates the user and fires the trigger to create profile
  4. Mark code as used: `update invite_codes set used_by = user.id, used_at = now() where code = input`
  5. Navigate to `/`
- Note: step 1 query must run as the anon user. RLS on `invite_codes` currently only allows admin. **Solution**: add a separate RLS policy `for select using (used_by is null)` so anyone can check if a code is valid without seeing used codes. Or use a Postgres function with `security definer`.

### `src/pages/AdminPanel.jsx` (outline)

- Route: `/AdminPanel` (wrapped in `<RequireAdmin>`)
- Two sections:

**Invite Codes**
- Button: "Generate Code" → creates a `nanoid(10)` code, inserts into `invite_codes`, displays it
- Table: existing codes — code, created date, used by (email), used date
- Copy-to-clipboard button per row

**Members**
- Table: profiles joined with auth.users email — display name, email, role, joined date
- Role dropdown to promote/demote (admin only)

### App.jsx changes

```jsx
// Add routes:
<Route path="/Login"      element={<Login />} />
<Route path="/Signup"     element={<Signup />} />
<Route path="/AdminPanel" element={<RequireAdmin><AdminPanel /></RequireAdmin>} />

// Wrap all existing routes:
<Route path="/*" element={<RequireAuth><ExistingRoutes /></RequireAuth>} />
```

---

## Invite Code RLS Addendum

The `invite_codes` table needs one additional policy so anonymous visitors can validate a code during signup without being able to list all codes:

```sql
-- Allow anyone to check if a specific unused code exists (for signup validation)
create policy "Anyone can read unused codes" on public.invite_codes
    for select using (used_by is null);
```

---

## UserMenu Component

Small component placed in StoryMapBanner (top-right area):
- Shows logged-in user's email / display name
- Logout button
- "Admin" link if `isAdmin === true`

---

## Implementation Order

1. **Database** — run `003-membership.sql` in Supabase SQL editor; enable email auth in dashboard
2. **AuthContext** — replace stubs with real Supabase Auth
3. **RequireAuth + RequireAdmin** — route guards
4. **Login page** — unblock yourself from testing
5. **App.jsx** — add /Login route; wrap all routes in RequireAuth
6. **Sign up as admin** — create your account, run SQL to grant admin role
7. **Signup page** — invite code flow
8. **AdminPanel** — invite code generator + member list
9. **UserMenu** — logout + admin link in banner

Steps 1–6 give a working locked-down app. Steps 7–9 complete the beta invite workflow.

---

## Open Questions (post-beta)

- Should story creators own their stories (visibility scoped to creator + admin)?
- Should there be a "viewer" role (can read, cannot create)?
- Magic link / passwordless login as an alternative to password?
- Email confirmation toggle (currently recommended OFF for beta ease)
