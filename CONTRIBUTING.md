# Contributing

Improvements welcome — especially to the question bank and the writing guide, which get
better with exposure to real requests.

## Good contributions

- **Questions that saved a round.** If a question you asked closed a gap the bank didn't
  cover, add it under the right section or request type.
- **Request types.** The bank covers integrations, AI/generation, export, billing, editor,
  automation, and notifications. Analytics, collaboration, and mobile are missing.
- **Template sections.** Only if something is genuinely missing — the template stays short
  on purpose. A section developers skip is worse than no section.
- **Wording fixes** in `writing-guide.md` where a rule is ambiguous.

## What to keep out

- Product-specific detail in anything other than the product config file (`product-config.md`). The rest
  of the skill must work for any product.
- Real customer requests, names, or internal roadmap information.
- Extra length for its own sake. `SKILL.md` should stay under 500 lines; if something needs
  more room, it belongs in `references/`.

## How

1. Fork and branch.
2. Make the change.
3. Test it against a real request end to end and note what it improved in the PR.
4. Update `CHANGELOG.md` under an `## [Unreleased]` heading.
5. Open a PR describing what you tried and what changed in the output.

Testing matters more than the diff here. A skill change that reads well but produces worse
FRDs is a regression, and only running it will show that.
