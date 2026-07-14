# FreightFolio - Logistics SaaS Backend (Overview)

> **Status: concluded.** FreightFolio was built in 2025 as the backend for a
> logistics SaaS venture aimed at small freight brokerages. The venture ended
> before launch, and development has stopped. This repo documents what was
> built and why; the source remains private, and I'm happy to do a code
> walkthrough on request.

## What it was

A modular backend for small freight brokerages: load management, invoicing,
and payment tracking as structured API workflows, replacing the
spreadsheet-driven operations most small carriers run on. The domain model
was built against a partner's actual brokerage workflows.

## Architecture

Five FastAPI services with domain-driven boundaries (loads, invoices,
payments, auth, core), tied together by:

- **PostgreSQL** with **per-service Alembic migrations** for independent,
  safe schema evolution
- **AWS Cognito** authentication done properly: RS256 JWT verification,
  JWKS caching, key rotation, role-based access control
- **SQLAlchemy 2.0** typed models with enforced relational integrity
- **Docker Compose** for reproducible local environments (Dockerized
  Postgres per service)
- **Pytest** unit and integration coverage; OpenAPI docs per service
- A data model designed for multi-tenancy (tenant scoping designed, never
  enabled)

## What ended up unfinished

Cloud deployment, CI completion, scheduled automation (invoice generation,
payment reminders), and the expanded analytics dashboard. The repo history
stops where the venture did.

## What I took from it

Building production-grade auth, per-service migration discipline, and real
domain modeling against actual business workflows. The full write-up is in
the [case study on kyledarden.com](https://kyledarden.com/projects/freightfolio/case-study/).

## Contact

For a walkthrough or code samples: [LinkedIn](https://www.linkedin.com/in/kyle-darden/)
or the [contact form on kyledarden.com](https://kyledarden.com/contact/).
