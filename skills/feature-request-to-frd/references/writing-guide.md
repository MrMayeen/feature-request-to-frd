# Writing guide

How to word the document so a developer can build from it without a follow-up call.

## Functional requirements

**One behavior per requirement.** If it contains "and," it's probably two.

- Split this: "FR-2: The system shall export posts as PDF and email a download link."
- Into: "FR-2: The system shall generate a PDF containing the selected posts."
  and "FR-3: The system shall email the requesting user a download link valid for 7 days."

**State observable behavior, not intent.**

| Instead of | Write |
|---|---|
| Users should be able to easily find their exports | FR-6: Completed exports appear under Settings → Exports, newest first, for 30 days |
| The system should handle errors gracefully | FR-7: If generation fails, the post keeps its previous state and the user sees "Couldn't generate — try again" with a retry button |
| Performance should be acceptable | FR-8: Requests for up to 100 posts return within 5 seconds; larger requests run in the background |

**Use MoSCoW priorities and mean them.** If everything is Must, nothing is. A Must is
something you would delay the release for.

**Number them and never renumber.** FR-3 gets referenced in tickets, commits, and QA notes.
When a requirement is dropped, mark it struck rather than reusing its number.

## Acceptance criteria

Given / When / Then, with concrete values instead of placeholders.

**Weak:**
- Given a user, When they export, Then it works.

**Strong:**
- **Given** a user on the Pro plan with 12 published posts
- **When** they select all posts and click Export → PDF
- **Then** a single PDF containing all 12 posts downloads within 10 seconds, with each post
  starting on a new page and retaining its headings and images

Write at least one criterion for a failure path. A spec with only happy-path acceptance
criteria will ship with unhandled failures — that's where the bugs live.

Cover, where they apply: the main success case, the empty case, one failure case, and the
permission or plan-gated case.

## Problem statements

Keep the user's words as a quote and write the analysis separately. The quote is evidence;
the analysis is interpretation, and a reader needs to be able to tell them apart.

Describe the blocked job, not the missing UI element. "There's no dropdown for tone" is a
missing control. "Posts generated from the same video need manual rewriting before they suit
LinkedIn, costing ~20 minutes per post" is a problem — and it admits solutions better than
a dropdown.

Quantify when you can, and be honest when you can't. "Three requests in two months, all
from agency accounts" is more useful than "many users want this," and far more useful than
an invented number.

## Words to avoid

Each of these hides an unmade decision. Replace with a number or a named behavior.

| Word | Ask instead |
|---|---|
| fast, quickly | how many seconds? |
| intuitive, easy, seamless | what does the user click, in what order? |
| robust, scalable | how many, how often, under what load? |
| etc., and so on | list them |
| should probably | is it in scope or not? |
| various, multiple | exactly which? |
| user-friendly | measured how? |

## Assumptions

Label every one inline as `[ASSUMPTION]` and repeat them all in section 13. A reviewer with
five minutes should be able to scan only the assumptions and catch the expensive mistakes.

Write them as falsifiable statements: `[ASSUMPTION] Exports include drafts as well as
published posts` — something the user can answer yes or no to. Not `[ASSUMPTION] Export
scope is flexible`, which nobody can correct.

## Tone and length

Write for a developer who will read this once, then reference it while building. That means:

- Tables and lists over paragraphs for anything enumerable
- No restating the same requirement in three sections
- No filler ("This document outlines the requirements for...") — start at the problem
- Long enough to remove ambiguity, short enough to be read fully. A well-scoped feature is
  usually 1–3 pages; if you're past that, the feature probably needs splitting.

## Sizing

Give a rough S/M/L with the reason, and be clear it's a hint rather than an estimate — the
person building it owns the estimate.

- **S** — one surface, no new data, no third parties
- **M** — new data or new UI, one system touched
- **L** — third-party integration, migration, billing, auth, or several systems at once

Reason it out loud: "L — needs a background job queue we don't have yet."
