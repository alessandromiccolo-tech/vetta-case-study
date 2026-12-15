# Vetta: an AI study planner piloted with 250 students at TU Munich

**Case study, March to November 2026.** Vetta was a multi-tenant web app that helped MSc engineering students build a valid study plan: pick electives, satisfy every degree rule, and get AI suggestions that never break the plan. I founded it, designed it and ran it with real universities. A cleaned snapshot of the code is public at **[vetta-study/vetta-planner](https://github.com/vetta-study/vetta-planner)** (the private production history, operational data and internal documents are not included). This repository explains what was built, how the AI part works, how it was evaluated and what happened in the pilot.

| | |
|---|---|
| **Role** | Solo founder: product, system design, customer work, evaluation |
| **Built with** | Claude Code: I specified and reviewed, Claude Code wrote the code (see [How it was built](#how-it-was-built)) |
| **Scale** | ~200K lines of code, 6,200+ automated tests, 2 university tenants |
| **Users** | TU Delft prototype used by 80+ students; TU Munich pilot with 250 students |
| **Status** | Wound down in November 2026 (see [Why it ended](#why-it-ended)) |
| **Code** | [vetta-study/vetta-planner](https://github.com/vetta-study/vetta-planner): React + Vite frontend, Vercel serverless API, Drizzle schema and migrations, AI pipeline, golden-set evals |

---

## The problem

Elective-heavy MSc programmes give students a lot of freedom and a lot of rules: credit (EC) bands per category, compulsory modules, modules taught only in certain quarters or semesters, prerequisites, thesis placement, and different rules per track. Students plan in spreadsheets, the module handbook and the university's admin system at the same time. Mistakes surface late, at the examination office or with a study advisor, and advisors spend their time answering the same questions.

The goal: a planner where the **rules engine is the source of truth** and the AI helps students explore, without ever being trusted to do the arithmetic.

## What it does

- **Guided setup:** pick track and profile, and compulsory modules load automatically.
- **Real-time validation:** EC totals per category, workload per period, prerequisites and timetable clashes, re-checked on every change.
- **AI suggestions:** the student describes interests and goals, and gets elective packages (add, remove, move) with a reason for each.
- **AI plan repair:** if a plan breaks a rule, the assistant proposes changes that are guaranteed to leave a valid plan.
- **Plan A/B comparison, search and browse** over the whole catalogue, and **export blocked** while the plan breaks a degree rule.
- **Bilingual EN/DE** for TU Munich, and a **multi-tenant** design: one codebase, each university with its own catalogue and rules.

## Architecture

```mermaid
flowchart LR
  S[Student browser<br/>React + Vite] -->|plan edits| V[Rules engine<br/>shared client/server]
  S -->|ask for suggestions| A[/api/agent<br/>Vercel serverless/]
  A --> C[Context assembly<br/>BM25-style course retrieval]
  C --> L[Gemini tool-calling loop]
  L <-->|tool calls| T[8 tools<br/>validate_plan, search_courses,<br/>check_prerequisites, compute_constraints,<br/>peer / affinity / pitfalls / acceptance rates]
  T --> DB[(Neon Postgres<br/>tenant-scoped)]
  L --> VR{Verify against<br/>rules engine}
  VR -->|fails| R1[One corrective retry<br/>with the exact errors]
  R1 --> VR
  VR -->|still fails| SOL[Deterministic repair<br/>plan solver]
  VR -->|passes| OUT[Suggestion cards]
  SOL --> OUT
  OUT --> S
```

Stack: React/Vite SPA; Vercel serverless functions; Neon Postgres with Drizzle ORM, with every query scoped by tenant; Clerk auth with university SSO; Upstash Redis for caching and rate limits; Sentry; PostHog (EU, consent-gated).

## Where to find it in the code
Everything described below can be read in [the code repository](https://github.com/vetta-study/vetta-planner):
| Concern | Location |
|---|---|
| Rules engine (EC bands, prerequisites, quarters), shared by client and server | `src/lib/validation.js` |
| Deterministic plan solver (the repair fallback) | `src/lib/planSolver.js` |
| Agent endpoint and tool-calling loop | `api/agent.js`, `api/_lib/agentLoop.js`, `api/_lib/agentTools.js` |
| Context assembly and course retrieval | `api/_lib/assembleContext.js` |
| Suggestion verifier and corrective-retry pipeline | `api/_lib/suggestionVerifier.js`, `api/_lib/suggestionPipeline.js` |
| Model layer, circuit breaker, response cache, rate limits | `api/_lib/aiProvider.js`, `api/_lib/circuitBreaker.js`, `api/_lib/aiResponseCache.js`, `api/_lib/rateLimit.js` |
| Client/server parity test for the apply guard | `tests/apply-guard-parity.test.js` |
| Golden-set evaluation harnesses and cases | `scripts/eval-suggestions.mjs`, `scripts/eval-search.mjs`, `eval/` |
| Database schema and migrations | `db/schema.js`, `db/migrations/` |
The public snapshot has 460+ test files and passes its full test suite and linter.
## How the AI part works

**1. Retrieval instead of dumping the catalogue.** A tenant can have 500+ modules. Instead of putting the whole catalogue in the prompt, a BM25-style scorer ranks modules against the student's interests: weighted fields, acronym expansion, UK/US spelling normalisation, a small boost from how often similar students accepted a module, and a penalty for modules the student dismissed. The same vocabulary is shared with the client-side search, so a word means the same thing in both places.

**2. A tool-calling agent, with the data injected server-side.** The model works through 8 tools: plan validation, constraint computation, prerequisite checks, course search, and three "what did other students do" signals. Tenant, plan and rules are injected on the server, so the tools never trust identifiers supplied by the model.

**3. The model's answer is checked, never trusted.** Every suggestion package goes through a verifier that re-derives the truth from the real rules engine:
- Are the course codes real?
- Is the module already in the plan?
- Is it compulsory (and so can't be removed)?
- Is it taught in that period?
- Does the EC total stay in the required band?

If anything fails, the model gets **one corrective retry** listing the exact errors. If it still fails, a **deterministic plan solver** repairs the package. Accepting every suggestion card therefore always leaves a valid plan.

**4. Production guardrails.**
- A provider-agnostic model layer with retries inside a fixed time budget.
- A circuit breaker.
- Per-user rate limits and caps on in-flight requests.
- A response cache that is versioned and invalidated when the AI pipeline changes.

## How it was evaluated

The AI was tested against **golden sets**, run as harness scripts after every change to the AI pipeline:

- **33 suggestion scenarios** across both universities, many of them deliberate traps:
  - a module already in the plan;
  - a plan near the EC cap;
  - a removal that isn't allowed;
  - no matching electives;
  - an ineligible profile;
  - a German-language request;
  - a part-time plan over 8 semesters;
  - an attempt to move the thesis.
- **Separate golden sets** for course search, browse and the profession/ambition lookup.
- **Client/server parity tests,** so the rules the server enforces are the same ones the student sees.

What this taught me: the useful evals are the ones built from real failure cases. Several scenarios exist because a pilot user, or a review, found that exact bug.

## Working with the customers

I did the go-to-market myself:
- found contacts at the universities and ran the meetings and demos;
- launched the TU Munich pilot at the MSc Aerospace kick-off week (October 2026);
- collected usage data and feedback;
- wrote the pilot report and proposed a handover in which the university would own and run the tool on its own infrastructure.

A TU Delft prototype covering all 5 Aerospace tracks (259 courses) was used by 80+ students before that.

## Pilot results: TU Munich, MSc Aerospace (5 Oct to 25 Nov 2026)

250 students signed up. Figures come from anonymised planner activity.

| Metric | Result |
|---|---|
| Students who built a study plan | **95%** |
| Used the AI assistant | **82%** |
| Searched the elective catalogue | 82% |
| Came back on a later day to revise their plan | 50% |
| Median time to a complete plan | **18 min** (over 3 sessions) |
| Median plan size | 13 modules |
| Share of the catalogue opened by at least one student | 92% |
| Students who got AI suggestions and added at least one | 1 in 2 |
| Plans stopped at export for breaking a degree rule (then fixed) | **13%** |

Usage peaked in the first week of the semester (81% of students active), when modules are actually chosen.

**What students asked for next:**
1. More flexible plan structures, such as five semesters or more EC in a single semester.
2. Clearer reasons when the assistant suggests a module that doesn't match their interests.

The second point is the most useful AI lesson from the pilot: a correct suggestion with a weak explanation still loses trust.

## How it was built

I didn't write the code by hand. I worked AI-native with **Claude Code**: I defined the product and the architecture, wrote the specifications and acceptance criteria, decided what had to be tested and evaluated, reviewed the changes, and ran the customer side. Claude Code did the implementation.

What made that work at this size:
- strict project rules for the agent (tenant isolation checks, review before every deploy, test and lint gates);
- golden-set evals for the AI pipeline;
- a habit of turning every production incident into a regression test.

## Why it ended

In November 2026 a competitor started offering a similar tool to universities for free. Vetta had no funding, and I'm finishing my MSc, so I wound it down rather than compete on price. The pilot answered the question I cared about: students use an AI planner at the moment they choose modules, as long as the rules are enforced deterministically and the AI stays a helper.

## What I'd do differently

- **Put explanation quality in the evals from day one,** not just correctness: students asked for it explicitly.
- **Talk to the people who pay** (programme management, IT and procurement) as early as the users, since the people using the tool aren't the ones buying it.
- **Keep the codebase smaller.** AI-assisted development makes adding features cheap, so saying no matters more.

---

*Alessandro Miccolo · [LinkedIn](https://www.linkedin.com/in/alessandro-miccolo) · alessandromiccolo@icloud.com*
