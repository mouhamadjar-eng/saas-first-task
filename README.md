# <Project Name>

A multi-tenant SaaS application that helps <target users> <solve main problem>.

## Core Scope (MVP)
- User authentication and workspace management
- Role-based access control (owner / member)
- Core business workflow for <main feature>

## Planned Tech Stack
- **Backend:** <e.g., Spring Boot / Laravel / Node.js>
- **Frontend:** <e.g., Next.js / React / Flutter>
- **Database:** <e.g., PostgreSQL>

## Architecture
Business rules are kept separate from framework and infrastructure code to make testing and future changes easier. See [docs/architecture.md](docs/architecture.md) for the planned layer boundaries.

## Local Configuration
Copy `.env.example` to `.env` and fill in your local values. Never commit `.env` to Git.
