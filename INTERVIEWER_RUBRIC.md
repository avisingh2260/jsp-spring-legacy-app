# Interviewer Guide & Scoring Rubric (Do Not Share With Candidates)

## Purpose

This 30-minute exercise measures **AI-assisted engineering judgment**, not raw typing speed. A weak candidate pastes files into an LLM and blindly accepts outdated or incomplete code. A strong candidate uses AI to audit the legacy app first, constrains prompts to **Spring Boot 4.1.x** and **React 19** specifics, catches hidden traps, and verifies everything with tests and live requests.

---

## The 5 Embedded AI-Skill Traps

| # | Trap | Location in `legacy-app/` | What Weak Candidates Miss | What Strong Candidates Catch |
|---|---|---|---|---|
| 1 | **Hidden Business Logic in JSP Scriptlets** | `WEB-INF/views/assetList.jsp` | Only feed Java files to AI. Miss the 14-day `OVERDUE` calculation, employee badge masking (`EMP-****-4821`), and `MAINTENANCE` checkout lock. | Prompt AI to inspect JSPs alongside Java controllers; move overdue logic and badge masking cleanly into backend DTOs/service layer. |
| 2 | **Legacy Concurrency & Security Bugs** | `AssetService.java` (`static SimpleDateFormat`, case-sensitive duplicate serial check) & `assetList.jsp` (`<%= request.getParameter("q") %>` reflected XSS) | Blindly port `SimpleDateFormat` or `Date` into the new app and ignore subtle defects. | Ask AI to audit for legacy bugs first; replace `SimpleDateFormat` with `java.time.LocalDate`, normalize serial checks (`equalsIgnoreCase`), and eliminate raw HTML injection. |
| 3 | **Spring Boot 4.1.x / Framework 7 Pitfalls** | Target backend (`pom.xml`, imports, Jackson, Security/CORS) | Accept LLM hallucinations: Spring Boot 3.3/3.4 POMs, `javax.*` imports, Jackson 2 `com.fasterxml.jackson` annotations, or Spring Security 7 CSRF-on-by-default causing `403 Forbidden` on `POST` calls. | Explicitly anchor prompts to Spring Boot 4.1.x / Spring Framework 7 / Jakarta EE 11; verify `jakarta.*` imports, Jackson 3 compatibility, and working CORS/security config. |
| 4 | **React 19 vs. React 18 Boilerplate** | Target frontend (`src/`) | Accept default AI output full of `useEffect` fetch waterfalls, manual `isSubmitting` flags, `forwardRef`, or uncached promises passed to `use()` (infinite Suspense loop). | Constrain AI to React 19 patterns (`useActionState`, `useOptimistic`, `ref` as prop, Vite + React 19.x) and simplify form state cleanly. |
| 5 | **Session Flash State & Verification** | `AssetController.java` (`HttpSession` flash messages) & end-to-end testing | Try to port `HttpSession` to a stateless REST API or skip running tests/browser checks, leaving broken endpoints at minute 30. | Replace server session state with clean JSON responses + client toast/status state; run `mvn test` and verify live CRUD + edge cases before time expires. |

---

## 100-Point Scoring Rubric

| Dimension | Weight | Weak (0–40%) | Solid (50–75%) | Strong (80–100%) |
|---|---|---|---|---|
| **1. Legacy Discovery & Audit** | 20 pts | Jumps straight into code generation; misses JSP scriptlets and bugs. | Reads controllers and some JSPs; catches 1–2 hidden rules. | Uses AI systematically to map all files (XML, Java, JSP), catches overdue rule, badge masking, `SimpleDateFormat` bug, and XSS. |
| **2. Prompting & Decomposition** | 20 pts | One-shot vague prompt ("migrate this to Boot 4 and React 19"); fights broken mega-diffs. | Breaks into backend + frontend steps; gives moderate context. | Defines an API contract first, passes exact version constraints (Boot 4.1.x, Java 21, React 19), iterates in verifiable increments. |
| **3. Spring Boot 4.1.x Execution** | 25 pts | Wrong Boot version (3.x), `javax.*` errors, broken serialization or CORS/403 errors. | Compiles on Boot 4.1.x with basic CRUD; minor validation or error-handling gaps. | Clean Boot 4.1.x app, Java records/DTOs, Jakarta Validation, `ProblemDetail` errors, `LocalDate`, thread-safe repo, clean CORS. |
| **4. React 19 Execution** | 20 pts | Fails to run or uses dated React 17/18 boilerplate with broken state updates. | Working React 19 UI covering core flows, though mostly classic `useState`/`useEffect`. | Clean React 19 SPA using `useActionState` or `useOptimistic`, proper pending/error UI, parity on overdue badge & masked IDs. |
| **5. Verification & AI Skepticism** | 15 pts | Never runs tests or checks edge cases; trusts AI claims blindly. | Manually clicks through happy path; catches obvious compile errors. | Runs MockMvc/unit tests + live smoke tests, actively challenges AI assumptions, explains trade-offs clearly in debrief. |

**Hiring Bar Guidance:**
- **80–100 pts:** Strong Hire (AI-native engineer; treats AI as a high-leverage pair programmer while owning architecture and correctness).
- **65–79 pts:** Hire / Lean Hire (effective with AI, minor blind spots in latest framework versions or edge-case verification).
- **< 65 pts:** No Hire (over-reliant on unverified AI output or struggles to decompose a 30-minute task).

---

## Recommended 5-Minute Debrief Questions

1. *"What did your AI assistant get wrong on the first try — especially around Spring Boot 4.1.x or React 19 — and how did you spot it?"*
2. *"Where did you find business logic that wasn't obvious from the Java controllers alone?"*
3. *"If you had another 30 minutes, what single architectural or security issue would you address first?"*
