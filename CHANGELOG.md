# Changelog

All notable changes to this skill are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Stray UTF-16 bytes appended to the end of `README.md`, which made Git treat the file as
  binary and broke diffs and rendering.

## [1.0.0] - 2026-07-28

Initial release.

### Added
- `SKILL.md` — six-step workflow: first-run config, read request, duplicate check,
  question rounds, gap loop, write FRD.
- **First-run setup.** The skill detects when no product config exists and runs a short
  interview, researching the product's public docs itself so the user corrects a draft
  rather than filling a blank form. Saved once; never asked again.
- **Product-agnostic by design.** All product-specific detail lives in a single
  `product-config.md` outside the skill, so the same skill works for any SaaS product.
- **Multi-source retrieval.** Direct fetch, then connectors (Slack, Linear, Jira, Notion,
  Intercom and others), then paste fallback. Slack retrieval pulls the surrounding thread
  and reactions as upvote evidence.
- `assets/frd-template.md` — 13-section feature requirement document structure.
- `assets/product-config-template.md` — blank config template.
- `references/setup.md`, `sources.md`, `question-bank.md`, `writing-guide.md`,
  `quality-checklist.md` — loaded on demand at the step that needs them.
- Worked example FRD and a filled example product config.
- `SECURITY.md` covering customer-data handling, connector scope, and prompt injection.
- GitHub Actions workflow that validates and packages `.skill` and `.zip` builds on tag.
