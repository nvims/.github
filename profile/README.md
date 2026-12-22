# NVIMS

**National VET Information Management System**

A free, open-source suite of systems for Australian registered training organisations (RTOs). Licensed under MIT.

> **Early development.** NVIMS is not ready for production use. Use synthetic data only.

## What we're building first

The first component is a Student Management System built for the new VET Information Standard. It reports to NCVER's STARS through its APIs. There is no AVETMISS support.

Student Management System: [nvims/sms](https://github.com/nvims/sms)

Each component lives in its own repository in this organisation.

## How it works

- Self-hosted by RTOs using containers
- Written in Go, with PostgreSQL
- A modular monolith, with separate services only where justified (the STARS connector is the first)

Planned later, each in its own repository:

- training.gov.au sync
- Scheduling
- Workforce
- LMS connectors

## Principles

- Secure by design
- Privacy by design
- API-first, documented with OpenAPI
- Event logging
- Accessible and mobile-first

## Get involved

Contributions are welcome. We especially want feedback from RTOs on what they need from a student management system. Open an issue or start a discussion in the relevant repository.

## Reporting security issues

Report security issues privately through GitHub's private vulnerability reporting. Never report them in public issues.

## Disclaimer

NVIMS is not affiliated with or endorsed by NCVER, DEWR or any government agency.
