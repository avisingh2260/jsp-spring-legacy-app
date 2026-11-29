# Candidate Exercise: Modernizing AssetDesk (30 Minutes)

## Context

`legacy-app/` is an internal IT equipment checkout tool (**AssetDesk**) originally built with **Spring MVC 3.2, XML configuration, and JSP/JSTL**. It tracks laptops, monitors, and hardware kits assigned to employees using an in-memory data store.

Your goal is to use **any AI tools you normally rely on** (IDE copilots, CLI agents, chat assistants) to migrate this application into a clean, working modern stack within **30 minutes**.

## Target Stack

1. **Backend — Spring Boot 4.1.x** (Java 21+, Spring Framework 7, Jakarta EE 11)
   - Replace XML configuration (`web.xml`, `dispatcher-servlet.xml`, `applicationContext.xml`) and `.do` MVC controllers with a clean REST API (`/api/assets`).
   - Preserve all existing domain behavior, validation rules, and seeded data.
   - Return structured JSON error responses (e.g., RFC 7807 `ProblemDetail` or clear validation error payloads) and configure CORS cleanly for the frontend.
   - Fix any legacy bugs or security/concurrency issues you spot during discovery.
2. **Frontend — React 19** (Vite + React 19.x, TypeScript or JavaScript)
   - Replace all JSP views (`assetList.jsp`, `assetForm.jsp`, `checkoutForm.jsp`) with a clean, responsive React 19 SPA.
   - Use modern React 19 idioms where appropriate (e.g., Form Actions with `useActionState` / `useOptimistic`, `ref` as a prop, avoiding legacy `ReactDOM.render` or `forwardRef` boilerplate).
   - Support all user workflows:
     - List, filter by status, and search assets (preserving all status badges, display formatting, and action button rules from the legacy UI).
     - Add a new asset with clear inline validation feedback.
     - Check out an available asset to an employee and return a checked-out asset.

## Deliverables Expected at Minute 30

- Working Spring Boot 4.1.x backend (compiles, starts, and passes at least a few meaningful automated tests).
- Working React 19 frontend wired to the backend API.
- Brief 5-minute walkthrough afterward covering:
  - How you used AI to inspect the legacy code and plan the migration.
  - Any hidden logic, bugs, or Spring Boot 4.1 / React 19 pitfalls you caught and fixed.
  - What you would harden next if this were going to production.

## Ground Rules

- Full AI tool usage is encouraged — we are evaluating **how you direct, constrain, and verify AI**, not how fast you type from memory.
- Please think aloud or keep your AI prompts visible during screen share.
- Focus on a clean, verified vertical slice over cosmetic polish.
