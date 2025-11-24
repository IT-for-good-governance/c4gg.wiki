The C4GG repository is structured for clarity, scalability, and consistency. This section explains how the project is organized, how to name things properly, and how to keep contributions clean and maintainable.

# Tech Stack & Features Overview
C4GG uses a modern and scalable setup:

- Next.js 14 (App Router, Server Components)
- React
- Tailwind CSS v3
- Supabase Auth (Google login supported)
- Zod + React Hook Form
- Docker + docker-compose
- Modular architecture (reports, users, dashboards)
- setup-project.js ensures consistent folder structure

***

# 1. Explanation of Key Folders

```txt
/src
  /pages          → Page-only components
  /components     → Shared UI components (reusable across features)
    /ui           → Reusable app-level UI components (Button, Input, Modal)
  /hooks          → Reusable React hooks
  /lib            → Helpers (Supabase client, utilities)
  /styles         → Global styles (Tailwind, base.css)
  /types          → TypeScript types & Zod schemas

/public           → Public assets (images, fonts)
/scripts          → setup-project.js, seed scripts, tooling helpers
/docker           → Docker & docker-compose configurations
```

***

# 2. Component Architecture
C4GG uses a three-layer component system:

## 2.1 App-Level Components → `/src/components/ui`
This folder contains UI primitives used across the whole app.

```txt
Button.tsx
Input.tsx
Modal.tsx
Badge.tsx
Textarea.tsx
```

**Characteristics:**

- Reusable anywhere
- No business logic
- Tailwind-styled
- Forms the foundation of our design system

These are “building blocks” for the entire project.


***

## 2.2 Page-Only Components → `/src/pages/<route>`
These components belong to a single page/route.

Examples:

```txt
/src/app/faq/index.tsx
```

**Characteristics:**
- Only used in one page
- Often structural or content-based
- Not meant for reusability
- Prevents components/ from being cluttered with one-off modules

**Common examples:**
- Hero section
- FAQ section
- Page-only layout block
- Marketing content components

***

# 3. Naming Conventions

## 3.1 Files & Folders

- **Component files** → `PascalCase`  
	- **Example:** `UserCard.tsx`, `ReportTable.tsx`
- **Hooks & utilities** → `camelCase`  
	- **Hooks:** `useAuth.ts`, 
	- **Utilities:** `formatDate.ts`
- **Schemas & Types**  
	- **Example:** `user.schema.ts`, `report.types.ts`
- **Folders** → `kebab-case`  
	- **Example:** `/user-profile`, `/report-details`

## 3.2 Branch Naming

```txt
feature/<short-description>
fix/<short-description>
bugfix/<short-description>
chore/<short-description>
docs/<short-description>
```

**Examples:**
- `feature/add-report-filters`
- `fix/auth-redirect`
- `docs/update-project-structure`

## 3.3 Component Naming Guidelines
- Use descriptive, non-abbreviated names
- Keep file name same as component name
- Avoid generic names like `index.tsx` unless exporting an entire module

**Examples:**
<br/>
✔ ReportSummaryCard.tsx
<br/>
❌ Card2.tsx

***

# 4. Coding Standards
C4GG uses Next.js 14 + TypeScript with a clear set of rules.

## 4.1 General Rule
- Strict TypeScript (noImplicitAny = true)
- Use React Server Components by default
- Use Client Components only when needed (forms, state, browser APIs)
- Prefer composition over inheritance
- Keep components small and focused

## 4.2 Styling Rules
- Tailwind CSS for all styling
- Avoid custom CSS unless necessary
- Use clsx or CVA for reusing patterns
- Keep classes readable (flex, gap-4, rounded-md)

## 5. Commit Message Format
We follow a simplified Conventional Commits style:

```txt
<type>: <short summary>

<body> (optional)
```

Allowed types:
- `feat` — new feature
- `fix` — bug fix
- `chore` — maintenance
- `refactor` — code improvement
- `docs` — documentation changes
- `style` — styling-only changes
- `test` — test-related updates

```
feat: add Google login using Supabase
fix: resolve infinite redirect in auth middleware
docs: update Project Structure page in wiki
chore: remove unused helper utilities
```

> For more information, please read the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/).