# Development Plan

## 1. Technical Overview

- **Architecture Pattern:** Feature-Sliced Design combined with standard Next.js App Router patterns.
- **High-Level System Design:**
  ```mermaid
  graph TB
    subgraph "Frontend - Next.js 15/16 App Router"
      A[Server Components / RSC]
      B[Client Components / Canvas Editor]
    end
    subgraph "State & Data"
      D[TanStack Query - Server State]
      E[Zustand - Local Canvas State]
    end
    subgraph "Backend - Supabase"
      F[PostgreSQL / RLS]
      G[Auth]
    end
    A <--> F
    B <--> D
    D <--> F
    B <--> E
  ```
- **Technology Decisions & Rationale:**
  - **Next.js App Router:** For robust routing, API endpoints, and excellent SEO capabilities on landing pages.
  - **Zustand:** Crucial for the highly interactive, performance-sensitive canvas state where Context API would cause excessive re-renders.
  - **TanStack Query:** Handles all asynchronous DB requests (projects lists, fetching project screens) with built-in caching and optimistic updates.
  - **Supabase:** Accelerates development with out-of-the-box Auth, generic PostgreSQL, and Row Level Security.

## 2. Component Architecture

- **Atomic Design Structure:**
  - **Atoms:** `shadcn/ui` primitives (Button, Input, Tooltip).
  - **Molecules:** Toolbar buttons with popovers, Inspector property rows.
  - **Organisms:** The Canvas Grid, The Sidebar Navigation, The Layers Tree.
  - **Templates:** Dashboard Layout, Editor Layout.
  - **Pages:** `/dashboard`, `/project/[id]`.

## 3. Data Model

**Database Schema (Supabase PostgreSQL)**

```sql
-- Projects Table
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  name TEXT NOT NULL,
  settings JSONB DEFAULT '{}'::jsonb,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Screens Table
CREATE TABLE screens (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  canvas_data JSONB NOT NULL DEFAULT '{"elements": []}'::jsonb,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Screen Connections (For Navigation Diagram)
CREATE TABLE screen_links (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  source_screen_id UUID REFERENCES screens(id) ON DELETE CASCADE,
  target_screen_id UUID REFERENCES screens(id) ON DELETE CASCADE,
  trigger_element_id TEXT, -- DOM/JSON element ID that triggers the transition
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Row Level Security (RLS)**

- Ensure policies are enabled on all tables: `(auth.uid() = user_id)` for generic CRUD operations.

## 4. API Design

- **Supabase Client Configuration:** Create a singleton client in `lib/supabase/client.ts` and server-side utilities in `lib/supabase/server.ts`.
- **Data Fetching:** Will strictly avoid Next.js API Routes for database interactions where possible, opting for direct Supabase Client calls paired with Row Level Security.

## 5. State Management

- **Client State (Zustand):**
  - Store for tracking active tool (Select, Text, Box, Line).
  - Store for the Canvas Elements (positions, characters, dimensions) optimized for Undo/Redo history.
- **Server State (TanStack Query):**
  - Manage caching for the `useProjects`, `useScreens(projectId)` queries.
- **URL State (searchParams):**
  - Storing the active screen ID in the URL for shareability: `/project/123?screen=456`.

## 6. Routing & Navigation

- **Route Structure (App Router):**
  - `/` - Landing Page
  - `/login` - Authentication
  - `/dashboard` - Projects List
  - `/project/[id]` - Main Editor (contains Canvas and UI toolbars)
  - `/project/[id]/flow` - Navigation Diagram View
- **Route Guards:** Uses Next.js Middleware (`middleware.ts`) to intercept unsigned users and redirect to `/login`.

## 7. Styling & Theming

- **Tailwind Configuration:** Customized `tailwind.config.ts` reflecting the provided reference image (blue accents, monospace font family configurations).
- **CSS Variables:** Define semantic colors in `globals.css` using `shadcn/ui` patterns.
- **Dark Mode:** Support `next-themes` but default to the light, minimalist aesthetic seen in the reference screenshot for MVP.

## 8. Animation Strategy

- **Framer Motion Patterns:** Use for smooth layout transitions (e.g., expanding sidebars, layout changes when switching between Canvas and Navigation Diagram views).
- **AnimeJS:** Reserve for visceral micro-interactions (e.g., a "punchy" success animation when exporting Markdown to the clipboard).

## 9. Data Fetching Strategy

- **TanStack Query Configuration:**
  - Implement a central QueryClient provider.
  - **Mutation Patterns:** Optimistic updates for Canvas saves. Given the frequent changes, we will implement a debounce mechanism (e.g., save to Supabase 2 seconds after the last edit).

## 10. Error Handling & Recovery

- **Error Boundaries:** Use `error.tsx` at the route group levels.
- **API Error Handling:** Toast notifications for save failures, prompting users to manually trigger a retry.

## 11. Performance Optimization

- **Canvas Rendering Strategy:**
  - If using DOM nodes (e.g., nested `div`s) for the character grid is too slow, heavily employ React `memo` to prevent re-rendering unchanged grid cells.
- **Optimized Fonts:** Utilize `next/font` for local monospace fonts to prevent layout shift.

## 12. Testing Strategy

- **Unit Tests:** Jest + RTL focusing on the core utility functions that parse canvas structure into raw Markdown.
- **E2E Tests:** Playwright testing the critical user flow (Login -> Create Project -> Draw Element -> Export Markdown).

## 13. Observability & Monitoring

- **PostHog Integration:** Track client-side route changes and interactions (especially the usage of specific drawing tools).
- **Error Monitoring:** Sentry configured for catching client-side React errors related to the canvas editor.

## 14. Security Implementation

- **Authentication Flow:** Supabase Auth with SSR support.
- **XSS Prevention:** Ensure that any user-generated names or custom text elements are sanitized before rendering, though Next.js escapes output by default.

## 15. Development Workflow

- **Git Workflow:** Standard feature branching (`feature/canvas-grid`).
- **CI/CD Pipeline:** GitHub Actions running linting, types checking, and unit tests on PRs, deploying automatically via Vercel.

## 16. Deployment & Infrastructure

- **Hosting:** Vercel.
- **Environment Variables:** Handled securely via Vercel Settings (`NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_ANON_KEY`).

## 17. Week-by-Week Development Timeline

| Week | Sprint      | Deliverables                                                  | Dependencies         |
| ---- | ----------- | ------------------------------------------------------------- | -------------------- |
| 1-2  | Foundation  | Scaffold Next.js, shadcn, Supabase Auth, Dashboard            | Initial Env Setup    |
| 3-4  | Core Canvas | Central grid logic, Text Tool, Component Library, Base Export | Canvas Rendering R&D |
| 5-6  | Structure   | Multiple Screens per Project, Layer Hierarchy, Inspector      | Core Canvas complete |
| 7-8  | Diagrams    | Navigation Map view, Screen Linking, Auto-save Sync           | TanStack Integration |
| 9-10 | Polish      | Animations (Framer/AnimeJS), Testing, PostHog, Launch         | Vercel Deployment    |

---

[See PRD for business goals and user personas](./PRD.md)
