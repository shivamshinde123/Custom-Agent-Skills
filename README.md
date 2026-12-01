# Custom Agent Skills

A collection of **agent skills** that extend AI assistants (e.g. Claude, Cursor) with specialized workflows, domain knowledge, and tool integrations. Each skill is a self-contained package with instructions and optional references, scripts, and templates.

## What’s in this repo

| Location | Skill | Description |
|----------|--------|-------------|
| `Skills/YC_Company_Analysis/` | **YC Company Analyzer** | Researches Y Combinator companies for job applications: company intelligence (funding, founders, product, bottlenecks), AI/ML job analysis (roles, skills, tech stack), and application strategy. Use when analyzing a YC company, researching YC jobs, or preparing for [Work at a Startup](https://www.workatastartup.com). |
| `Skills/Startup-Analyzer/` | **Startup Analyzer** | Comprehensive startup intelligence for job search strategy: product, team, funding, tech stack, bottlenecks, hiring signals, and where your DS/AI background fits. Use when you want a full “research this company before I apply” report (not limited to YC). |
| `Skills/cover-letter-generator/` | **Cover Letter Generator** | Generates personalized cover letters from a job description and resume using a 4-step workflow: pain point analysis, hook generation, full letter composition (≤250 words), and grammatical/style refinement (with a change tracking table). |
| `Skills/Project-Design-Docs/` | **Project Design Docs** | Plans a new software project end to end: asks clarifying questions with recommendations, sets a scale tier (0 to 3), estimates capacity and cost, records design decisions with trade-offs, and writes the full planning doc set (PRD, technical design, architecture, tech stack, DB schema, API spec, CLAUDE.md/AGENTS.md and more), sized to the project's real scale. |
| `Skills/skill-creator/` | **Skill Creator** | Guidance for creating or updating skills: how to structure `SKILL.md`, what to put in `references/`, `scripts/`, and `assets/`, and how to keep skills concise and effective. |
| `Skills/AI-Startup-Radar/` | **AI Startup Radar** *(packaged `.skill`)* | Researches recently funded AI startups for job networking: a sourced table of companies with funding, product, AI roles, team size and outreach tips. Use when you want funded AI startups to network with or cold message. |
| `Skills/LinkedIn-Message-Generator/` | **LinkedIn Message Generator** *(packaged `.skill`)* | Writes 2 to 3 short LinkedIn connection requests (under 300 characters each) to someone at a company you are targeting for a job. Works best after Startup Analyzer or YC Company Analyzer. |
| `Skills/Founder-cold-email/` | **Founder Cold Email** *(packaged `.skill`)* | Writes a cold email to a startup founder or decision maker for a job, internship or research role. Works best after Startup Analyzer or YC Company Analyzer. |
| `Skills/Job-Fetcher-using-Apify/` | **Job Fetcher** *(packaged `.skill`)* | Fetches recent job listings from LinkedIn, Indeed, YC, Wellfound and other boards via Apify MCP tools for a given time window, filters them to your AI/ML profile, and adds a short LinkedIn message to each recruiter. |

## Skill structure

Each skill lives in its own folder and includes:

- **`SKILL.md`** (required) — YAML frontmatter (`name`, `description`) plus markdown instructions for when and how to use the skill.
- **`reference/`** (optional) — Docs, templates, and checklists the skill can reference (e.g. job-analysis templates, application templates, data sources).
- **`scripts/`** (optional) — Executable helpers for repeatable or fragile steps.

Some skills are stored as packaged `.skill` files (a zip containing the skill folder and its `SKILL.md`). Import those directly into your agent, or unzip them to read or edit the instructions.

Skills are intended to be loaded by your agent/runtime when relevant to the user’s request (e.g. by name or description).

## Using skills

- **YC Company Analyzer**: Ask the agent to analyze a specific YC company, research AI/ML roles at YC startups, or prepare for applications on Work at a Startup. The skill walks through company intelligence, job analysis, and application strategy.
- **Startup Analyzer**: Ask the agent to research any startup/company for job opportunities and produce a detailed markdown report (team, product, funding, stack, bottlenecks, hiring signals, and fit).
- **Cover Letter Generator**: Provide the job description and your resume; the agent will produce pain point analysis, a hook, a complete cover letter (≤250 words), and a change tracking table.
- **Project Design Docs**: Say "start a new project" and describe the idea (or point to an idea doc). The agent asks a few questions with recommended answers, picks the scale tier, makes and records the design decisions, then writes the document set for that tier and reviews it for consistency.
- **Skill Creator**: Ask the agent to create a new skill or improve an existing one; it provides best practices for skill metadata, structure, and bundled resources.
- **AI Startup Radar**: Ask for recently funded AI startups to network with (for example "find me AI startups that got funding"); the agent returns a sourced research table with outreach tips.
- **LinkedIn Message Generator**: Ask for a LinkedIn connection message to a specific person at a target company; the agent drafts 2 to 3 options under 300 characters.
- **Founder Cold Email**: Ask the agent to write a cold email to a founder or CEO for a role; it uses any company research already in the conversation.
- **Job Fetcher**: Ask for jobs posted in a time window (for example "show me jobs posted in the last 2 hours"); requires the Apify MCP tools to be connected.

## Adding a new skill

1. Add a new folder under `Skills/` (e.g. `Skills/MySkill/`).
2. Create `SKILL.md` with frontmatter and clear instructions (see `Skills/YC_Company_Analysis/SKILL.md` and its references for the expected format and structure).
3. Optionally add `reference/`, `scripts/`, or other assets.
4. Register or configure the skill in your agent environment so it can be selected when relevant.

## License

Per-skill. See each skill’s folder for any `LICENSE` or terms.
