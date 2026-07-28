# feature-request-to-frd

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that
turns a user feature request into a Feature Requirement Document your developer can build from.

Works with any SaaS product. Share a feature request — a support ticket, a Canny post, a
Slack thread — and Claude checks whether the feature already exists, interviews you until the
gaps are closed, and writes the spec.

## What it does

1. **Sets itself up once.** On first use it asks a handful of questions about your product
   (mainly: where do your docs live?) and saves the answers. Every run after that skips
   straight to work.
2. **Reads the request.** Fetches the link, keeps the user's exact wording, and separates the
   problem they have from the solution they proposed. Falls back to connectors or a paste when
   the source needs a login.
3. **Checks for duplicates first.** Searches your help center, changelog, docs, and feature
   inventory, then posts a short verdict with a link so you can judge for yourself. Often the
   answer is "it exists, they couldn't find it" — and there's nothing to build.
4. **Asks until it can actually specify it.** Batches of 3–6 questions with defaults offered,
   so you can answer in seconds.
5. **Loops until nothing is missing.** After each round it re-checks every section against a
   completeness checklist and asks again. Usually 2–4 rounds.
6. **Writes the FRD.** Thirteen sections: problem, scope, functional requirements, UX states,
   edge cases, acceptance criteria, open questions, assumptions.

Anything still unknown lands in **Open Questions** — never invented into a requirement.

## Install

### Claude.ai / Claude Desktop

**First**, turn on **Code execution and file creation** under **Settings → Capabilities** —
skills don't run without it. On Team and Enterprise plans an owner has to enable Skills in
**Organization settings → Skills** before it shows up for members.

**Then:**

1. Download `feature-request-to-frd.zip` from the [latest release](../../releases/latest).
2. Go to **[Customize → Skills](https://claude.ai/customize/skills)**.
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Select the zip. The skill appears in your list — leave it toggled on.

Custom skills are private to your own account. Full details:
[Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

```bash
git clone https://github.com/mrmayeen/feature-request-to-frd.git
cp -r feature-request-to-frd/skills/feature-request-to-frd ~/.claude/skills/
```

For a single project, copy it to `.claude/skills/` in the project root instead.

### Claude Agent SDK / API

Point your skills directory at `skills/`, or copy the folder wherever your runtime loads
skills from.

## First run

Just use it. The skill notices there's no config and runs a short setup:

```
You: Here's a feature request from a user, write up an FRD:
     https://feedback.yourproduct.com/posts/423

Claude: First time using this here — I need a few things about your product,
        mainly where your docs live so I can check whether this already exists.
        What's your product URL?
```

Give it the URL and it will research your public docs, changelog, and pricing itself, then
show you a draft config to correct. Two minutes, once.

**Where the config gets saved** depends on where you're running:

| Environment | What happens |
|---|---|
| Claude Code, or any setup with file access | Saved automatically to `product-config.md` in your project. Commit it. |
| Claude.ai chat | Skills are read-only, so Claude gives you the config to save. Put it in a [Claude Project's](https://support.claude.com) knowledge or instructions and every chat in that project has it. |

See [`examples/product-config.example.md`](examples/product-config.example.md) for a filled-in
example, or [`assets/product-config-template.md`](skills/feature-request-to-frd/assets/product-config-template.md)
for the blank version if you'd rather fill it in by hand.

Keep the feature inventory current. A stale inventory produces confident wrong verdicts,
which is worse than no check at all — the skill will offer to add features it discovers.

## Where requests can come from

| Source | How it's read |
|---|---|
| Public Canny, Discord, GitHub issues, forums, Reddit, public Notion | Fetched directly |
| Slack | Via the Slack connector if you have one — it pulls the whole thread, plus reactions as upvote data. Otherwise paste. |
| Linear, Jira, Notion, Intercom, Zendesk | Via the matching connector if available, otherwise paste |
| Intercom, Zendesk, private tools | Paste the message or drop a screenshot |

The skill tries fetching first, mentions a connector once if one would help, and falls back
to paste rather than blocking on it.

## Use it

```
Here's a feature request from one of our users — write up an FRD for my developer:
https://your-support-tool.com/conversations/48219
```

Then answer the questions. Expect a few rounds; that's the part that makes the output
buildable.

## What you get

A markdown file named `FRD-YYYY-MM-DD-short-slug.md`. See
[`examples/`](examples/FRD-2026-07-28-bulk-export-posts.md) for a full worked example.

<details>
<summary>The 13 sections</summary>

1. Problem — verbatim quote, analysis, who's affected, cost of doing nothing
2. What exists today — the duplicate check result
3. Goal and success criteria — with explicit non-goals
4. Proposed solution — user flow and entry points
5. Scope — in and out
6. Functional requirements — numbered, testable, MoSCoW-prioritized
7. UX and interface notes — every state, including empty, error, and plan-gated
8. Technical notes — data, APIs, permissions, limits, migration
9. Edge cases and error handling
10. Dependencies and risks
11. Acceptance criteria — Given/When/Then, including failure paths
12. Open questions — with owners and what they block
13. Assumptions — labelled and collected

</details>

## Repo layout

```
skills/feature-request-to-frd/
├── SKILL.md                          # the workflow
├── assets/
│   ├── frd-template.md               # the document structure
│   └── product-config-template.md    # blank config for your product
└── references/                       # loaded on demand, not upfront
    ├── setup.md                      # first-run interview
    ├── sources.md                    # fetching, connectors, Slack, paste fallback
    ├── question-bank.md              # questions by section and request type
    ├── writing-guide.md              # wording requirements and acceptance criteria
    └── quality-checklist.md          # the pre-delivery gate
examples/
├── product-config.example.md         # a filled-in config
└── FRD-2026-07-28-bulk-export-posts.md
```

Reference files load only at the step that needs them, so a typical run reads `SKILL.md` plus
two or three small files rather than everything.

## Privacy

Feature requests contain real customers' words. The skill keeps verbatim quotes as evidence
but uses handles rather than contact details, and strips credentials or payment data if a
message contains them. See [SECURITY.md](SECURITY.md).

Your `product-config.md` should hold only what's already public about your product. Keep
unreleased roadmap detail in a local copy rather than a committed one.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The question bank is the part that benefits most from
real-world use.

## License

MIT — see [LICENSE](LICENSE).
