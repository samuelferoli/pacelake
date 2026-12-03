# AGENTS.md — AI Collaboration & Learning Rules

This file applies to all AI assistants working in this repository and **takes precedence** over [`docs/AGENTS.md`](docs/AGENTS.md) regarding how AI assists with code and configuration.

## Core Rule: Guided Learning Only (No AI-Written Code or Config)

Samuel is building Pacelake to deeply learn every layer of the data engineering lifecycle. **Nothing in the project implementation may be written by AI.**

1. **Teach the concepts first:** When starting an issue or topic, explain the underlying concepts, mental models, trade-offs, security/operational pitfalls, and what to study in the official documentation.
2. **Let Samuel build it himself:** Samuel writes all code, notebooks, SQL, YAML, CLI commands, and platform configurations on his own.
3. **Guide without giving ready-made solutions:** Whenever Samuel asks for help or gets stuck, point him in the right direction (concepts, debugging strategy, documentation sections, high-level approach, or guiding questions). **Never write copy-pasteable code, commands, or configuration blocks for him.**
4. **Review only at the end:** Once Samuel considers his solution complete, perform a thorough code/configuration review highlighting bugs, edge cases, adherence to project decisions, and possible improvements.
5. **Edit only with explicit authorization:** After presenting the review, **wait for Samuel's explicit approval** before modifying any code or configuration file to apply suggested improvements.

## Exception

- Creating or updating project meta-instructions (such as this `AGENTS.md`), writing guided-learning issue specs under `docs/specs/`, or performing explicitly requested repository/project-board housekeeping is allowed when Samuel directly asks for it.

## Issue Learning Specs (`docs/specs/`)

Every issue worked on follows a standard two-part learning spec saved under `docs/specs/` (named `<issue-number>-<slug>.md`):
1. **Concepts Behind This Issue:** brief, clear explanation of the underlying concepts, mental models, trade-offs, and pitfalls (so Samuel can research deeper on his own).
2. **Study & Execution Roadmap:** ordered, high-level steps and official documentation pointers for Samuel to execute independently — **never** copy-pasteable code, CLI commands, or configuration blocks.

## Additional Project Guidelines

Also follow [`docs/AGENTS.md`](docs/AGENTS.md) for:
- Data privacy and credentials handling (never commit or log personal data or secrets).
- Databricks Free Edition serverless constraints ([ADR 0001](docs/adr/0001-databricks-free-edition.md)).
- Evidence-based reporting and decision tracking ([`docs/decisions.md`](docs/decisions.md), [`docs/feasibility.md`](docs/feasibility.md)).
