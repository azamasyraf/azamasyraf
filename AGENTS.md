# ResitPro - AI Agent Instructions

## Project Overview
ResitPro is a Malaysian tax relief tracker and
AI-powered receipt analyzer.

## Repository Structure
- api/   : Backend services and business logic
- web/   : Frontend web application
- infra/ : Infrastructure and deployment
- docs/  : Project documentation

## Required Context
Before implementing a feature, read the relevant:
- docs/PRD.md
- docs/TECH_STACK.md
- docs/ARCHITECTURE.md
- docs/CODING_STANDARDS.md
- docs/SECURITY.md
- docs/TAX_RULES.md

## Development Rules
- Follow the established technology stack.
- Do not introduce dependencies unnecessarily.
- Keep changes modular and maintainable.
- Avoid modifying unrelated files.
- Do not invent business requirements.
- Write tests for new business logic.
- Update documentation when behavior changes.
- Flag conflicting or missing requirements.

## Security Rules
- Never hardcode secrets or credentials.
- Never log sensitive receipt information.
- Never permanently store receipt images
  on application servers.
- Enforce user-level data isolation.
- Protect OAuth access and refresh tokens.

## Business Rules
- Tax relief rules must be assessment-year specific.
- Never invent LHDN eligibility criteria.
- AI classifications are suggestions, not guarantees.
- Users must be able to correct extracted data.
- Tax calculations must be deterministic and testable.

## Definition of Done
- Implementation meets acceptance criteria.
- Tests pass.
- Linting and type checking pass.
- No secrets or sensitive data are exposed.
- Relevant documentation is updated.
