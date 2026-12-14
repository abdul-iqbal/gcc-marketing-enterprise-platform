# Architecture

## High-level shape

```text
Visitors and crawlers
        |
        v
Responsive presentation layer
        |
        v
WordPress routing and templates
        |
        +----> structured content and navigation
        +----> calculators and lead workflows
        +----> SEO metadata and schema output
        |
        v
MySQL-backed content and configuration
```

The diagram describes responsibilities, not the production network topology. Hosting, cache layers, third-party services, and security controls are intentionally omitted from this public repository.

## Key design concerns

### Content scale

Reusable templates and structured content types reduce per-page duplication. Navigation and internal-linking rules need deterministic behavior because a small template defect can affect a large portion of the site.

### Conversion workflows

Service pages direct visitors toward inquiry paths. Calculators and forms should validate input on both client and server, apply spam controls, and fail safely when an integration is unavailable.

### Search visibility

Technical SEO is treated as system behavior: canonical URLs, metadata, structured data, sitemap coverage, redirects, and indexation rules need repeatable validation rather than manual page-by-page edits.

### Performance

Large content estates make asset budgets, responsive images, cache behavior, database query patterns, and third-party scripts material architectural concerns. Changes should be measured on representative templates instead of relying on a single homepage score.

### Change risk

Shared WordPress templates have a wide blast radius. Delivery therefore benefits from staging review, representative-template checks, backups, rollback plans, and post-release monitoring.

## AI-assisted development boundary

Codex was used to accelerate implementation and review tasks. Generated changes still required human validation for correctness, business intent, security, accessibility, and production impact. AI assistance is a development technique here, not a substitute for the delivery controls above.
