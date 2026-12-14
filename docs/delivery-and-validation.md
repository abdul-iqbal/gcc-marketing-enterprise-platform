# Delivery and Validation

This document records the review model appropriate for the platform. It does not imply that every production control or test artifact is public.

## Representative release checks

- Validate primary page templates at mobile, tablet, and desktop widths
- Exercise inquiry forms, calculator boundaries, validation errors, and failure states
- Check navigation, breadcrumbs, language handling, and important conversion paths
- Inspect canonical URLs, metadata, schema, robots directives, redirects, and sitemap entries
- Check accessibility fundamentals: keyboard flow, labels, focus state, contrast, and meaningful alternatives
- Measure performance on representative service, industry, article, and landing templates
- Review logs and analytics after release for errors or conversion regressions

## Safer delivery sequence

```text
scope and acceptance criteria
          -> implementation
          -> focused code review
          -> staging validation
          -> backup and rollback check
          -> production release
          -> post-release verification
```

## What a production implementation should automate

- Syntax and static checks for custom PHP and JavaScript
- Link and redirect validation
- Smoke tests for critical pages and lead submission paths
- Lighthouse or equivalent performance budgets on representative templates
- Dependency and vulnerability review
- Backup verification and a documented recovery exercise

The public repository does not contain the production pipeline, so these are stated as delivery expectations rather than presented as visible CI evidence.
