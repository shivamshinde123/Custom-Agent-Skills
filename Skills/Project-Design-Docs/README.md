# Project Design Docs

Turns a new project idea into a complete, consistent set of planning documents where every technical choice is backed by system design reasoning and sized to the project's real scale.

## When it triggers

"Start a new project", "plan this project", "create the docs for my project", or a request for a PRD, architecture, tech stack, database schema, API spec or CLAUDE.md for a new project.

## What it does

1. **Clarifies** the idea in short question rounds. Every question comes with a recommended option and a one-line reason. If nobody is available to answer, it takes the recommended options and lists them as assumptions to confirm.
2. **Sets a scale tier** from users, peak QPS, data size, availability need, team size and data sensitivity:

   | Tier | Meaning |
   | --- | --- |
   | 0 | Personal or local tool |
   | 1 | Small multi-user app (up to ~1k daily users) |
   | 2 | Growing product (1k to 1M daily users) |
   | 3 | Large distributed system |

   The tier decides which documents to create and how far each design choice goes (for example, an in-process cache at Tier 0 vs Redis at Tier 2). A **showcase flag** for portfolio projects builds at the honest tier and documents the upgrade path.
3. **Estimates capacity and cost**: average and peak QPS, storage per year, concurrency (Little's law), cost per request and daily cost at launch, checked against any budget cap.
4. **Makes design decisions first**, each recorded with options, choice, reason, trade-off and a "revisit when" trigger, then runs a **feasibility check** that every configurable behaviour is actually possible on the chosen infrastructure.
5. **Writes comprehensive documents** at every tier, using per-document checklists and a comprehensiveness rule (detailed enough for a coding agent to build without guessing, with typical minimum lengths per document).
6. **Reviews** the whole set against a checklist of consistency, sizing, reliability, security, cost and common system design mistakes.

## Documents produced (by tier)

PRD, Technical Design Document, System Architecture, Tech Stack, Database Schema, API Specification, Component Map, File/Folder Structure, UI/UX Wireframes, Data Extraction Spec, Environment/Config Reference, Coding Conventions, plus Test Strategy, Security and Threat Model, Capacity and Scaling Plan, Observability and SLOs, and Deployment and DR at higher tiers. CLAUDE.md and AGENTS.md are always created, with instructions for the coding agent to maintain `DECISIONS.md` (decision log) and `FLOW.md` (execution flow map).

## Built-in decision guides

Architecture style, data store selection, scaling the data tier, consistency and CAP/PACELC, caching strategies, sync vs async communication, load balancing and resilience, API design, security and privacy, observability, deployment/testing/DR, AI and LLM applications, low level design patterns, and reference latency numbers.

## Changelog

- **v1.3 (2026-12-01):** removed the default preference for Python on the backend; the stack is now chosen per project on its merits. Job queue examples are no longer Python-only.
- **v1.2 (2026-12-01):** documents are always comprehensive at every tier (the tier limits system complexity, not document depth). Added a comprehensiveness rule with typical minimum lengths per document, section-by-section writing for long documents, full-depth sections inside other docs, a full PRD at Tier 0, and a matching review checklist item.
- **v1.1 (2026-12-01):** added the infrastructure feasibility check, cost per request with a launch-budget check, an AI/LLM applications guide (call count, latency budget, prompt inventory, output validation, disconnect handling, fakes, eval set), CSRF and bot protection rules, a depth rule for all documents, richer CLAUDE.md contents (invariants, build milestones, must-not list, definition of done), and 7 new review checklist items. These came from a with/without comparison on a real project.
- **v1.0 (2026-12-01):** initial version.
