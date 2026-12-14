# GCC Marketing Platform — Technical Case Study

A public, sanitized case study of the architecture and delivery approach behind [gcc-marketing.com](https://www.gcc-marketing.com/). The production source, infrastructure configuration, credentials, customer data, and operational runbooks remain private.

## Why this repository exists

This repository gives reviewers a useful view of the engineering decisions without exposing proprietary code. It is a case study, not an open-source application and not a claim that the production system can be reproduced from these files.

## My contribution

As founder and technical delivery lead, Abdul Iqbal worked across business analysis, information architecture, WordPress/PHP implementation, frontend delivery, technical SEO, performance work, testing, and deployment coordination. AI-assisted development with Codex supported implementation and review; engineering ownership and production decisions remained human-controlled.

## System scope

The live platform combines:

- A large multilingual service and industry content estate
- Custom WordPress theme and content structures
- Lead-capture and inquiry workflows
- Pricing and service calculators
- Technical SEO templates and internal-linking structures
- Responsive frontend behavior and performance optimization

The previously reported scale of 2,350+ pages and the approximately two-month delivery timeline are project figures. They are included as contextual metrics, not independently audited benchmarks.

## Technology context

- PHP and WordPress
- JavaScript, HTML, and CSS
- MySQL
- OpenAI Codex-assisted development

See [architecture](docs/architecture.md), [delivery and validation](docs/delivery-and-validation.md), and the [evidence boundary](docs/evidence-boundary.md) for the technical detail a reviewer can evaluate publicly.

## Public evidence

- [Live website](https://www.gcc-marketing.com/)
- [Architecture and interface PDF](screenshots/Structural%20Diagram%20with%20Screenshot.pdf)
- [Screenshot notes](screenshots/README.md)

## What is intentionally not public

- Production source code and proprietary theme/plugin code
- Environment variables, credentials, and infrastructure identifiers
- Customer, lead, analytics, and operational data
- Security configurations and private deployment procedures

This boundary protects the business while keeping the case study technically honest.

## Usage rights

This repository is published for portfolio review. No license to reuse the production design, business assets, screenshots, or proprietary implementation is granted; see [LICENSE.md](LICENSE.md).
