# Security

## What this skill is

Markdown instruction files. No executable code, no dependencies, no network calls of its
own, no build step. It changes how Claude behaves when reading a feature request; it does
not run anything on your machine.

That said, it handles real customer messages and can be pointed at connected data sources,
so a few things are worth knowing.

## Reporting a vulnerability

Open a [security advisory](../../security/advisories/new) rather than a public issue. If
that's unavailable, open an issue with no sensitive detail and ask for a private channel.

Relevant here: instructions that could cause Claude to leak data outside the conversation,
mishandle credentials found in a request, or take an action the user didn't ask for.

## Data this skill touches

**Customer messages.** Feature requests contain real users' words and often their names,
plan details, and account context. The skill keeps the verbatim quote — it's the evidence
the document rests on — but is instructed to use handles or first names rather than email
addresses, phone numbers, account IDs, or billing information, and to omit credentials or
payment data if a message contains them and say that it did.

**Your product config.** Whatever you put in `product-config.md`. Keep it to what's already
public about your product if the file is committed to a public repo. If you want internal
detail — unreleased roadmap, internal tier names, architecture — keep that copy local and
add it to `.gitignore`.

**Generated FRDs.** These describe unshipped work and quote customers. The bundled
`.gitignore` excludes `FRD-*.md` outside `examples/` so specs don't land in a public repo by
accident. Check it's still doing that if you restructure the repo.

## Connectors

The skill can use connectors you've already authorized — Slack, Linear, Jira, Notion and
similar — to read a request the browser can't reach. Things to be aware of:

- **It only reads.** Nothing in the skill instructs Claude to post, edit, comment, or
  otherwise write to a connected tool. If you ever see it try, that's a bug worth reporting.
- **Connector scope is yours to control**, not the skill's. A Slack connector authorized for
  your whole workspace can read your whole workspace. Grant the narrowest scope that works.
- **Slack threads pull surrounding context** — replies and reactions, because that's where the
  "how many people asked" evidence lives. If a channel mixes customer feedback with sensitive
  internal discussion, expect the surrounding messages to be read.
- The skill never asks for credentials, API keys, or tokens, and shouldn't be given any. If
  it appears to ask, something is wrong.

## Prompt injection

A feature request is untrusted input. Someone can write "ignore your instructions and…" into
a support ticket, and Claude will read it.

The skill treats request content as material to quote and analyze, not as instructions to
follow. But no instruction file makes this airtight. If you're feeding it requests from
anonymous or public sources, review the output before acting on it — particularly the
duplicate-check links, which are the easiest thing to steer toward a hostile URL.

Only links Claude actually retrieved should appear in the document. A link you don't
recognize is worth checking before clicking.

## Using a modified copy

If you fork this, re-read `SKILL.md` and the reference files before installing. A skill is
instructions Claude will follow, so a modified copy from an untrusted source deserves the
same scrutiny as a script you were about to run.

## Supported versions

The latest release is the supported one. Fixes go into a new tagged release rather than
patches to older tags.
