```markdown
# NoteHub

**NoteHub** is a full-stack personal note-management web application built with **Next.js (App Router)**, **React 19**, and **TypeScript**. It enables users to securely register, authenticate via HTTP-only cookies, manage their profile, and organize personal notes with tag filtering, debounced search, pagination, and persistent local drafts.

---

## Key Features

- **Cookie-Based Authentication & Session Refresh:**
  - User registration (`/sign-up`), login (`/sign-in`), and logout flows proxied through Next.js Route Handlers (`/api/auth/*`) that parse and store `accessToken` and `refreshToken` in secure cookies.
  - Automatic server-side session renewal (`proxy.ts` & `/api/auth/session`) using `refreshToken` when `accessToken` expires.
  - Route protection separating public auth routes (`/sign-in`, `/sign-up`) from private routes (`/profile`, `/notes/filter/*`).
- **Notes Management (CRUD):**
  - Create, view, and delete notes categorized by tags (`Todo`, `Work`, `Personal`, `Meeting`, `Shopping`).
  - **Intercepting & Parallel Routes (`@modal`):** Instant note preview in a modal overlay when navigating from the notes list, with fallback to a dedicated full-page view (`/notes/[id]`).
- **Search, Filtering & Pagination:**
  - Tag-based sidebar navigation using catch-all dynamic routes (`/notes/filter/[...slug]`) and parallel `@sidebar` slots.
  - Debounced keyword search (`use-debounce`) combined with server-paginated queries (`12` notes per page) powered by **TanStack Query** (`keepPreviousData`).
- **Persistent Note Drafts:**
  - Automatically saves unsaved note inputs (`title`, `content`, `tag`) to `localStorage` via **Zustand** (`persist` middleware) so users never lose progress.
- **User Profile Management:**
  - View and update user profile details (`username`) synchronized across Zustand global state and backend API (`/api/users/me`).

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, Route Handlers, Parallel & Intercepting Routes)
- **UI & Language:** React 19, TypeScript 5, CSS Modules, Google Fonts (`Roboto`)
- **State & Data Fetching:** TanStack Query v5, Zustand v5 (with `persist` middleware), Axios
- **Forms & Validation:** Formik, Yup, React Actions
- **Utilities:** `use-debounce`, `cookie`, `react-paginate`

---

## Project Structure

```text
├── app/
│   ├── (auth routes)/          # Public authentication pages (/sign-in, /sign-up)
│   ├── (private routes)/       # Protected pages (/profile, /notes/filter/[...slug], /notes/[id], /notes/action/create)
│   ├── @modal/                 # Parallel & intercepting route for note preview modals
│   ├── api/                    # Next.js BFF Route Handlers (auth, notes, users/me)
│   ├── layout.tsx              # Root layout with TanStackProvider & AuthProvider
│   └── page.tsx                # Landing page
├── components/                 # Reusable UI components (Header, Footer, NoteForm, NoteList, Modal, Pagination, SearchBox)
├── lib/
│   ├── api/                    # Axios instances and typed client/server API helpers
│   └── store/                  # Zustand stores (authStore, noteStore)
├── types/                      # TypeScript interfaces (Note, User)
└── proxy.ts                    # Request interception, route guards, and token refresh logic
