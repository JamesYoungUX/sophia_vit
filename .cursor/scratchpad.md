# Background and Motivation
Sophia is a HIPAA-compliant application designed to handle some Health and Personal Information (HPI). The goal is to build a scalable, secure, maintainable, and AI-assisted platform that meets regulatory requirements and supports future growth.

# Local MVP Requirements
The local MVP for Sophia should enable developers to run, test, and demonstrate core functionality on their machines while maintaining a foundation for HIPAA compliance. The MVP should include:

1. **Frontend**
   - React 19 + Vite + TypeScript + Tailwind CSS v4 setup
   - Basic authentication UI (mocked or Firebase/Auth0 integration)
   - Simple dashboard/overview page
   - Form for entering/viewing sample HPI data (local state or mock API)

2. **Backend**
   - Node.js (Express/Fastify) or serverless function scaffold
   - REST API endpoints for HPI data (CRUD, in-memory or SQLite for local dev)
   - Basic authentication/authorization middleware (mocked or Firebase/Auth0)
   - Audit logging (console or local file)

3. **AI Service Layer**
   - Simple AI endpoint (e.g., call to OpenAI or local mock)
   - Example integration from frontend to AI service

4. **Security & Compliance**
   - HTTPS local dev (self-signed certs)
   - Environment variable management (dotenv)
   - Basic RBAC/roles (hardcoded for MVP)
   - Logging of all access to HPI endpoints

5. **Testing & Tooling**
   - Unit and integration test setup (Vitest, Testing Library)
   - Linting/formatting (Biome)
   - Scripts for dev, test, lint

6. **Documentation**
   - README with setup, run, and test instructions
   - HIPAA compliance notes for local dev

**Success Criteria:**
- Developer can run the app locally, log in, enter/view HPI data, and see AI-assisted output.
- All access is logged, and basic RBAC is enforced.
- Tests and linting pass locally.
- No real PHI is used; all data is mock or test data.

# Multi-Tenant Structure and Domain Planning
Sophia will support a multi-tenant architecture with three primary subdomains:

1. **admin.companyname.com**
   - Dedicated to internal administration and management.
   - Used by internal employees (e.g., support, compliance, super-admins).
   - Requires a separate set of permissions and access controls from the SaaS app.
   - Will run as a separate application/service for security and organizational clarity.

2. **app.companyname.com**
   - The SaaS platform for hospital/facility employees.
   - Used to manage patients, HPI, and facility operations.
   - Enforces strict RBAC and audit logging for HIPAA compliance.
   - Multi-tenant: each hospital/facility is logically isolated.

3. **www.companyname.com**
   - Public-facing marketing site.
   - No access to sensitive data or internal systems.
   - Will be developed and deployed separately from the app and admin portals.

**Note:** Domain is not yet acquired, but this structure will guide all future planning, code organization, and permission models.

# Preferred Technology Stack
Based on current preferences and requirements, the following technologies will be used for Sophia's architecture:

- **shadcn/ui**: Component library for building accessible, modern UIs in React. Will be used for both admin and app portals to ensure design consistency and rapid development.
- **better-auth**: Modern authentication solution (e.g., Auth.js or similar) for secure, flexible authentication and authorization across all portals. Will support RBAC, SSO, and MFA as needed.
- **jotai**: Lightweight state management for React, enabling scalable and maintainable state logic in both admin and app portals.
- **astro**: Static site generator for the marketing site (www.companyname.com), optimized for performance and SEO.
- **trpc**: End-to-end typesafe API layer for communication between frontend and backend, reducing boilerplate and improving developer experience.
- **neon PostgreSQL**: Serverless, scalable PostgreSQL database solution for structured data storage, supporting multi-tenancy and HIPAA-compliant encryption.

These choices will guide the codebase structure, integration patterns, and future planning for both MVP and production deployments.

# Key Challenges and Analysis
- Ensuring HIPAA compliance and robust security for all HPI data
- Designing for scalability to handle increasing user and data loads
- Maintaining a modular, organized codebase for long-term maintainability
- Integrating AI-assisted features while maintaining compliance and privacy
- Implementing comprehensive testing and monitoring strategies

## Five Approaches Considered
1. Monolithic backend with strict access controls and modular frontend
2. Microservices with API Gateway and separate AI service layer
3. Serverless architecture for backend and AI, with managed database and storage
4. Hybrid approach: core services as microservices, AI as serverless
5. Containerized services with orchestrated deployment (e.g., Kubernetes)

**Chosen Approach:** Microservices with API Gateway and separate AI service layer for best balance of scalability, maintainability, and compliance.

# High-level Task Breakdown
## Local MVP Step-by-Step Plan (Multi-Tenant, Preferred Stack)

### 1. Project Scaffolding & Repo Organization
- [ ] Initialize monorepo structure with pnpm workspaces (chosen for simplicity and native integration)
- [ ] Create separate packages/apps for admin, app, marketing (astro), and api (Hono on Cloudflare Workers)
- [ ] Set up shared packages for UI (shadcn/ui), types, and utils
**Success:** Directory structure supports all three portals and the API, with shared code and clear separation

### 2. Core Technology Setup
- [ ] Set up React 19 + Vite + TypeScript + Tailwind CSS v4 for admin and app
- [ ] Integrate shadcn/ui and jotai in both admin and app
- [ ] Set up Astro for marketing site
- [ ] Use React Router for routing in admin and app
- [ ] Set up Hono for API/backend, targeting Cloudflare Workers
**Success:** All portals and API can run locally with basic home pages and endpoints

### 3. Authentication & Authorization (MVP)
- [ ] Integrate better-auth (Auth.js or similar) with mocked or Firebase/Auth0 provider
- [ ] Implement basic RBAC: admin vs. app user roles, hardcoded for MVP
- [ ] Add login/logout UI and route protection in admin and app
**Success:** Users can log in/out, and see only permitted pages

### 4. API & Data Layer
- [ ] Scaffold trpc API for admin and app
- [ ] Set up Neon PostgreSQL (local dev: SQLite or Neon dev instance)
- [ ] Implement basic CRUD endpoints for HPI data (patients, facilities)
- [ ] Add audit logging (console/file for MVP)
**Success:** Frontend can fetch/store HPI data, all access is logged

### 5. AI Service Integration
- [ ] Scaffold AI service endpoint (mock or OpenAI call)
- [ ] Integrate simple AI-assisted feature in app (e.g., summarize HPI)
**Success:** User can trigger AI feature and see output

### 6. Testing & Tooling
- [ ] Set up Vitest, Testing Library, Playwright for all apps
- [ ] Add linting/formatting with Biome
- [ ] Write basic unit/integration tests for critical flows
**Success:** Tests and linting pass locally

### 7. Documentation
- [ ] Update README with setup, run, and test instructions
- [ ] Add local HIPAA compliance notes
**Success:** New dev can set up and understand compliance basics

## Rationale
- Start with repo/org to enable parallel work and future scaling
- Core tech setup ensures all portals are ready for feature work
- Auth/RBAC is foundational for HIPAA and multi-tenant
- API/data layer enables real functionality and compliance
- AI integration is a key differentiator for Sophia
- Testing/tooling ensures maintainability and quality
- Docs support onboarding and compliance

## Rationale for Next Step
The next actionable step is to initialize the monorepo structure using pnpm workspaces. This will:
- Enable clear separation between admin, app, and marketing portals
- Allow for shared code and dependencies
- Set a strong foundation for scalable, maintainable development

Once the monorepo is set up, we can scaffold each portal and shared package, then proceed with technology setup and feature implementation.

## Note
TanStack Router was considered for routing but not chosen due to previous issues and no clear advantage for the MVP. React Router will be used for admin and app portals.

# Project Status Board
- [ ] Initialize monorepo structure with pnpm workspaces
- [ ] Create admin, app, marketing, and api (Hono) packages
- [ ] Set up shared UI/types/utils packages
- [ ] Set up React/Vite/TS/Tailwind for admin/app
- [ ] Integrate shadcn/ui and jotai
- [ ] Set up Astro for marketing
- [ ] Set up Hono for API/backend (Cloudflare Workers)
- [ ] Integrate better-auth (mocked or provider)
- [ ] Implement basic RBAC
- [ ] Add login/logout UI and route protection (React Router)
- [ ] Scaffold trpc API (if needed for type-safe comms)
- [ ] Set up Neon PostgreSQL (or SQLite for dev)
- [ ] Implement CRUD endpoints for HPI data
- [ ] Add audit logging
- [ ] Scaffold AI service endpoint
- [ ] Integrate simple AI feature in app
- [ ] Set up Vitest, Testing Library, Playwright
- [ ] Add linting/formatting with Biome
- [ ] Write basic unit/integration tests
- [ ] Update README and add HIPAA notes

## Rationale for Cloudflare Workers + Hono
- Hono is optimized for edge/serverless environments like Cloudflare Workers, providing fast, type-safe, and maintainable APIs.
- This approach minimizes infrastructure management, scales globally, and is future-proof for modern SaaS needs.
- Keeps the codebase modular and ready for both MVP and production deployments.

# Executor's Feedback or Assistance Requests
_(To be filled by Executor during implementation)_

# Lessons

## ts-node workspace binary issue (August 2024)

### Problem
- TypeScript entry points in workspace packages (apps and shared packages) could not be run using pnpm exec or npx. Error: Command "ts-node" not found.
- ts-node was listed as a devDependency at the root, but the binary was missing from node_modules/.bin.

### Troubleshooting steps
1. Verified ts-node was in devDependencies and reinstalled from the root.
2. Checked node_modules/.bin for ts-node (missing).
3. Tried running with both pnpm exec and npx (both failed).
4. Checked pnpm version and workspace config for overrides (none blocking).
5. Hypothesized that pnpm config (onlyBuiltDependencies, etc.) or workspace quirks were preventing binary installation.

### Solution
- Explicitly installed ts-node as a dependency at the workspace root using:
  pnpm add -w ts-node
- This made the ts-node binary available in node_modules/.bin for all workspace packages.
- All TypeScript entry points now run as expected using:
  pnpm --filter <package> exec ts-node index.ts

### Validation
- Verified that all apps and packages output their hello world messages using the above command.

### Takeaway
- For pnpm workspaces, if a binary is not available, try adding it as a root dependency (not just devDependency) to ensure it is hoisted and linked.
